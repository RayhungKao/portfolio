---
title: "每個服務獨立資料庫、CQRS 與 API composition"
---

**你會學到：** 為什麼共用資料庫會摧毀獨立部署與 schema 演進、如何用 API composition 或 Command Query Responsibility Segregation（CQRS）物化投影取代跨資料庫 JOIN、如何在 User Interface（UI）裡處理 eventual consistency，以及如何在 Continuous Integration（CI）中守住資料庫邊界。

把應用程式拆成多個可獨立部署的服務，卻讓它們全部連向同一台 PostgreSQL，是分散式系統初期最常見的錯誤之一。表面上你有微服務；實際上線後，你得到的是一座分散式單體：每次修改欄位，各團隊還是得一起協調 schema migration；某個服務裡一條很慢的報表查詢，就會把另一個服務的 connection pool 耗光；沒有任何服務敢放心改欄位型別，因為沒人知道其他 repository 裡藏了哪些直接查詢。

**Database per service（每個服務獨立資料庫）** 模式把每個服務的資料儲存變成私有邊界來解除這種耦合。其他服務不能讀它的資料表、不能 JOIN 它的 view，也不能用它的帳密連線。所有跨服務互動都必須經過有版本控管的 Application Programming Interface（API）或事件串流。但一旦畫下這條邊界，馬上會遇到一個新問題：如果一個畫面需要同時顯示三個服務的資料，該怎麼辦？

## 為什麼共用資料庫會扼殺自主性

當兩個服務共用同一張資料表，這張表就成了一份沒有文件、也沒有版本控管的隱性契約。想像 Orders 服務和 Billing 服務同時查詢 `public.customers`：

```sql
-- 錯誤示範：Billing 服務直接跨界查詢 Orders 與 Customers 的資料表
SELECT o.id, o.total_cents, c.email, c.billing_tier
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.status = 'confirmed'
  AND c.billing_tier = 'enterprise';
```

幾乎立刻會出現三種故障模式：

1. **獨立部署失效。** Customers 團隊想把 `billing_tier` 正規化，拆成另一張帶有生效日期的 `subscriptions` 表。在找出並改完公司裡所有隱藏的 `JOIN` 之前，他們根本不敢安全部署這個 migration。
2. **運算資源與鎖定互相搶奪。** Billing 裡一條沉重的分析查詢，或一次沒加索引的 `ALTER TABLE` 鎖表，就會把 Orders 的結帳寫入整片卡住，因為兩者共用同一個主資料庫引擎、Input/Output Operations Per Second（IOPS）與 lock manager。
3. **被迫共用單一儲存引擎。** 所有團隊都被綁在同一個關聯式資料庫與升級排程上，即使搜尋服務需要倒排索引，或動態牆需要 append-only 的寬欄儲存也一樣。

幫每個服務配置獨立資料庫——或者至少獨立的 schema，搭配對其他 schema 零權限的專屬資料庫角色——才能拿回自主性。其他服務看不到內部資料表，自然不會因為內部重構而壞掉：

```sql
-- 正確做法：每個服務使用專屬角色與 schema（最小權限隔離）
CREATE ROLE orders_svc LOGIN PASSWORD '...';
CREATE SCHEMA orders_data AUTHORIZATION orders_svc;
REVOKE ALL ON SCHEMA public FROM orders_svc;
ALTER ROLE orders_svc SET search_path = orders_data;
```

在正式環境中，拆成獨立資料庫執行個體（或獨立的 serverless cluster）還能隔離 CPU、記憶體、備份時段與故障切換的影響範圍。在[從單體遷移到微服務](/blog/migrating-from-monolith-and-team-topology)的過渡期，同一叢集裡的邏輯 schema 是務實的中繼步驟，前提是角色權限必須嚴格禁止跨 schema 讀取。

> [!WARNING] 共用 read replica 依然是共用 schema
> 讓服務 B 改連服務 A 的 read replica，可以避開寫入鎖定爭搶，但**並沒有**解除 schema 耦合。只要服務 A 改了欄位名稱，服務 B 下一次部署照樣會壞。

## 不用 JOIN，怎麼回答跨服務查詢

拿掉跨資料庫 `JOIN` 之後，組合讀取主要有兩種模式：**API composition**，以及搭配物化投影（materialized projection）的 **Command Query Responsibility Segregation（CQRS）**。

| 面向 | API composition | CQRS 物化投影 |
| --- | --- | --- |
| 運作方式 | 由組合層（通常是 [API Gateway 或 BFF](/blog/api-gateway-bff-and-service-mesh)）在讀取時呼叫各個資料擁有者，再於記憶體中合併 JSON | 下游服務訂閱領域事件，維護一張針對該查詢最佳化的反正規化本地讀取表 |
| 一致性 | 趨近即時（以請求當下為準） | 最終一致性（通常有幾十到幾百毫秒的延遲） |
| 延遲與可用性 | 受限於最慢的上游呼叫；任一上游故障都會讓畫面降級 | 單次本地讀取；上游服務停機時仍可提供服務 |
| 篩選、排序與分頁 | 跨服務極難處理——無法有效率地對兩組遠端資料做 `ORDER BY` 或分頁 | 支援原生 SQL 或搜尋引擎的分頁、篩選與全文檢索 |
| 維運成本 | 低——不需要額外儲存空間或事件消費者 | 較高——需要維護事件管線、監控落後延遲與投影重建工具 |

### 模式一：API composition

API composition 很適合「已知 ID 查明細」的畫面，例如訂單明細頁需要訂單品項、客戶顯示名稱與目前物流狀態。組合層平行發起請求，幫每個呼叫設好嚴格逾時，並在非關鍵服務變慢時優雅降級：

