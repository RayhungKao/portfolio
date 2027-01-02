---
title: "Transactional Outbox、CDC 與冪等性"
---

**你會學到：** 為什麼在同一個請求處理器裡同時寫資料庫又發送 message broker 事件必然會靜默出錯、如何用 Transactional Outbox 搭配輪詢 relay 或 Change Data Capture（CDC）保證至少一次投遞、如何用去重資料表與 `Idempotency-Key` 標頭打造冪等消費者，以及如何在 Continuous Integration（CI）中測試當機復原。

每個事件驅動的微服務終究會遇到同一個需求：把狀態變更存進自己的資料庫，同時透過 Kafka、RabbitMQ 或 Amazon Simple Queue Service（SQS）這類 message broker 通知下游服務。在應用程式 handler 裡把這兩行連續寫在一起，本機開發時看起來完全無害，但上了正式環境，這卻是靜默資料損毀最穩定的來源之一。

## 雙寫陷阱（Dual-Write Trap）

看看一個建立訂單並發布 `order.created` 事件的 Orders 服務：

```ts
// 錯誤示範：跨兩個獨立系統（資料庫 + message broker）直接雙寫
export async function createOrderBad(input: CreateOrderInput) {
  const order = await db.query(
    `INSERT INTO orders (id, customer_id, total_cents) VALUES ($1, $2, $3) RETURNING *`,
    [input.id, input.customerId, input.totalCents]
  );

  // 如果這裡發生當機、OOM kill 或 broker 逾時，訂單已入庫卻永遠沒發出事件！
  await broker.publish('orders.events', {
    type: 'order.created',
    orderId: order.rows[0].id,
  });

  return order.rows[0];
}
```

把這兩個動作顛倒順序也救不了你：

- **先寫資料庫、再發事件：** 要是 pod 在這兩行之間當機、遇到 Out-Of-Memory（OOM）kill，或與 broker 短暫斷線，訂單已經寫進 PostgreSQL，但 Inventory 和 Billing 永遠不會收到通知。顧客付了錢，商品卻沒出貨。
- **先發事件、再寫資料庫：** 要是資料庫交易因為唯一鍵衝突或死結而 rollback，下游服務就會處理一筆根本不存在的幽靈 `order.created` 事件。
- **把發事件包進資料庫交易裡：** 等網路呼叫 message broker 的同時一直握著資料庫交易，只要網路一抖動就會把 connection pool 耗盡——而且就算 broker 已經收下訊息，後面的資料庫 `COMMIT` 依然可能失敗。

兩個獨立系統不可能在沒有分散式鎖定的情況下原子提交——而正如我們在 [Saga 模式與補償動作](/blog/saga-pattern-and-compensating-actions)看到的，Two-Phase Commit（2PC）在微服務間根本撐不住。

## Transactional Outbox 模式

**Transactional Outbox** 模式把「跨兩個系統的兩次寫入」縮減成「**同一個本地資料庫交易裡的兩次寫入**」。處理請求時不直接呼叫 broker，而是把業務資料列和一筆 outbox 事件列放進同一個 Atomicity, Consistency, Isolation, Durability（ACID）交易一起提交：

![Transactional Outbox and Saga compensation](diagram:microservices-saga-outbox)

```sql
CREATE TABLE outbox_events (
  id             UUID PRIMARY KEY,
  aggregate_type TEXT NOT NULL,
  aggregate_id   UUID NOT NULL,
  event_type     TEXT NOT NULL,
  payload        JSONB NOT NULL,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at   TIMESTAMPTZ
);

CREATE INDEX idx_outbox_unpublished
  ON outbox_events (created_at)
  WHERE published_at IS NULL;
```

```ts
// 正確做法：業務狀態與 outbox 事件列在同一個交易裡原子提交
export async function createOrder(input: CreateOrderInput) {
  return db.transaction(async (tx) => {
    const { rows } = await tx.query(
      `INSERT INTO orders (id, customer_id, total_cents) VALUES ($1, $2, $3) RETURNING *`,
      [input.id, input.customerId, input.totalCents]
    );

    await tx.query(
      `INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload)
       VALUES ($1, 'order', $2, 'order.created', $3)`,
      [crypto.randomUUID(), rows[0].id, JSON.stringify(rows[0])]
    );

    return rows[0];
  });
}
```

只要交易提交，事件就已持久寫入；如果交易 rollback，訂單跟事件都不會留下。接著再由獨立的 relay 行程讀取 `outbox_events`，把每一筆送到 message broker。

## 輪詢 Relay 與 Change Data Capture（CDC）

把資料從 `outbox_events` 送到 message broker 有兩種主流做法：

| 面向 | 輪詢 Relay（`SELECT ... FOR UPDATE SKIP LOCKED`） | Change Data Capture（CDC，例如 Debezium 讀取 PostgreSQL WAL） |
| --- | --- | --- |
| 運作方式 | 背景 worker 每 50–500 毫秒查詢尚未發布的資料列，送到 broker 後標記 `published_at` | CDC connector 追蹤資料庫的 Write-Ahead Log（WAL）複寫槽，把新增紀錄直接串流到 Kafka |
| 投遞延遲 | 受限於輪詢間隔（通常 100–500 毫秒） | 低於 50 毫秒的準即時串流 |
| 資料庫負載 | 會增加定期的 `SELECT`/`UPDATE` 查詢與索引變動；中低吞吐量下完全可控 | 對資料表幾乎無查詢負載，改為循序讀取 WAL 串流 |
| 維運複雜度 | 低——直接以現有技術棧的背景 worker 執行即可 | 較高——需維運 Kafka Connect / Debezium、邏輯複寫槽與 WAL 磁碟保留監控 |
| 嚴格順序 | 需要依 `aggregate_id` 妥善分區並搭配單一分區消費者 | 天然保留每個 WAL 串流的提交順序 |

