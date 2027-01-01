---
title: "服務邊界與界限上下文"
---

**你會學到：** Domain-Driven Design（DDD）的界限上下文（bounded context）與通用語言（ubiquitous language）如何劃出乾淨的服務接縫、為什麼按資料表切微服務會造出充滿 N+1 Remote Procedure Call（RPC）鏈的分散式單體、如何重構 Order／Inventory／Billing 的服務邊界，以及如何在 Continuous Integration（CI）裡把關耦合指標。

微服務架構裡最昂貴的單一錯誤，就是把服務邊界劃錯地方。一條劃錯的網路邊界，比寫錯的類別繼承樹難改得多：一旦兩個團隊圍繞著漏水的合約各自部署，之後每次改功能都會逼出同步發布與連鎖逾時。好的服務邊界是沿著**商業能力與資料所有權**來劃，而不是沿著資料庫裡的名詞。

## 界限上下文與通用語言

在 **Domain-Driven Design（DDD）** 裡，**界限上下文（bounded context）** 是一條明確的邊界，在這個邊界內，領域模型與它的詞彙——也就是**通用語言（ubiquitous language）**——只會有唯一、不含糊的意義。以一個 Software as a Service（SaaS）電商平台來說，「Product（商品）」這個詞在不同領域裡的意思完全不同：

| 界限上下文 | 「Product」在這裡的意思 | 擁有的核心欄位 | 變動頻率 |
| --- | --- | --- | --- |
| Catalog（商品目錄） | 呈現給買家的行銷商品頁 | `sku`、`title`、`description`、`media_urls`、`category_tags` | 高（商品企劃每天都在改） |
| Inventory（庫存） | 實體或已保留的庫存單位 | `sku`、`warehouse_id`、`available_qty`、`reserved_qty` | 即時（每次結帳與補貨都變動） |
| Billing / Pricing（帳務／定價） | 應稅明細與營收規則 | `sku`、`unit_price_cents`、`currency`、`tax_code` | 受控（財務規則與季度促銷） |

如果硬要做一個大一統的 `Product` 微服務把這三組欄位全包在一起，商品企劃、倉儲人員和財務工程師就會被迫共用同一個 schema、同一條部署流程和同一套可用性規格。正確做法是讓每個界限上下文只存自己擁有的屬性，彼此透過共用識別碼（`sku`）關聯。

### 資料所有權是最硬的那條線

一個界限上下文只有在**資料所有權邊界**具備排他性時才算真正成立：

- **每一項事實只有一個寫入者。** 只有 Inventory 能改動 `available_qty`；只有 Billing 能計算並記錄發票總額。
- **禁止跨服務直連資料庫讀取。** 其他服務絕對不能連到 Inventory 的 PostgreSQL 實例，連唯讀副本也不行。如果 Orders 在結帳時需要商品價格，要嘛由 API 呼叫帶入已簽章的價格快照，要嘛讀取由非同步事件更新的本機投影。
- **在邊界上做上下文轉換。** 兩個上下文互動時，透過 **Anti-Corruption Layer（ACL）** 明確轉換模型，上游 schema 改動才不會滲透進下游的領域邏輯。

至於服務在不共用資料庫的前提下要怎麼跨邊界查詢資料，請見[每個服務獨立資料庫、CQRS 與資料組合](/blog/database-per-service-cqrs-and-composition)。

## 為什麼按實體做 CRUD 切分會失敗

剛接觸微服務的團隊，常會看著原本的 Entity-Relationship Diagram（ERD），把每一張主要資料表各自包成一個服務：`UsersService`、`ProductsService`、`OrdersService`、`OrderItemsService`、`AddressesService`。這種**按實體做 Create, Read, Update, and Delete（CRUD）切分**的做法，幾乎必然造出**分散式單體（distributed monolith）**。

看看在這種按實體切分的系統裡，當使用者打開訂單確認頁或送出訂單時會發生什麼事：

