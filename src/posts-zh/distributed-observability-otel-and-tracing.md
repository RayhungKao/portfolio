---
title: "分散式可觀測性：OpenTelemetry、追蹤與 SLO 告警"
---

**你會學到：** OpenTelemetry（OTel）怎麼在 HTTP、gRPC 和 Kafka 之間傳遞追蹤脈絡、什麼時候該選 head-based 或 tail-based 取樣、怎麼把 `trace_id` 和 `span_id` 寫進結構化紀錄，以及 Rate, Errors, and Duration（RED）、Utilization, Saturation, and Errors（USE）指標加上 Service Level Objective（SLO）消耗率告警怎麼避免告警疲勞。

在單一行程的單體應用裡，一份 stack trace 加上一個 log 檔，通常就能看出結帳為什麼失敗。但在微服務架構下，一次 `POST /orders` 請求會扇出到 API gateway、訂單服務、庫存服務、付款 worker 與訊息代理（message broker）。如果遙測資料彼此沒有關聯，值班工程師就得在二十個 pod 之間用 grep 翻紀錄，靠猜測判斷究竟是哪個下游逾時導致上游回傳 500。

分散式系統的可觀測性建立在三個互相關聯的訊號上：trace、log 與 metric。它們必須透過同一個請求識別碼串在一起，而不是各自孤立在不同的工具裡。

## 分散式追蹤與 W3C traceparent 脈絡傳遞

一個 **trace** 代表一筆邏輯操作跨越多個服務的完整旅程。這趟旅程中的每一個工作單元（一次 HTTP handler、一次資料庫查詢、一次 Kafka 發布）都是一個 **span**，記錄了開始時間、耗時、屬性，以及指向呼叫端的 `parent_span_id`。

OpenTelemetry（OTel）把各服務產生與匯出 span 的方式標準化，讓你不會被單一監控廠商綁死。為了讓 span 在跨網路跳點時不會斷鏈，每個服務都會傳遞 World Wide Web Consortium（W3C）的 Trace Context header：

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                                │                └─ trace-flags（01 = 取樣）
             │  │                                └─ parent-id（16 個十六進位字元 / 64-bit span_id）
             │  └─ trace-id（32 個十六進位字元 / 128-bit trace_id）
             └─ 版本（00）
```

對於透過 HTTP 或 gRPC 進行的同步呼叫（見[同步 RPC：REST、gRPC 與 Schema 演進](/blog/sync-rpc-rest-grpc-and-schema-evolution)），OTel 的自動攔截器會自動透過 HTTP header 或 gRPC metadata 注入與擷取 `traceparent`。最常出現斷點的地方是非同步邊界，例如 Apache Kafka（見[非同步訊息：佇列、串流與 DLQ](/blog/async-messaging-queues-streams-and-dlq)）：如果 producer 沒有把當前的 span 脈絡寫進 Kafka 訊息 header，consumer 就會起一條孤立的新 trace，因果鏈從中間直接斷開。

```ts
// 錯誤做法：發布 Kafka 事件時沒有帶入追蹤脈絡，consumer 的 span 會變成斷裂的獨立 trace
await producer.send({
  topic: 'orders.created',
  messages: [{ key: order.id, value: JSON.stringify(order) }],
})

// 正確做法：在 producer 把當前的 W3C traceparent 注入 Kafka header，consumer 再擷取還原
import { context, propagation, trace, SpanKind } from '@opentelemetry/api'

const headers: Record<string, string> = {}
propagation.inject(context.active(), headers)

await producer.send({
  topic: 'orders.created',
  messages: [{ key: order.id, value: JSON.stringify(order), headers }],
})

