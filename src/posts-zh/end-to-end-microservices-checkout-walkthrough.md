---
title: "端對端實戰演練：同時遭遇三種故障的電商結帳流程"
---

**你會學到：** 六個微服務怎麼協同完成一筆真實電商結帳、當三種故障同時來襲時，限流、singleflight 快取、deadline 傳遞、斷路器、冪等鍵、Transactional Outbox、Saga 補償與 OpenTelemetry（OTel）追蹤如何彼此配合，以及每一道防線怎麼透過自動化驗證把關。

單一分散式模式在白板上看起來都很乾淨，但正式環境棘手的地方在於故障幾乎不會排隊一個一個來。這篇總結實戰會追蹤一筆 `POST /v1/checkout` 請求在限時特賣期間穿越六個微服務，同時承受三種真實壓力事件：10 倍流量尖峰、第三方金流供應商逾時，以及 Order 節點在提交中途當機。

## 六個服務的參考架構

每一筆請求都先經過 [API Gateway](/blog/api-gateway-bff-and-service-mesh)，驗證呼叫端身分、簽發 World Wide Web Consortium（W3C）`traceparent` header，並在每個內部跳點強制套用 [Mutual Transport Layer Security（mTLS）](/blog/east-west-zero-trust-mtls-and-identity)。

![Microservices reference architecture](diagram:microservices-reference-architecture)

| 服務 | 主要儲存／傳輸 | 在 `POST /v1/checkout` 中的角色 |
| --- | --- | --- |
| **API Gateway** | Redis 限流計數器；HTTP／gRPC 邊緣 | 驗證 JWT、執行限流、卸載低優先權流量、設定請求 deadline |
| **Catalog** | PostgreSQL＋Redis 快取 | 以 singleflight 保護提供商品價格與中繼資料 |
| **Order** | PostgreSQL＋Transactional Outbox | 原子性寫入訂單狀態並協調結帳 Saga |
| **Inventory** | PostgreSQL（悲觀／樂觀庫存帳本） | 為訂單預扣庫存，並在補償時釋放 |
| **Payment** | PostgreSQL＋外部金流供應商（PSP）API | 透過冪等鍵、艙壁隔離與斷路器呼叫刷卡授權 |
| **Notification** | Kafka consumer＋郵件／推播服務 | 非同步寄送確認或失敗通知，不阻塞結帳主路徑 |

## 壓力事件一：限時特賣帶來 10 倍流量尖峰

UTC 10:00:00，促銷推播把平常 10 倍的流量灌向單一特賣商品（`SKU-FLASH-1`）。兩場連鎖故障立刻威脅要拖垮系統：

1. **`Catalog` 快取擊穿（cache stampede）：** `SKU-FLASH-1` 的 Redis 快取剛好到期，5,000 個並行請求在同一毫秒快取未命中，同時砸向 `Catalog` 的 PostgreSQL 主庫（見[分散式快取、快取擊穿與熱點鍵](/blog/distributed-caching-stampedes-and-hot-keys)）。
2. **`API Gateway` 佇列飽和：** 一般瀏覽流量（商品推薦、評論牆）跟高價值的結帳請求搶同一個 worker 池。

兩道分層防線把這波尖峰乾淨地吸收掉：
- **邊緣優先權卸載與限流：** `API Gateway` 套用每用戶端權杖桶限流，一旦後端並行度超過 80%，立刻對低優先權讀取端點（`GET /v1/recommendations`）回傳 `503 Service Unavailable` 與 `Retry-After`，把容量留給 `POST /v1/checkout`（見[斷路器、艙壁隔離與負載卸載](/blog/circuit-breakers-bulkheads-and-load-shedding)）。
- **`Catalog` 內的 singleflight 合併：** 同行程內的 singleflight 把針對 `SKU-FLASH-1` 的 5,000 次並行快取未命中合併成單一次資料庫查詢，寫回 Redis 時加上隨機抖動的 Time to Live（TTL），再把共享結果回傳給所有等待者。