1. **囉唆的 N+1 RPC 呼叫鏈。** `OrdersService` 先向 `OrderItemsService` 撈出 20 筆 `order_items`，接著在迴圈裡逐筆呼叫 `ProductsService` 查商品名稱、呼叫 `PricingService` 查價格，再呼叫 `UsersService` 和 `AddressesService`。一次使用者請求瞬間扇出成 43 次同步網路跳點。
2. **疊加的長尾延遲。** 就算每一次內部 RPC 的第 99 百分位（p99）延遲只有 30 毫秒，連續或平行串起幾十次呼叫，端到端 p99 就會突破整整一秒；而且只要每個實體服務的可用性 Service Level Objective（SLO）是 99.9%，串接五個服務之後，整體可用性就會掉到 99.5%。
3. **同步鎖死的發布。** 只是要加一個新的折扣欄位，就得同時改 `PricingService`、`OrderItemsService`、`OrdersService` 和 gateway 並協調一起上線，因為商業規則被抹散在四個實體外殼裡。

實體服務本質上只是包了一層 Hypertext Transfer Protocol（HTTP）負擔的遠端資料表。微服務該擁有的是**商業行為與不變量（invariants）**，而不是薄薄一層 CRUD getter 和 setter。

## 錯誤示範與修正：重構 Order、Inventory 與 Billing 的邊界

假設一個電商平台要完成訂單確認、保留庫存與扣款。

**錯誤示範（貧血 CRUD 服務加上囉唆的編排）：** `CheckoutService` 用細碎的讀寫呼叫伸手進三個實體服務，把商業不變量寫在並不擁有資料的呼叫端裡。

```ts
// Bad: entity-based CRUD calls leak business invariants across network hops
export async function confirmCheckout(orderId: string) {
  const order = await httpGet(`/orders-crud/orders/${orderId}`);
  const items = await httpGet(`/order-items-crud/items?orderId=${orderId}`);

  // N+1 RPC loop: checks and mutates inventory one row at a time over HTTP
  for (const item of items) {
    const stock = await httpGet(`/inventory-crud/skus/${item.sku}`);
    if (stock.available < item.qty) {
      throw new Error(`Out of stock: ${item.sku}`);
    }
    // Race condition: another checkout can read the same stock before this PUT lands
    await httpPut(`/inventory-crud/skus/${item.sku}`, {
      available: stock.available - item.qty,
    });
  }

  // Billing logic duplicated in caller instead of owned by Billing
  const totalCents = items.reduce((sum, i) => sum + i.unitPriceCents * i.qty, 0);
  await httpPost('/billing-crud/charges', { orderId, amountCents: totalCents });
  await httpPatch(`/orders-crud/orders/${orderId}`, { status: 'CONFIRMED' });
}
```

這種寫法在正式環境負載下會用三種方式出事：`available` 會遭遇經典的先檢查再寫入（check-then-act）競態條件、購物車品項一多就會引發 N+1 RPC 風暴，而且只要帳務扣款逾時，被扣掉的庫存就會永久卡死。

**修正寫法（以能力為單位的界限上下文與粗粒度指令）：** `Orders` 擁有整份訂單聚合（包含明細與價格快照），`Inventory` 擁有帶過期 Time-to-Live（TTL）的原子批次保留，而 `Billing` 擁有稅額計算與冪等扣款。

```ts
// Fixed: coarse-grained capability calls; each service enforces its own invariants
export async function confirmOrder(orderId: string, ctx: { traceId: string }) {
  // Orders owns both the order header and its line items in one local aggregate
  const order = await ordersRepo.loadAggregate(orderId);

  // Single atomic, idempotent command to Inventory (no N+1 loop, no read-modify-write race)
  const reservation = await inventoryClient.reserveBatch({
    idempotencyKey: `reserve:${order.id}`,
    orderId: order.id,
    ttlSeconds: 900,
    lines: order.lines.map((l) => ({ sku: l.sku, qty: l.qty })),
  });

  // Billing owns tax/total verification and idempotent charge creation
  const payment = await billingClient.authorizePayment({
    idempotencyKey: `pay:${order.id}`,
    orderId: order.id,
    currency: order.currency,
    quotedLines: order.lines,
  });

  // Persist local state transition and emit OrderConfirmed via Transactional Outbox
  await ordersRepo.markConfirmedWithOutbox(order.id, {
    reservationId: reservation.id,
    paymentId: payment.id,
  });
}
```