// 在 Kafka consumer 端：擷取父脈絡並建立 CONSUMER span
const parentCtx = propagation.extract(context.active(), messageHeaders)
const tracer = trace.getTracer('inventory-service')
await tracer.startActiveSpan('orders.created process', { kind: SpanKind.CONSUMER }, parentCtx, async (span) => {
  try {
    await reserveInventory(event)
  } finally {
    span.end()
  }
})
```

如果 consumer 是批次一次處理五十筆訊息，就應該把每筆訊息擷取出的脈絡存成 OTel 的 **span link**，而不是強行塞進單一父節點，這樣單一個批次 span 就能連回全部五十筆 producer trace，同時不破壞父子樹結構。

## Head-based 與 Tail-based 取樣

當系統在十個服務間每秒處理 5,000 次請求時，把 100% 的 trace 全部存下來，費用往往比應用程式本身的運算成本還高。取樣（sampling）能壓低資料量，而最關鍵的架構決定在於**什麼時候**決定保留或丟棄這條 trace。

| 比較面向 | Head-based 取樣 | Tail-based 取樣 |
| --- | --- | --- |
| 決定時機 | 在入口處（API gateway）請求開始執行前決定 | 在整條 trace 結束後，由 OTel Collector 決定 |
| 錯誤與 P99 捕捉能力 | 若取樣率為 1%，會丟掉 99% 的罕見錯誤 | 保留 100% 錯誤與慢請求 trace，只丟棄健康且快速的流量 |
| 基礎設施負擔 | 極低；不需要暫存或維持狀態 | 需要依 `trace_id` 路由的負載平衡，以及足夠的 Collector 記憶體暫存 span |
| 最適合情境 | 預算緊縮、只需觀察高流量基線延遲趨勢 | 正式環境除錯，不能漏掉 0.1% 結帳失敗的情境 |

如果只靠 head-based 取樣，一個只影響 0.2% 結帳請求的 bug，在 1% 取樣率下幾乎看不到。Tail-based 取樣則是在 OTel Collector 的管線裡等完整 trace 收齊後再判斷：只要回傳錯誤或延遲超標就全部保留，其餘健康請求只隨機留一小部分作為基線。

```yaml
# 錯誤做法：只在 SDK 設 1% head-based 取樣，會丟掉正式環境 99% 的失敗 trace
# OTEL_TRACES_SAMPLER=parentbased_traceidratio
# OTEL_TRACES_SAMPLER_ARG=0.01

# 正確做法：在 OTel Collector 用 tail_sampling 保留全部錯誤、慢請求（>500ms）與 5% 健康流量
processors:
  tail_sampling:
    decision_wait: 10s
    num_traces: 100000
    policies:
      - name: keep-errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: keep-slow-traces
        type: latency
        latency: { threshold_ms: 500 }
      - name: sample-healthy-baseline
        type: probabilistic
        probabilistic: { sampling_percentage: 5 }
```

> [!WARNING] Tail-based 取樣必須搭配依 Trace ID 路由
> 如果你把多台 OTel Collector 放在普通的輪詢（round-robin）負載平衡後面，同一條 trace 的不同 span 會落到不同的 Collector 上，導致每條規則看到的都是殘缺的 trace。請採用兩層 Collector 架構：前層是無狀態閘道，用 `loadbalancing` exporter 依 `traceID` 雜湊分流；後層才是有狀態的 tail-sampling 叢集，並依尖峰流量估算 `decision_wait` 期間所需的記憶體。

## 用 trace_id 與 span_id 關聯結構化紀錄

Trace 告訴你時間花在**哪裡**、是**哪個跳點**失敗；結構化紀錄則解釋**為什麼**（驗證錯誤細節、第幾次重試、鎖競爭狀況）。如果 log 只是沒有追蹤編號的純文字，工程師還是得跨服務人工對齊時間戳，而不同機器的時鐘還可能飄移（見[分散式鎖、Fencing Token 與時鐘](/blog/distributed-locks-fencing-and-clocks)）。

請輸出機器可解析的 JSON 格式紀錄，並在共用的 logger 包裝層自動注入當前的 `trace_id` 與 `span_id`，讓業務 handler 不必自己到處傳遞 ID：

```ts
// 錯誤做法：無結構字串紀錄，缺乏追蹤關聯且把高基數欄位直接拼進訊息裡
console.log(`Payment failed for order ${orderId} at ${Date.now()}: timeout`)

// 正確做法：結構化 JSON logger 自動注入當前的 OTel 追蹤脈絡
import { trace } from '@opentelemetry/api'
import pino from 'pino'

export const logger = pino({
  mixin() {
    const span = trace.getActiveSpan()
    if (!span) return {}
    const { traceId, spanId } = span.spanContext()
    return { trace_id: traceId, span_id: spanId }
  },
})

