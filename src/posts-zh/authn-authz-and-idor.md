---
title: "認證 vs 授權：防範 IDOR 與跨租戶資料外洩"
---

**你會學到：** 認證（Authentication）與授權（Authorization）的邊界、IDOR／BOLA 如何導致跨租戶資料外洩、為什麼 UUID 不能取代權限檢查、如何把 RBAC／ABAC 與 `tenant_id` 隔離結合起來、什麼時候該回 `404` 而不是 `403`，以及怎麼在 CI 裡自動化驗證租戶隔離。

**BOLA（Broken Object Level Authorization，物件層級授權失效）**——業界長期稱為 **IDOR（Insecure Direct Object Reference，不安全的直接物件參照）**——高居 **OWASP API Security Top 10 第一名（API1:2023）**，也是 [SaaS 威脅地圖](/blog/where-attacks-happen) 上的威脅 #4。它的攻擊目標是**透過你自家已認證的 API 讀寫其他租戶的私密資料**，根源在於開發團隊把「已登入」當成了「有權限」。

- **認證（Authentication，簡稱 AuthN）** 回答的是*「你是誰？」* 缺少、過期或偽造的憑證在這裡就會被擋下，回傳 `401 Unauthorized`。
- **授權（Authorization，簡稱 AuthZ）** 回答的是*「你被允許對這筆特定資源做這個操作嗎？」*

許多 SaaS 應用把 AuthN 做得滴水不漏——簽章 token、`HttpOnly` session cookie、多因素認證（MFA，Multi-Factor Authentication）一應俱全——卻依然漏光所有客戶的帳單資料，因為路由處理器只檢查呼叫者*有沒有登入*，沒檢查呼叫者*是不是網址裡這筆資料的主人*。

## IDOR 在實戰中怎麼發生

假設一個多租戶 SaaS 平台裡，Tenant A 與 Tenant B 都是合法付費客戶。屬於 Tenant B 的攻擊者正常登入後，打開瀏覽器的 Network 分頁，看到自己查詢專案的請求是 `GET /v1/projects/proj_102`。接著他直接拿自己的合法 token，把 ID 換成別人的重送一次：

```http
GET /v1/projects/proj_101 HTTP/1.1
Host: api.example.com
Authorization: Bearer <valid_token_for_tenant_B>
```

如果 API 處理器信任了認證中介層，查詢資料庫時卻只用資源 ID 當條件：

```ts
// 壞例子：有檢查 AuthN（req.user 存在），但漏了 AuthZ（租戶所有權）
app.get('/v1/projects/:id', requireAuth, async (req, res) => {
  const project = await db.query(
    'SELECT * FROM projects WHERE id = $1',
    [req.params.id],
  );
  if (!project.rows[0]) return res.status(404).json({ error: 'Not found' });
  return res.json(project.rows[0]);
});
```

**造成的影響：** Tenant B 拿著完全合法的登入 token，直接讀走了 Tenant A 的私密專案。如果 `PATCH` 或 `DELETE` 路由也有同樣的寫法，Tenant B 就能竄改甚至刪除 Tenant A 的資料。

### 為什麼 UUID 不能取代授權檢查

很多人以為把流水號（`101`、`102`）換成 **UUID（Universally Unique Identifier，通用唯一識別碼）** 像 `550e8400-e29b-41d4-a716-446655440000` 就安全了。UUID 只能擋住無腦遞增掃描，**擋不住 IDOR**。資源 ID 在日常運作中到處都會外洩：

- 分享出去的預覽連結、匯出的 PDF 與客服工單
- 瀏覽器歷史紀錄與送給第三方網站的 `Referer` 標頭
- 伺服器日誌、錯誤追蹤系統與分析工具的紀錄

靠「別人猜不到 ID」當防線，只要漏出一筆就全盤破功。即使攻擊者手上已經有完整 UUID，授權層依然必須嚴格驗證所有權。

## 每一筆查詢都綁上呼叫者的 `tenant_id`

最可靠的修法，是把所有權條件直接寫進每一次讀取、更新與刪除的查詢中，而且 `tenant_id` **只能從已驗證的 session 或 token 上下文取得**——絕不能採信 `req.body`、`req.query` 或用戶端自己帶來的標頭：

```ts
// 正確寫法：tenant_id 取自已驗證的 AuthN 上下文，在同一條查詢裡強制過濾
app.get('/v1/projects/:id', requireAuth, async (req, res) => {
  const { tenantId } = req.auth; // 來自已驗證的 session 或 token
  const result = await db.query(
    `SELECT id, name, status, updated_at
     FROM projects
     WHERE id = $1
       AND tenant_id = $2`,
    [req.params.id, tenantId],
  );
  if (!result.rows[0]) return res.status(404).json({ error: 'Not found' });
  return res.json(result.rows[0]);
});
```

這條規則必須涵蓋**所有層級的資源**，不能只做在最外層物件。實務上最常漏掉 IDOR 的地方正是子資源路由：

- `GET /v1/invoices/:invoiceId/download`
- `DELETE /v1/projects/:projectId/versions/:versionId`
- `GET /v1/exports/:exportId`