```ts
// 錯誤做法：每次快取未命中都各自打資料庫，5,000 次未命中瞬間塞爆連線池
export async function getSku(sku: string): Promise<Sku> {
  const cached = await redis.get(`sku:${sku}`)
  if (cached) return JSON.parse(cached)
  const fresh = await db.query('SELECT * FROM skus WHERE sku = $1', [sku])
  await redis.set(`sku:${sku}`, JSON.stringify(fresh), 'EX', 60)
  return fresh
}

// 正確做法：同鍵進行中請求去重（singleflight）＋抖動 TTL，杜絕驚群效應
const inFlight = new Map<string, Promise<Sku>>()

export async function getSkuSafe(sku: string): Promise<Sku> {
  const cached = await redis.get(`sku:${sku}`)
  if (cached) return JSON.parse(cached)

  let pending = inFlight.get(sku)
  if (!pending) {
    pending = db.query('SELECT * FROM skus WHERE sku = $1', [sku]).then(async (fresh) => {
      const ttl = 60 + Math.floor(Math.random() * 15) // 抖動 TTL 避免同時集體過期
      await redis.set(`sku:${sku}`, JSON.stringify(fresh), 'EX', ttl)
      return fresh
    }).finally(() => inFlight.delete(sku))
    inFlight.set(sku, pending)
  }
  return pending
}
```

## 壓力事件二：金流供應商逾時

UTC 10:00:12，流量仍維持在 10 倍，外部金流供應商（Payment Service Provider，PSP）卻突然降速：回應時間從 120 ms 暴增到 8 秒。如果沒有護欄，`Order` 會把每筆卡住的付款重試三次，把 10 倍負載放大成 40 倍，還可能對那些在 PSP 端其實已扣款成功的客戶重複刷卡。

四個機制聯手把爆炸半徑鎖死：
- **Deadline 傳遞：** `API Gateway` 在請求脈絡上蓋下 2,500 ms 的端對端截止時間。當 `Order` 呼叫 `Payment` 時，`Catalog` 和 `Inventory` 已經花掉 400 ms，因此 `Payment` 只拿到剩下的 `2,100 ms` 預算，絕不會傻傻套用 30 秒預設逾時。
- **冪等鍵（Idempotency key）：** `Order` 把 `Idempotency-Key: chk_<order_id>` 傳給 `Payment` 並轉交 PSP，確保就算網路逾時遮住了成功的扣款，安全重試也會拿回原本的授權結果而不會重複收費（見[Transactional Outbox、CDC 與冪等性](/blog/transactional-outbox-cdc-and-idempotency)）。
- **帶 jitter 的重試預算：** `Payment` 最多只允許一次帶去相關抖動（decorrelated jitter）的重試，且受全服務 **10% 重試預算**限制，避免引發[重試風暴](/blog/timeouts-retries-jitter-and-retry-storms)。
- **艙壁隔離與斷路器：** 對 PSP 的呼叫跑在獨立的並行艙壁裡。只要 20 次滑動視窗內逾時率超過 50%，斷路器立刻跳開並在 2 ms 內快速失敗，讓 `Order` 依然能正常服務其他付款方式，或優雅回應「請稍後再試」。

```ts
// 錯誤做法：固定 30 秒逾時、盲目重試 3 次、沒有冪等鍵（引發風暴又重複扣款）
for (let i = 0; i < 3; i++) {
  const res = await fetch(`${pspUrl}/charge`, { method: 'POST', body: JSON.stringify(payload) })
  if (res.ok) return res.json()
}

// 正確做法：傳遞 deadline、帶冪等鍵，並受斷路器與剩餘時間預算保護的扣款呼叫
export async function authorizeCharge(orderId: string, amountCents: number, deadlineMs: number) {
  const remainingMs = deadlineMs - Date.now()
  if (remainingMs < 300) throw new DeadlineExceededError('insufficient_budget_for_payment')

  return paymentBreaker.execute(async () => {
    const controller = new AbortController()
    const timer = setTimeout(() => controller.abort(), Math.min(remainingMs, 1800))
    try {
      return await fetch(`${pspUrl}/charge`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Idempotency-Key': `chk_${orderId}`,
        },
        body: JSON.stringify({ orderId, amountCents }),
        signal: controller.signal,
      })
    } finally {
      clearTimeout(timer)
    }
  })
}
```

## 壓力事件三：Order 節點在提交中途當機