// Handler 程式碼維持乾淨，每一行紀錄都能直接連回 trace 瀑布圖
logger.error({ order_id: orderId, provider: 'stripe', err_code: 'UPSTREAM_TIMEOUT' }, 'payment authorization failed')
```

請在 logger 與 Collector 層套用遮罩白名單（redaction allowlist），避免卡號、授權 token 或個人電子郵件等敏感欄位外洩到 span 屬性或 log payload 裡。

## RED 與 USE 指標搭配 SLO 消耗率告警

Trace 和 log 用於事後診斷；**指標（metrics）**則是在使用者報修前就先通知你出事了。兩套互補的指標框架正好覆蓋整個技術棧：

| 框架 | 適用範圍 | 追蹤指標 | 回答的核心問題 |
| --- | --- | --- | --- |
| **RED** | 請求驅動型服務（API gateway、Order、Payment） | **R**ate（每秒請求數）、**E**rrors（每秒失敗數）、**D**uration（P50/P95/P99 延遲） | 使用者現在是否正在遇到失敗或變慢？ |
| **USE** | 基礎設施資源（CPU、記憶體、資料庫連線池、Kafka 分區） | **U**tilization（使用率 %）、**S**aturation（排隊深度／等待時間）、**E**rrors（硬體／IO 錯誤） | 哪一項底層資源快要用盡餘裕？ |

維運上很常見的錯誤，是直接拿底層 USE 門檻叫醒值班人員——例如「CPU 超過 80% 持續 5 分鐘」——但此時使用者端的延遲與錯誤率其實完全正常。應該改以使用者體感症狀觸發告警，也就是透過 **Service Level Indicator（SLI）**（實測的良率比例，例如 400 ms 內非 5xx 回應的比例）與 **Service Level Objective（SLO）**（目標值，例如 30 天內達 99.9%）。

一個月 99.9% 的 SLO 代表你擁有 0.1% 的 **error budget（錯誤預算）**（30 天內約 43.2 分鐘的完全中斷時間）。與其每次短暫錯誤抖動就發告警，**多視窗 SLO 消耗率（burn-rate）告警**只會在目前錯誤率快把整月預算燒光、且長短兩個時間視窗都確認問題仍在持續時才觸發：

```yaml
# 錯誤做法：吵雜的原因型告警，半夜跑無害批次作業時把人叫醒
- alert: HighOrderServiceCPU
  expr: avg(rate(container_cpu_usage_seconds_total{service="order"}[5m])) > 0.80
  for: 5m
  labels: { severity: page }

# 正確做法：多視窗 SLO 消耗率告警（1 小時內燒掉 30 天預算的 2% 才立即呼叫值班）
- alert: OrderCheckoutErrorBudgetFastBurn
  expr: |
    (
      job:http_requests:error_ratio_1h{service="order"} > (14.4 * 0.001)
      and
      job:http_requests:error_ratio_5m{service="order"} > (14.4 * 0.001)
    )
  labels:
    severity: page
  annotations:
    summary: "Order service is burning 30-day error budget at 14.4x normal rate"
```

快速消耗規則（1 小時與 5 分鐘視窗達 14.4 倍消耗率）用來立即 page 值班人員；慢速消耗規則（6 小時與 30 分鐘視窗達 3 倍消耗率）則開白天處理的工單。把 Prometheus metric 的 exemplar 綁上 `trace_id`，在儀表板點一下延遲尖峰就能直接打開一條代表性的慢請求 trace。

## 在 CI 中驗證可觀測性

追蹤脈絡斷裂或告警語法錯誤，往往要等到真正發生故障才被發現。在合併進主線前先在 CI 攔下來：

- **脈絡傳遞測試：** 在封閉式整合測試（見[微服務測試：契約測試與容器化環境](/blog/testing-microservices-contracts-and-containers)）裡掛載 `InMemorySpanExporter`（或暫時啟動的 OTel Collector 容器）。送出帶有已知 `traceparent` 的請求、觸發 Kafka 發布與消費，驗證 HTTP span 與 consumer span 擁有完全相同的 `traceId` 與正確的父子關聯。
- **紀錄結構檢查：** 在測試執行期間擷取結構化紀錄輸出，驗證每筆請求範圍內的紀錄都是合法 JSON、包含非空的 `trace_id` 與 `span_id`，且沒有任何敏感資訊外洩。
- **告警規則驗證：** 在 CI 中執行 `promtool check rules alerts/*.yml` 與 `promtool test rules alerts/tests.yml`，驗證語法正確並模擬 2% 錯誤尖峰，確認消耗率規則會按預期觸發。

> [!PRINCIPLE] 核心原則
> 只有在指標、追蹤與紀錄共用同一個識別碼時，遙測資料才能真正縮短故障時間。在每個同步與非同步跳點傳遞 W3C `traceparent`，在尾端取樣以保留罕見錯誤，把 `trace_id` 自動寫進每一行結構化紀錄，並依據 SLO 消耗率而非吵雜的資源門檻發出告警。
