---
title: "非同步訊息：佇列、事件串流與 Dead-Letter Queue"
---

**你會學到：** 任務佇列與只增不減事件串流的選擇、競爭消費者與可重播 consumer group 的差異、如何用 partition key 保證單一實體順序，以及如何處理 poison pill、Dead-Letter Queue（DLQ）、背壓與消費延遲告警。

同步呼叫把呼叫端的可用性與延遲綁在每個下游相依服務上。當結帳改為發出 `OrderPlaced` 事件，而不是同步呼叫寄信、分析與倉儲服務，即使下游變慢或維護中，使用者仍能立刻收到回應。非同步訊息把生產者與消費者在時間、吞吐量與部署上徹底解耦。

但非同步 broker 分成**任務佇列（task queue）**與**只增不減的事件串流（append-only event stream）**兩種架構——選錯架構或漏掉 poison pill 隔離，就會讓解耦系統變成靜悄悄堆積或遺失工作的黑洞。

## 任務佇列與只增不減的事件串流

**任務佇列**（如 Amazon Simple Queue Service（SQS）、RabbitMQ）把訊息視為處理一次就刪除的工作項目，worker 確認（acknowledge）後 broker 即刪除。**只增不減的事件串流**（如 Apache Kafka、Apache Pulsar）則是持久化有序 commit log：消費者各自追蹤讀取位置（offset），訊息保留到期限到期（例如 7 天）或經 log compaction 清理。

| 面向 | 任務佇列（Amazon SQS、RabbitMQ） | 只增不減的事件串流（Apache Kafka、Apache Pulsar） |
| --- | --- | --- |
| 傳遞模型 | 確認後刪除訊息 | 保留數天或永久保存 |
| 扇出（Fan-out） | 需在佇列前加 topic 或 exchange | 原生支援多組獨立 consumer group 同讀 |
| 重播（Replay） | 確認後無法重播 | 重設 offset 即可重跑歷史資料 |
| 擴充單位 | 任意數量競爭 worker | 受限於 partition 數量 |
| 順序保證 | 盡力而為（或吞吐受限的 FIFO 佇列） | 單一 partition 內嚴格保序 |
| 維運負擔 | 託管 SQS 低；RabbitMQ 中等 | 較高（partition、rebalancing、儲存） |
| 適用場景 | 背景工作、webhook、寄信、發票 PDF | 領域事件、稽核軌跡、Change Data Capture（CDC）、分析 |

每則訊息代表指派給單一團隊 worker 池的**指令**（「產生發票 PDF」）且想輕鬆水平擴充時，選任務佇列。每則訊息代表多服務共享的**事實**（「訂單 4821 已付款」）——含未來新服務回補歷史資料——就選事件串流。

## 競爭消費者與 Consumer Group 重播

任務佇列採**競爭消費者（competing consumers）**：多個 worker 從同一個佇列拉取訊息，每則訊息透過 visibility timeout 暫租給一個 worker；若當機未確認，租約到期後由其他 worker 接手。

事件串流中，每個下游服務註冊自己的 **consumer group**。同一個 group 內每個 partition 同時最多指派給一個實例，避免重複處理；跨 group（如 `billing-service` 與 `search-indexer`）則各自維護 offset，依自身節奏讀取完整串流。

```text
Topic: orders.events (3 partitions)
  Partition 0: [e1] [e4] [e7]  ──► billing-group (offset 3)  │  analytics-group (offset 1)
  Partition 1: [e2] [e5]       ──► billing-group (offset 2)  │  analytics-group (offset 2)
  Partition 2: [e3] [e6] [e8]  ──► billing-group (offset 3)  │  analytics-group (offset 0)
```

因為 offset 只是不可變 log 的指標，`analytics-group` 修好 bug 後只要把 offset 倒回昨天早上就能重跑，不影響 `billing-group` 也不必請生產者重送。重播能力同時要求每個消費者具備 idempotency，詳見[交易式 Outbox、CDC 與冪等性](/blog/transactional-outbox-cdc-and-idempotency)。

## Partition key 與單一實體順序保證

整個系統的全局排序無法水平擴充：單一條有序佇列最終一定卡死在單一消費執行緒上。因此分散式系統改採**單一實體順序（per-entity ordering）**。你不在乎 Alice 的訂單是不是排在 Bob 的訂單前面，但你絕對在乎 Alice 的 `OrderCreated` 一定要在同筆訂單的 `OrderCancelled` 之前被處理。

在 Kafka 或 SQS First-In, First-Out（FIFO）佇列裡，只要把 **partition key**（或 `MessageGroupId`）設為實體識別碼（例如 `order_id` 或 `tenant_id`），就能達成單一實體順序。Broker 會對這個 key 做雜湊並固定導向同一個 partition，確保該實體的所有事件都依發送順序進入同一個 partition。

```ts
// Bad: no partition key (round-robin) lets OrderCancelled overtake OrderCreated
await producer.send({
  topic: "orders.events",
  messages: [{ value: JSON.stringify(event) }],
});

// Fixed: partition by aggregate ID so every event for one order stays ordered
await producer.send({
  topic: "orders.events",
  messages: [
    {
      key: event.orderId,
      value: JSON.stringify(event),
      headers: { "event-type": event.type, "schema-version": "1" },
    },
  ],
});
```

