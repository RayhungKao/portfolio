---
title: "資料庫層的完整性：Trigger、最小權限角色與 SECURITY DEFINER"
---

**你會學到：** 參數化查詢如何擋下 SQL Injection（以及動態欄位名稱陷阱）、PostgreSQL Row-Level Security（RLS）與應用層 `tenant_id` 過濾的差異、如何用不可變 trigger 與最小權限角色守住硬性不變量、`SECURITY DEFINER` 的 `search_path` 劫持如何發生與防範，以及 CI 該跑哪些資料庫整合測試。

你的 API 程式碼每個 sprint 都在改。一次趕工重構就可能不小心漏掉 `WHERE tenant_id = $2`、外洩別家客戶的發票，或改寫掉本該永久保存的稽核紀錄。把最關鍵的不變量**下沉到 PostgreSQL 本身**，資料庫就會成為無法繞過的最後一道安全網——也就是[縱深防禦](/blog/defence-in-depth-three-stages)在資料層的底線。

## 1. 用參數化查詢封死 SQL Injection（SQLi）

**SQLi（SQL Injection，SQL 注入）** 發生在把不可信輸入直接拼進 SQL 字串，讓資料庫解析器把使用者資料當成 SQL 語法執行。永遠用**參數化查詢（parameterized queries）** 把語法與資料完全分開：

```ts
// 壞例子：攻擊者傳入 id = "' OR '1'='1" 就能一次撈出所有租戶的發票
const rows = await db.query(`SELECT * FROM invoices WHERE id = '${req.params.id}'`);

// 正確寫法：$1 以資料值分開傳遞，永遠不會被解析成 SQL 語法
const rows = await db.query(
  'SELECT id, amount_cents, status FROM invoices WHERE id = $1 AND tenant_id = $2',
  [req.params.id, req.auth.tenantId],
);
```

注意**動態識別字陷阱**：參數化綁定（`$1`）只能用在*值*，不能用在欄位名稱或 `ORDER BY` 方向。若查詢允許使用者選排序欄位，務必透過嚴格白名單對應：

```ts
const SORT_COLUMNS: Record<string, string> = {
  created_at: 'created_at',
  amount: 'amount_cents',
};
const sortColumn = SORT_COLUMNS[req.query.sort as string] ?? 'created_at';
```

就算用了 Prisma 或 Drizzle 這類 **ORM（Object-Relational Mapper）**，也要稽核每一個 `sql.raw()` 或 `$queryRawUnsafe()` 呼叫——現代專案的 SQLi 幾乎都藏在那裡。

## 2. 多租戶隔離：PostgreSQL RLS vs 應用層 `tenant_id`

在多租戶 SaaS 中，最嚴重的授權漏洞就是跨租戶 **IDOR（Insecure Direct Object Reference，不安全的直接物件參照）**（見[認證、授權與 IDOR](/blog/authn-authz-and-idor)）。如果只靠工程師記得在每條查詢都加上 `AND tenant_id = $2`，隨著報表 API 與背景 worker 越來越多，總有一天會漏寫。

PostgreSQL 的 **RLS（Row-Level Security，資料列層級安全）** 直接在查詢引擎內強制執行租戶隔離：

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON invoices
  USING (tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid)
  WITH CHECK (tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid);
```

每次已認證請求開始時，把資料庫操作包進交易，用 `SET LOCAL` 綁定租戶身分（交易結束時會自動清空）：

```ts
await db.transaction(async (tx) => {
  await tx.query("SELECT set_config('app.current_tenant_id', $1, true)", [req.auth.tenantId]);
  // 就算工程師忘了寫 WHERE tenant_id = ...，PostgreSQL 仍會自動過濾每一列
  const invoices = await tx.query('SELECT id, amount_cents FROM invoices');
  return invoices;
});
```

### RLS 的維運權衡

- **連線池（PgBouncer）地雷：** 在交易層級連線池裡，絕不要用 session 層級的 `SET`（`is_local = false`），否則前一個租戶的 ID 會殘留在重複使用的連線上、直接洩漏給下一個請求！務必在明確交易內使用 `set_config(..., true)`（`SET LOCAL`）。
- **效能與索引：** RLS 會把 policy 條件附加進每一份查詢計畫。務必幫 `tenant_id` 建索引（最好作為複合索引的前導欄位，例如 `(tenant_id, created_at)`），並在重查詢上檢查 `EXPLAIN ANALYZE`。
- **互補而非取代：** 應用層查詢仍保留明確的 `WHERE tenant_id = $2`，同時在 PostgreSQL 啟用 RLS。若忘了設租戶上下文，`NULLIF(..., '')` 會得到 `NULL`，PostgreSQL 會採 fail-closed 策略直接回傳 0 筆資料。

## 3. 用 Trigger 強制執行不可變性

當產品承諾已定稿的發票、已保存的專案快照或稽核紀錄絕不能被竄改或靜默刪除時，請在兩層同時執行這條規則：

1. **API 層：** 對修改類路由直接回傳 `405 Method Not Allowed`。
2. **資料庫層：** 掛上阻擋 `UPDATE`、`DELETE` 與 `TRUNCATE` 的 trigger：

```sql
CREATE FUNCTION forbid_audit_mutation() RETURNS trigger AS $$
BEGIN
  RAISE EXCEPTION 'audit_logs rows are immutable';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER audit_logs_immutable_row
  BEFORE UPDATE OR DELETE ON audit_logs
  FOR EACH ROW EXECUTE FUNCTION forbid_audit_mutation();