```ts
// 在 Backend for Frontend（BFF）中平行 fan-out 進行 API composition
export async function getOrderDetail(orderId: string, signal: AbortSignal) {
  const order = await ordersClient.getOrder(orderId, { signal });

  const [customerResult, shipmentResult] = await Promise.allSettled([
    customersClient.getSummary(order.customerId, { signal }),
    shippingClient.getStatus(order.id, { signal }),
  ]);

  return {
    ...order,
    customer: customerResult.status === 'fulfilled'
      ? customerResult.value
      : { id: order.customerId, name: 'Unavailable' },
    shipment: shipmentResult.status === 'fulfilled'
      ? shipmentResult.value
      : { status: 'pending_lookup' },
  };
}
```

但遇到列表頁，API composition 很快就會撞牆。如果後台管理介面要求「過去 30 天內、金額超過 \$500、物流延誤的企業客戶訂單，依客戶名稱排序，取第 4 頁」，組合層根本無法把這個篩選條件下推到任何單一服務。把幾千筆資料拉過網路再在記憶體中合併與分頁，會讓每一次載入都變成記憶體尖峰與延遲懸崖。

### 模式二：CQRS 與物化讀取模型

**Command Query Responsibility Segregation（CQRS）** 把寫入模型（由各服務擁有的正規化資料表，用來守住業務不變條件）與一或多個讀取模型（針對特定查詢最佳化的反正規化檢視）分開。

當 Orders 建立訂單、Customers 更新方案等級，或 Shipping 將包裹標記為延誤時，各服務會透過 [Transactional Outbox](/blog/transactional-outbox-cdc-and-idempotency) 發布不可變的領域事件。Order Search 服務消費這些事件，並更新一張扁平的投影表：

```sql
-- 由 Order Search 服務獨自擁有的反正規化讀取模型
CREATE TABLE order_search_view (
  order_id        UUID PRIMARY KEY,
  customer_id     UUID NOT NULL,
  customer_name   TEXT NOT NULL,
  billing_tier    TEXT NOT NULL,
  total_cents     BIGINT NOT NULL,
  shipment_status TEXT NOT NULL,
  created_at      TIMESTAMPTZ NOT NULL,
  last_event_seq  BIGINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_order_search_filter
  ON order_search_view (billing_tier, shipment_status, created_at DESC);
```

因為 `order_search_view` 完全屬於查詢服務，你可以盡情為它加索引、把它放進 Elasticsearch 或 PostgreSQL，讓複雜的分頁查詢在個位數毫秒內完成——即使 Shipping 服務正在停機維護也不受影響。

有兩條維運守則能讓 CQRS 長期好維護：

1. **讓投影具備冪等性且不怕亂序。** 幫每筆實體記錄單調遞增的版本號或序號（`last_event_seq`），確保重送或遲到的事件永遠不會覆蓋較新的狀態。
2. **讓投影隨時可以重建。** 把讀取模型當成可拋棄的衍生狀態，只要新增欄位或修正投影 bug，就能從事件日誌或快照回填端點重新建立。

## 在 UI 中處理最終一致性

採用 CQRS 後，使用者按下「更新方案等級」寫入 Customers 服務、收到 HTTP `200 OK`，接著立刻重新整理訂單儀表板——卻在事件傳遞的 150 毫秒空窗內看到舊的方案等級。忽略這段空窗，只會換來一堆「我按了儲存卻沒生效」的客服工單。

三個務實手法可以在不破壞解耦的前提下，撫平同步延遲：

- **直接用寫入回應更新畫面。** `POST` 或 `PATCH` 成功後，直接用寫入端點回傳的權威狀態更新前端本地狀態，不要立刻重新抓取還沒追上的讀取模型。
- **版本權杖（read-your-own-writes 提示）。** 寫入端點回傳單調遞增的 `version` 或 `etag`。前端查詢讀取模型時帶上 `?minVersion=42`。如果投影還沒追到第 `42` 版，讀取端點可以短暫等待（例如最多 200 毫秒），或僅針對這筆資料回退查詢寫入服務。
- **在 UI 中明確呈現非同步狀態。** 對於結帳或發票開立等多步驟流程，直接顯示清楚的中介狀態（例如「付款處理中…」、「報表更新中…」），再透過 Server-Sent Events（SSE）或短週期輪詢更新，直到投影追上為止。

如同[實務上的一致性](/blog/consistency-in-practice)與[分散式謬誤與 CAP/PACELC](/blog/distributed-fallacies-and-cap-pacelc)所談的，最終一致性不是要藏起來的缺陷，而是一項明確的產品與使用體驗權衡。

## 在 CI 中驗證

如果沒有自動化檢查把關，資料庫邊界會在一次次 pull request 中悄悄被侵蝕：

1. **帳密與連線字串靜態檢查。** 在 CI 中驗證每個服務的部署設定檔只引用自己的資料庫 secret（例如 `ORDERS_DATABASE_URL`），絕不掛載其他服務的連線憑證。
2. **SQL 靜態分析。** 檢查 migration 與查詢檔案，確認沒有任何 SQL 或 ORM 模型跨界引用其他服務的 schema 前綴（例如在 `orders-service` repository 裡禁止出現 `customers.`）。
3. **投影契約與重建測試。** 在 CI 啟動臨時資料庫容器，把錄製好的領域事件——包含重複投遞與亂序事件——送進 CQRS projector，斷言產出的讀取模型與預期快照完全一致。

> [!PRINCIPLE] 核心原則
> 每個服務獨占自己的資料：其他服務不得讀寫它的資料表。簡單的依 ID 查詢用 API composition，需要跨服務篩選與高可用讀取時用 CQRS 物化投影，並在 UI 中明確消化短暫的同步延遲。