在 `Inventory` 內部，批次保留會跑在單一本機資料庫交易裡，透過原子條件更新（`UPDATE stock SET available_qty = available_qty - $1, reserved_qty = reserved_qty + $1 WHERE sku = $2 AND available_qty >= $1`）徹底消除競態條件。如果 `billingClient.authorizePayment` 失敗，就由補償動作釋放保留庫存——這套模式會在[Saga 模式與補償動作](/blog/saga-pattern-and-compensating-actions)與[Transactional Outbox、CDC 與冪等性](/blog/transactional-outbox-cdc-and-idempotency)詳細說明。

## 耦合指標與維運取捨

怎麼判斷一條服務邊界現在是健康的，還是在默默腐化？在你的服務目錄旁持續追蹤四個可量測的訊號：

| 指標 | 健康訊號 | 警訊 |
| --- | --- | --- |
| **時間耦合（共同變動率）** | 多數功能只需要改動 1 個服務 | 超過 30% 的 pull request 需要固定 2–3 個服務協調一起部署 |
| **同步呼叫深度** | 關鍵使用者路徑只有 1–2 個跳點 | 出現 4 層以上的同步 RPC 鏈，只要最末端變慢就卡住整個請求 |
| **單次請求扇出量** | 有上限的批次呼叫（每項能力 1 次呼叫） | 隨購物車或清單長度線性成長的無上限迴圈（N+1 RPC） |
| **合約變動頻率** | 只做向後相容的新增式 schema 變更 | 頻繁出現破壞性的欄位改名，逼著 client 和 server 同時升級 |

維運上的取捨是雙向的：**較粗粒度的服務**能減少網路跳點、簡化交易並降低維運成本，代價是部署單位變大、爆炸半徑稍微寬一點；**較細粒度的服務**能把擴充與合規隔離得很緊，但會成倍增加網路延遲、合約維護成本與分散式故障路徑。只要兩個服務總是同時修改、擴充特性又一樣，把它們合併回同一個界限上下文是工程上的勝利，不是倒退。

## 在 CI 中驗證服務邊界

把邊界紀律自動化進 CI，才能在合併前就抓出架構偏移：

1. **合約與 schema 相容性檢查。** 對 Protocol Buffers（Protobuf）跑 `buf breaking --against '.git#branch=main'`，或對 OpenAPI 規格跑 `oasdiff breaking`，防止任何服務悄悄破壞下游消費者。詳見[同步 RPC、REST、gRPC 與 Schema 演進](/blog/sync-rpc-rest-grpc-and-schema-evolution)。
2. **服務依賴清單檢查。** 維護一份機器可讀的 `service-catalog.yaml` 宣告允許的上游到下游呼叫邊，只要有服務引入禁止的同步呼叫或循環依賴（A → B → A），就直接讓 CI 失敗。
3. **在整合測試裡偵測 N+1 RPC。** 在元件或合約測試裡對往外發出的 HTTP／gRPC 呼叫次數設下嚴格上限——例如確認一筆包含 25 個品項的訂單，對 `Inventory` 和 `Billing` 最多各只能發出 1 次呼叫。

```yaml
# .github/workflows/boundary-checks.yml (excerpt)
jobs:
  boundary-guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Check backward-compatible API contracts
        run: buf breaking proto --against '.git#branch=main'
      - name: Reject cyclic service dependencies
        run: node scripts/check-service-graph.mjs --max-sync-depth 3
      - name: Verify bounded RPC fan-out on checkout
        run: npm test -- tests/checkout-fanout.test.ts
```

在 20 秒的 CI 任務裡抓出 N+1 RPC 迴圈或循環依賴，遠比在限時搶購當下才發現便宜無數倍。

> [!WARNING] 共用實體陷阱
> 如果兩個服務因為每次 schema 變動都要一起改而無法獨立部署，你擁有的不是微服務——而是付了網路延遲卻拿不到任何自主性的分散式單體。把它們合併，或是改以商業行為與資料所有權重劃邊界。

> [!PRINCIPLE] 核心原則
> 微服務要沿著 Domain-Driven Design 的界限上下文與排他性資料所有權來切分，絕不要照資料表來切；對外提供粗粒度的商業能力，讓每個服務都在本機守住自己的不變量。