對於每秒事件量在數千筆以下的團隊，搭配 PostgreSQL `FOR UPDATE SKIP LOCKED` 的輪詢 relay 往往是最好的起點：不需要多架任何基礎設施，也能靠多個 worker 副本水平擴展。當輪詢負載開始變得明顯、業務要求低於 100 毫秒的延遲，或多個服務都需要統一串流進 Kafka 時，再升級到 Debezium 的 **Change Data Capture（CDC）**。

> [!WARNING] 使用 CDC 時務必監控 PostgreSQL WAL 磁碟成長
> 一旦 Debezium 的複寫槽卡住，PostgreSQL 就無法回收舊的 Write-Ahead Log（WAL）區段。請務必設定 `max_slot_wal_keep_size` 並監控複寫槽落後量，避免壞掉的 connector 把主資料庫磁碟塞爆。

## 至少一次投遞與冪等消費者

不論是輪詢 relay 還是 CDC connector，提供的都是**至少一次投遞（at-least-once delivery）**，而不是端到端的恰好一次。假設 relay 把事件 `E-99` 送進 Kafka 後，在更新 `published_at = now()`（或提交 CDC offset）的前一刻當機，重啟後就會把 `E-99` 再送一次。

因此，[非同步訊息系統](/blog/async-messaging-queues-streams-and-dlq)裡的每一個消費者都必須具備**冪等性（idempotency）**：同一個 `event_id` 被處理兩次，最終狀態必須跟只處理一次完全相同。

在關聯式資料庫服務裡，最乾淨的做法是建立一張 `processed_events` 去重表，並在**同一個本地資料庫交易**中與業務寫入一起更新：

```sql
CREATE TABLE processed_events (
  event_id     UUID PRIMARY KEY,
  processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```ts
// 冪等消費者：去重紀錄與業務變更共用同一個交易
export async function handleOrderCreated(event: OrderCreatedEvent) {
  await db.transaction(async (tx) => {
    const inserted = await tx.query(
      `INSERT INTO processed_events (event_id) VALUES ($1) ON CONFLICT (event_id) DO NOTHING`,
      [event.id]
    );

    if (inserted.rowCount === 0) {
      // 重複投遞：直接安全確認，不再重複套用副作用
      return;
    }

    await tx.query(
      `INSERT INTO invoices (id, order_id, amount_cents) VALUES ($1, $2, $3)`,
      [crypto.randomUUID(), event.orderId, event.totalCents]
    );
  });
}
```

### 用 `Idempotency-Key` 保護 HTTP 寫入端點

同樣的原則也適用於 Hypertext Transfer Protocol（HTTP）的同步重試。當行動端 App 或 [API Gateway](/blog/api-gateway-bff-and-service-mesh) 在閘道逾時後重送 `POST /v1/payments`，會在標頭帶上由用戶端產生的 `Idempotency-Key`（通常是 Universally Unique Identifier，UUID）。伺服器把 `(idempotency_key, request_hash, response_status, response_body)` 和付款寫入放進同一個交易。之後如果相同的 key 帶著相同 payload 雜湊再次抵達，就直接重播已存的回應；如果相同 key 卻帶著不同 payload，則回傳 `422 Unprocessable Entity` 揪出呼叫端的 bug。

### 清理 Outbox 與去重資料表

放任 `outbox_events` 和 `processed_events` 無限成長，最後一定會撐爆磁碟並拖慢索引。建議依天或依週對這兩張表做分區（例如使用 PostgreSQL 宣告式範圍分區，依 `created_at` / `processed_at` 切分），超過保留期（常見為 7 到 30 天，務必長於 broker 保留期或重播視窗）後直接 `DROP` 舊分區。

## 在 CI 中驗證

Outbox 與冪等性的漏洞都藏在當機與重複投遞的邊界裡，應該直接在 CI 中自動化演練：

1. **模擬發布與確認之間的當機。** 在整合測試中讓 relay 替身在發布到 broker 後立刻拋出錯誤，接著重啟 relay 把重複事件送給消費者，斷言業務資料表裡依然只有一筆紀錄。
2. **同時重複投遞測試。** 用 `Promise.all` 把兩筆相同 `event_id` 的事件同時打進消費者，驗證 `processed_events` 的主鍵唯一限制能擋下重複執行，且不會拋出未處理的例外。
3. **Outbox 查詢執行計畫檢查。** 在 CI 裡對預先塞入測試資料的 `outbox_events` 執行 `EXPLAIN`，確認 relay 查詢確實命中部分索引（`WHERE published_at IS NULL`），而非全表掃描。

> [!PRINCIPLE] 核心原則
> 永遠不要直接對資料庫和 message broker 雙寫。把業務狀態與 outbox 事件放進同一個本地 ACID 交易提交，透過輪詢 relay 或 CDC 提供至少一次投遞，並為每個消費者配上同交易內的去重檢查。