CREATE TRIGGER audit_logs_immutable_truncate
  BEFORE TRUNCATE ON audit_logs
  FOR EACH STATEMENT EXECUTE FUNCTION forbid_audit_mutation();
```

如此一來，就算未來有寫壞的 migration 腳本或工程師透過應用程式角色跑錯查詢，也絕不可能靜默改寫歷史紀錄。

## 4. 最小權限資料庫角色

絕不要用 PostgreSQL 的 `postgres` 超級使用者來跑你的 Web API（超級使用者會直接繞過 RLS，甚至能透過 `COPY ... PROGRAM` 執行作業系統指令）。把資料庫身分依職責拆分：

- **`migrator` 角色：** 擁有 schema 與資料表，只在部署管線執行 **DDL（Data Definition Language，資料定義語言）**（`CREATE`、`ALTER`、`DROP`）。
- **`app_user` 角色：** 只能對特定資料表執行 **DML（Data Manipulation Language，資料操作語言）**（`SELECT`、`INSERT`、`UPDATE`、`DELETE`），具備 `NOBYPASSRLS`，且對 `audit_logs` 這類只增不改的資料表完全沒有 `UPDATE` 與 `DELETE` 權限。
- **`readonly_analytics` 角色：** 只能在 read replica 或去識別化 view 上執行 `SELECT`。

就算攻擊者找到 SQLi 漏洞或偷走應用程式連線字串，爆炸半徑也會被牢牢鎖在 `app_user` 的權限內。

## 5. 用 `SECURITY DEFINER` 處理合法例外，並防範 `search_path` 劫持

真實產品終究會遇到不可變性的合法例外——例如符合 **GDPR（General Data Protection Regulation，歐盟一般資料保護規則）** 的帳號刪除請求，或租戶要求永久移除整個工作區。如果直接給 `app_user` 整張表的 `DELETE` 權限，所有其他 API 路由都會跟著變危險。

正確做法是把那套特定刪除流程封裝進一個由高權限角色擁有的 PostgreSQL **`SECURITY DEFINER`** 函式，讓它以*擁有者*權限執行。但沒寫好的 `SECURITY DEFINER` 函式會引入經典的提權漏洞：**`search_path` 劫持**。

```sql
-- 壞例子：沒釘死 search_path！如果攻擊者能在 pg_temp 或排在前面的可寫 schema
-- 建立同名物件，就能劫持運算子或函式，以高權限角色執行任意 SQL。
CREATE FUNCTION delete_project_unsafe(p_project_id uuid) RETURNS void
LANGUAGE plpgsql SECURITY DEFINER AS $$
BEGIN
  DELETE FROM projects WHERE id = p_project_id;
END;
$$;
```

每個 `SECURITY DEFINER` 函式都必須明確鎖定 `search_path`、資料表名稱加上 schema 前綴、在函式內驗證所有權，並收回預設的 `PUBLIC` 執行權：

```sql
-- 正確寫法：鎖定 search_path、明確指定 schema、在函式內驗證租戶所有權
CREATE FUNCTION delete_project_permanently(p_tenant_id uuid, p_project_id uuid) RETURNS void
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = pg_catalog, pg_temp
AS $$
BEGIN
  IF NOT EXISTS (
    SELECT 1 FROM public.projects
    WHERE id = p_project_id AND tenant_id = p_tenant_id
  ) THEN
    RAISE EXCEPTION 'project not found for tenant';
  END IF;

  UPDATE public.projects SET deleting_at = now() WHERE id = p_project_id;
  DELETE FROM public.projects WHERE id = p_project_id;
END;
$$;

REVOKE ALL ON FUNCTION delete_project_permanently(uuid, uuid) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION delete_project_permanently(uuid, uuid) TO app_user;
```

將 `search_path` 設為 `pg_catalog, pg_temp`（把 `pg_temp` 放*最後*，或直接設為 `''` 並對所有物件加上 schema 前綴），可確保內建運算子與函式永遠優先解析到 `pg_catalog`，無法被不可信 schema 掉包。

## CI 自動化驗證

在 **CI（Continuous Integration，持續整合）** 中直接以 `app_user`（絕不用 `postgres`）連線真實 PostgreSQL 執行安全斷言：

- 建立兩個租戶（`tenant_a`、`tenant_b`），設定 `app.current_tenant_id` 為 `tenant_a`，斷言 `SELECT * FROM invoices` 讀不到任何 `tenant_b` 的資料；未設定 `app.current_tenant_id` 時回傳 0 筆。
- 以 `app_user` 嘗試對 `audit_logs` 執行 `UPDATE` 與 `DELETE`，斷言 PostgreSQL 拋出權限或不可變例外。
- 查詢 `pg_roles`，確認 `app_user` 的 `rolsuper = false` 且 `rolbypassrls = false`。
- 呼叫 `delete_project_permanently(tenant_a, project_b_id)`，斷言跨租戶刪除遭到拒絕。

> [!PRINCIPLE] 核心原則
> 把關鍵不變量直接鎖在資料所在之處。參數化查詢擋下 SQL 注入、RLS 在漏寫租戶條件時自動 fail-closed、不可變 trigger 與最小權限角色收斂爆炸半徑，而釘死 `search_path` 的 `SECURITY DEFINER` 函式讓高權限例外保持狹窄且可稽核。