如果子資料表（例如 `project_versions`）沒有自己的 `tenant_id` 欄位，查詢時就必須 join 父表（`JOIN projects p ON p.id = v.project_id WHERE v.id = $1 AND p.tenant_id = $2`），或是直接把 `tenant_id` 冗餘存進子表並加上複合外鍵 `(project_id, tenant_id)`。為了縱深防禦，建議搭配 PostgreSQL 的 **RLS（Row-Level Security，資料列層級安全）**，就算應用程式不小心漏寫 `WHERE` 條件，資料庫本身也會擋住跨租戶存取（見[資料庫層級完整性](/blog/database-level-integrity)）。

## 所有權之外：RBAC、ABAC、BFLA 與 Mass Assignment

租戶隔離解決的是*「這筆資料屬於哪一家公司」*。但在同一家公司內部，還必須防範 OWASP API Top 10 的另外兩類授權漏洞：

1. **功能層級授權——API5:2023 BFLA（Broken Function Level Authorization）：**
   Tenant A 裡的 `viewer` 成員，絕不能因為前端藏了按鈕，就被假設不會呼叫 `DELETE /v1/tenants/billing` 或 `POST /v1/team/invite`。把 `tenant_id` 隔離與 **RBAC（Role-Based Access Control，基於角色的存取控制）** 結合——在後端中介層明確檢查角色權限（`owner`、`admin`、`member`、`viewer`）；若規則還取決於資源屬性（例如「`member` 只能編輯自己建立且狀態為 `draft` 的帳單」），則採用 **ABAC（Attribute-Based Access Control，基於屬性的存取控制）**。
2. **欄位層級授權——API3:2023 BOPLA（Broken Object Property Level Authorization／Mass Assignment 批次賦值）：**
   如果直接把 `req.body` 塞進 ORM 的 `update()`，攻擊者只要多送 `{"role": "admin"}` 或 `{"tenant_id": "ten_victim"}` 就能提權或篡改歸屬：

```ts
// 壞例子：把未過濾的請求欄位直接展開寫進資料庫
await db.users.update({ where: { id: userId }, data: req.body });

// 正確寫法：用明確的白名單 schema 剝除所有非預期欄位
const updateProfileSchema = z.object({
  displayName: z.string().min(1).max(80),
  timezone: z.string().max(64),
});
const safeInput = updateProfileSchema.parse(req.body);
await db.users.update({
  where: { id: userId, tenantId },
  data: safeInput,
});
```

## 維運權衡：跨租戶 ID 回 `404` 還是 `403`

當 Tenant B 請求屬於 Tenant A 的資源 ID 時，HTTP 狀態碼選錯就會變成資訊外洩管道：

| 情境 | 建議狀態碼 | 原因 |
| --- | --- | --- |
| 缺少、過期或無效的憑證 | `401 Unauthorized` | 呼叫者未通過 AuthN，請重新登入。 |
| 請求其他租戶的資源 ID（Tenant B 查 `proj_101`） | **`404 Not Found`** | 讓「屬於別人的 ID」與「根本不存在的 ID」回應完全一致，徹底封死 ID 列舉探測。 |
| 同租戶內但角色權限不足（`viewer` 呼叫 `POST /v1/team/invite`） | **`403 Forbidden`** | 呼叫者本來就屬於該租戶也知道該功能存在，回 `403` 能提供清楚的介面提示，且不會洩漏他方租戶資料。 |
| 超過方案額度或功能限制 | `403 Forbidden` | 對已認證租戶的明確政策拒絕。 |

跨租戶查詢回傳 `404` 也能自然搭配 `WHERE id = $1 AND tenant_id = $2`：查不到資料就直接回 `404`，連第二次查詢「這筆資料到底存不存在」都省下來。切記不要在錯誤訊息裡寫出 `"Project belongs to another tenant"` 這類會暴露存在性的提示。

## 在 CI 裡用自動化測試證明租戶隔離

人工 code review 看得出明顯的 `WHERE id = $1`，卻很容易漏掉巢狀子路由與背景匯出端點。在 CI 的端對端測試套件裡加入一份**跨租戶隔離矩陣**：

1. 建立 **Tenant A**（含 `admin` 與 `viewer`）與 **Tenant B**（含 `admin`）。
2. 以 Tenant A 的 `admin` 在每一類資源各建一筆資料（`project`、`version`、`invoice`、`export`）。
3. 以 Tenant B 的 `admin` 對每一筆 Tenant A 的資源 ID 依序發送 `GET`、`PATCH`、`DELETE`——**斷言全部回傳 `404`**，並確認資料庫裡 Tenant A 的資料毫髮無傷。
4. 以 Tenant A 的 `viewer` 呼叫管理員路由（`POST /v1/team/invite`、`DELETE /v1/projects/:id`）——**斷言回傳 `403`**。
5. 在 `PATCH /v1/profile` 夾帶 `tenant_id` 與 `role: "admin"` 測試 Mass Assignment——斷言這些欄位被拒絕或忽略。

> [!PRINCIPLE] 核心原則
> 認證證明你是誰，授權證明你能對哪一筆資源、哪一個動作、哪幾個欄位動手。每條查詢都綁死已驗證的 `tenant_id`、在後端強制執行 RBAC／ABAC、對跨租戶 ID 一律回傳 `404` 杜絕列舉，並用 CI 跨租戶測試持續驗證每一類資源。