> [!WARNING] 小心熱點 partition key
> 當流量平均分散在數千個小型租戶時，以 `tenant_id` 當 partition key 運作良好；但如果某個企業大客戶佔了全部事件量的 60%，它對應的那單一 partition 就會成為永久瓶頸，其他 partition 卻閒著沒事做。只要業務不需要嚴格的跨實體租戶排序，就該改用更細粒度的實體 key（例如 `order_id`、`account_id`）。

另外要記得，替既有的 Kafka topic 增加 partition 會改變既有 key 的 `hash(key) % numPartitions` 對應關係，導致進行中的實體短暫失去順序。建立核心領域 topic 時，與其從 1 個 partition 起步，不如一開始就保守預留足夠數量（例如 12 或 24 個 partition）。

## Poison pill、Dead-Letter Queue 與背壓

**Poison pill（毒丸訊息）**是指每次消費者嘗試處理都會導致崩潰或驗證失敗的訊息——例如格式損毀的 JavaScript Object Notation（JSON）payload、缺少外鍵參照，或上游 bug 送出的未知 enum 值。若沒有隔離機制，單一一則 poison pill 就能讓整個 Kafka partition 永久卡死，或讓 SQS worker 陷入無窮重試、空燒 CPU。

比較未隔離與具備上限重試及 Dead-Letter Queue（DLQ）的消費者寫法：

```ts
// Bad: unhandled poison pill crashes the worker and stalls the partition forever
await consumer.run({
  eachMessage: async ({ message }) => {
    const payload = JSON.parse(message.value!.toString());
    await applyOrderEvent(payload); // Throws on malformed payload; offset never advances
  },
});
```

```ts
// Fixed: route non-retryable or exhausted poison pills to a DLQ with diagnostics
const MAX_ATTEMPTS = 3;

await consumer.run({
  eachMessage: async ({ topic, partition, message }) => {
    for (let attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
      try {
        await applyOrderEvent(parseOrderEvent(message.value));
        return;
      } catch (err) {
        if (!isTransientError(err) || attempt === MAX_ATTEMPTS) {
          await dlqProducer.send({
            topic: `${topic}.dlq`,
            messages: [{
              key: message.key,
              value: message.value,
              headers: {
                ...message.headers,
                "x-dlq-reason": String(err instanceof Error ? err.message : err),
                "x-dlq-origin": `${topic}:${partition}:${message.offset}`,
              },
            }],
          });
          return; // Advance offset only after DLQ write succeeds
        }
        await sleep(200 * 2 ** (attempt - 1));
      }
    }
  },
});
```

DLQ 是事故收件匣，不是垃圾桶。每條 DLQ 都必須具備三項防護：

1. **保留診斷中繼資料。** 在 header 附上原始 topic、partition、offset 與失敗原因，方便工程師追查根因。
2. **非零深度即告警。** 只要有訊息落入 DLQ 就通知負責團隊；沒人監控的 DLQ 會靜悄悄丟失客戶資料數個月。
3. **提供限速重送（redrive）。** 修好消費者 bug 後，以限速方式把 DLQ 訊息導回主 topic，避免一口氣倒回 50,000 筆訊息把資料庫打掛。

### 背壓與消費延遲告警

佇列與串流能吸收尖峰，但若生產者連續數小時跑得比消費者快，會把 worker 記憶體撐爆。限制同時處理中的訊息上限（`maxInFlight` 或 `prefetchCount`）以配合資料庫 connection pool 與記憶體預算，把自然**背壓（backpressure）**推回 broker。

以**時間延遲**為基準發出消費延遲告警（最舊未處理訊息超過 Service Level Agreement（SLA），例如 5 分鐘，或 SQS 的 `ApproximateAgeOfOldestMessage`），而非只看筆數：10,000 筆訊息對高速 worker 只要 2 秒，對 PDF 轉檔 worker 卻要 2 小時。下游降級時，將延遲告警搭配[熔斷器、隔艙與負載卸載](/blog/circuit-breakers-bulkheads-and-load-shedding)運作。

## 在 CI 中驗證訊息契約與 DLQ 路徑

非同步錯誤往往只在重試、亂序或 payload 損毀時才現形。在 Continuous Integration（CI）加入三項檢查：

1. **Schema 相容性檢查。** 在每個 pull request 驗證事件 schema（Protobuf、Avro 或 JSON Schema）的向後相容性，作法比照[同步 RPC、REST 與 gRPC 比較，以及 Schema 演進](/blog/sync-rpc-rest-grpc-and-schema-evolution)。
2. **Poison pill 整合測試。** 在 CI 啟動真實 broker 容器（Redpanda/Kafka 或 LocalStack SQS），對同一 partition key 先送錯誤訊息再送正常訊息，驗證錯誤訊息進入 `<topic>.dlq` 而正常訊息順利完成。
3. **Infrastructure-as-code 政策檢查。** 任何佇列或消費者若缺少 DLQ、保留期限或延遲告警設定，直接讓 CI 失敗。

```bash
# Example CI check verifying every Terraform SQS queue defines a redrive_policy (DLQ)
conftest test infra/messaging/*.tf --policy policy/sqs_dlq.rego
```

> [!PRINCIPLE] 核心原則
> 單一團隊擁有的背景工作選任務佇列，多服務共享的領域事實選只增不減的事件串流。用實體 ID 當 partition key 在不造成全局瓶頸下保序，把 poison pill 隔離到有監控且可重送的 DLQ，並以訊息滯留時間告警，別讓無聲的積壓演變成資料遺失事故。