UTC 10:00:19，一台 `Order` 的 Kubernetes 節點剛好在提交 `order_id=ord_901` 並準備發送 `order.created` 到 Apache Kafka 的瞬間斷電。同一時間，`Inventory` 已經為 `ord_900` 預扣了 2 件庫存，但 `ord_900` 的付款剛因 PSP 斷路器跳開而失敗。

三個機制確保系統在當機後依然維持一致與完整可見度：
1. **Transactional Outbox＋Change Data Capture（CDC）：** `Order` 絕不在 HTTP handler 裡直接呼叫 `kafka.send()`，而是在同一個 PostgreSQL `COMMIT` 內同時寫入 `orders` 資料列與 `outbox` 資料列（連同事件 payload 與 W3C `traceparent` header）。若節點死在 `COMMIT` 之前，等於什麼都沒發生，用戶端可用同一個冪等鍵安全重試；若死在 `COMMIT` 之後，Debezium 會從 PostgreSQL write-ahead log 讀出這筆變更並以至少一次（at-least-once）保證送進 Kafka。
2. **Saga 補償：** 針對 `ord_900`，`Payment` 透過自己的 outbox 發出 `payment.failed`。結帳 [Saga](/blog/saga-pattern-and-compensating-actions) 消費此事件後發布帶唯一 `reservation_id` 的 `inventory.release`。`Inventory` 以冪等方式把 2 件庫存加回可售額度，避免限時特賣庫存外洩；`Notification` 則寄信告知客戶本次未扣款。
3. **端對端 OpenTelemetry 追蹤關聯：** 當 `Payment` 逾時觸發 [SLO 消耗率告警](/blog/distributed-observability-otel-and-tracing)時，值班工程師點一下 Prometheus exemplar，就能打開 `ord_900` 完整不斷鏈的 OTel 瀑布圖：`API Gateway` → `Catalog`（singleflight 命中，4 ms）→ `Order`（資料庫＋outbox 提交，18 ms）→ `Inventory`（預扣，22 ms）→ `Payment`（斷路器開啟，2 ms）→ Kafka → `Inventory`（補償釋放，15 ms）→ `Notification`（寄出，31 ms）。六個 pod 上每一行結構化 JSON 紀錄都帶著完全相同的 `trace_id`。

> [!WARNING] 絕不要在請求 handler 裡對 Postgres 與 Kafka 做雙寫
> 先跑 `await db.commit()` 再跑 `await kafka.send()` 會留下無法復原的空窗：只要行程當機或 broker 抖動發生在兩行之間，就會產生一筆已提交卻永遠不會出貨、也不會觸發補償的幽靈訂單。務必把 outbox 資料列寫進同一個資料庫交易裡。

## 在 CI 中驗證完整結帳韌性

這趟演練裡的每一道防線，在上線前都對應到自動化驗證關卡：

| 壓力情境 | 自動化驗證方式 | 執行位置 |
| --- | --- | --- |
| 10 倍特賣流量尖峰 | 元件測試驗證 100 次並行快取未命中只觸發 1 次資料庫查詢＋優先權負載卸載單元測試 | 個別服務 CI（`Catalog`、`API Gateway`） |
| 金流供應商逾時 | Testcontainers 搭配 Toxiproxy 注入 3 秒 PSP 延遲，驗證 deadline 截斷、斷路器開啟狀態與冪等鍵標頭 | `Order` 與 `Payment` CI（[微服務測試](/blog/testing-microservices-contracts-and-containers)） |
| Order 節點當機與 Saga 回滾 | Testcontainers 在資料庫提交與 Kafka 發布之間中斷中繼器，驗證 outbox 重送、冪等 `inventory.release` 與不斷鏈的 OTel `trace_id` | `Order` 與 `Inventory` CI＋季度 [Game Day](/blog/multi-region-failover-and-chaos-drills) |

> [!PRINCIPLE] 核心原則
> 有韌性的微服務不是靠單一銀彈工具堆出來的，而是當邊緣負載卸載、singleflight 快取、具 deadline 意識的斷路器、冪等鍵、Transactional Outbox、Saga 補償與端對端 OTel 追蹤在多重故障同時發生時彼此支援，系統才真正站得住腳。
