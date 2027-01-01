---
title: "逾時、重試、Jitter 與重試風暴"
---

**你會學到：** connect、read 與 total timeout 的差異、為什麼端到端 deadline 傳遞能避免白費工、指數退避加上 full jitter 如何打散同步重試波、為什麼跨層重試會呈指數倍增，以及 retry budget 與 idempotency 規則如何防止重試風暴。

變慢的相依服務，往往比直接掛掉更危險。下游在 2 ms 內回傳 `503 Service Unavailable`，呼叫端立刻釋放 socket 就能繼續處理；但如果它因 garbage collection 壓力或資料表被鎖住而卡住 45 秒，每個呼叫端都會佔住 socket、記憶體 buffer 與 worker 執行緒乾等。再加上天真的自動重試，短短 10 秒的抖動就會變成自己對自己發動的阻斷服務攻擊。

系統韌性（resilience）從每一次網路呼叫的 client 端開始，由兩道機制決定：呼叫端願意等多久，以及失敗後多積極重試。

![Microservices resilience pipeline](diagram:microservices-resilience-flow)

## 三種逾時，不是一種

許多 Hypertext Transfer Protocol（HTTP）與 Remote Procedure Call（RPC）client 預設沒有逾時，或只提供單一個含糊的 `timeout` 參數涵蓋某個階段。正式環境的 client 必須分開管理三種預算：

| 逾時類型 | 限制的範圍 | 少了它會發生什麼事 |
| --- | --- | --- |
| Connect timeout | Transmission Control Protocol（TCP）三向交握與 Transport Layer Security（TLS）協商 | 連到黑洞 IP 時會卡住直到作業系統 SYN 重送視窗結束（常見 60–127 秒）。 |
| Read（idle）timeout | 對方連續傳回位元組或標頭之間的最大間隔 | 伺服器在傳回應內容到一半時停住，會把 worker 無限期釘死。 |
| Total（attempt）timeout | 單次嘗試的總牆鐘預算，包含 redirect 與串流 | 對方每秒只滴出 1 位元組就能繞過 read timeout，永遠佔住槽位。 |

對比一下脆弱的寫法，與限制單次嘗試並尊重上層取消訊號的寫法：

```ts
// 錯誤做法：沒有逾時、沒有取消訊號，還用盲目迴圈立刻重試。
async function fetchInventoryBad(sku: string): Promise<Response> {
  for (let attempt = 0; attempt < 3; attempt++) {
    try {
      const res = await fetch(`https://inventory.internal/v1/items/${sku}`)
      if (res.ok) return res
    } catch {
      // 立刻重試會直接把已經吃緊的服務打趴。
    }
  }
  throw new Error('inventory lookup failed')
}

// 修正做法：單次嘗試總逾時與上層傳入的 deadline 合併。
async function fetchInventory(sku: string, requestSignal: AbortSignal): Promise<Response> {
  const signal = AbortSignal.any([requestSignal, AbortSignal.timeout(400)])
  const res = await fetch(`https://inventory.internal/v1/items/${sku}`, {
    method: 'GET',
    signal,
  })
  if (!res.ok) throw new Error(`inventory returned HTTP ${res.status}`)
  return res
}
```

在 Node.js 的 `fetch`（Undici）中，應於共用 `Agent` dispatcher 設定 `connectTimeout`、`headersTimeout` 與 `bodyTimeout`，再把 `AbortSignal.timeout` 與進來請求的 `AbortSignal` 合併，確保單次嘗試不會活得比父請求還久。

## 端到端 Deadline 傳遞

單跳逾時只能保護個別連線，擋不住整條呼叫鏈做白工。假設 API gateway 的 Service Level Objective（SLO）是 1,000 ms，Service A 呼叫 Service B 花了 600 ms，Service B 又用寫死的 800 ms 逾時呼叫 Service C。就算 Service C 在 500 ms 內跑完，gateway 早已逾時回報錯誤給使用者——Service C 白白浪費了 Central Processing Unit（CPU）與資料庫鎖。

**Deadline 傳遞（deadline propagation）**把剩餘預算一路往下帶：

- **gRPC** 透過 `grpc-timeout` 標頭（例如 `400m`）內建支援。每一站把剩餘時間解析進 context，往下游呼叫時傳遞扣除後的期限。
- **HTTP** 服務可傳遞剩餘預算標頭或 `X-Request-Deadline`，呼叫下游前計算 `remainingMs = Math.min(localCapMs, deadlineEpochMs - Date.now())`。

當 `remainingMs` 低於可行底線（例如 20 ms），應立刻回傳 `504 Gateway Timeout` 或 gRPC `DEADLINE_EXCEEDED`。

> [!WARNING] 避開 HTTP deadline 的時鐘偏移陷阱
> 絕對時間戳記假設各主機時鐘同步：只要偏差 200 ms，300 ms 的 deadline 一送達就可能看似過期。建議優先傳遞**剩餘時間長度**（如 `grpc-timeout`）並由各站扣除處理時間，或嚴格控制 Network Time Protocol（NTP）偏移。為何不能信任跨節點牆鐘時間，請見[分散式鎖、Fencing Token 與時鐘](/blog/distributed-locks-fencing-and-clocks)。

## 指數退避與 Full Jitter

當下游重啟或掉包時，數百個 client 會在同一個 100 ms 視窗內同時失敗。固定延遲或確定性指數退避（`100 ms`、`200 ms`、`400 ms`）會讓大家同時醒來，形成同步的**驚群效應（thundering herd）**，把剛恢復的服務再次打掛。

加入隨機延遲（**jitter**）能平順打散重試。最穩妥的預設是 **full jitter**：在 `0` 到加上上限的指數退避值之間取均勻隨機值。

```ts
// 帶 full jitter 的指數退避：延遲落在 [0, min(capMs, baseMs * 2^attempt)]
function fullJitterDelayMs(attempt: number, baseMs = 50, capMs = 2_000): number {
  const ceiling = Math.min(capMs, baseMs * 2 ** attempt)
  return Math.floor(Math.random() * ceiling)
}
```

等待前務必先檢查剩餘 deadline；只剩 250 ms 時絕不要睡上 800 ms。

## 重試放大與 3^N 風暴

在呼叫鏈每一層都重試，會讓負載呈指數暴增。若每個服務都執行 1 次初次呼叫加 2 次重試（共 3 次），葉節點退化回傳 `503` 時就會引爆倍數放大：

| 呼叫深度 | 服務呼叫鏈 | 單一使用者請求最多打到葉節點的次數 |
| --- | --- | --- |
| 深度 1 | Edge → Checkout | 3 |
| 深度 2 | Edge → Checkout → Pricing | 9 |
| 深度 3 | Edge → Checkout → Pricing → Inventory | 27 |
| 深度 4 | Edge → Checkout → Pricing → Inventory → Database proxy | 81 |

到深度 4，每秒 500 筆結帳會對過載葉節點打去 **40,500 次請求／秒**——81 倍的**重試風暴（retry storm）**。即使根因已排除，積壓的重試潮仍可能讓系統卡在**亞穩態失效（metastable failure）**，直到人工卸載流量。

兩條規則能終止重試放大：

1. **只在單一層重試。** 只在葉節點的直接呼叫端或最頂層 client 重試，絕不在每個中繼層疊加。本地重試耗盡後加上過載標記（例如 Envoy 的 `x-envoy-overloaded`），讓上游別再放大。
2. **強制實施 retry budget（重試預算）。** 把重試限制在對外總流量的一定比例內（通常為 10 秒滑動視窗的 **10%–20%**，並為低流量服務保留如每秒 10 次的最低保底）。偶發抖動可救回；真正故障時預算見底，放大隨即停止。

## 只重試具備 Idempotency 的操作

盲目重試還會弄壞資料。若 `POST /v1/payments/charge` 逾時，呼叫端無法得知請求是在抵達前掉了，還是已經扣款成功只是回應遺失。

- **預設安全：** `GET`、`HEAD`、`OPTIONS`，以及嚴格具備 idempotency 的 `PUT`／`DELETE`。
- **需搭配 idempotency key：** 會建立狀態的 `POST`（扣款、建單），由伺服器記錄 `Idempotency-Key` 並在重送時回傳原結果。詳見[Transactional Outbox、CDC 與冪等性](/blog/transactional-outbox-cdc-and-idempotency)。
- **絕不重試：** `400`、`401`、`403`、`404` 或 `422`。只重試傳輸錯誤、逾時、`429 Too Many Requests`（遵守 `Retry-After`）與 `502`／`503`／`504`。

## 維運權衡

| 選擇 | 換得的好處 | 付出的代價 |
| --- | --- | --- |
| 緊縮的單次嘗試逾時（200–500 ms） | 快速偵測失敗並限制 worker 飽和度 | 遇到合法的 P99 尖峰時誤判逾時比率較高 |
| Full jitter 取代確定性退避 | 恢復期間的尖峰競爭最低 | 個別請求的延遲變異稍微放大 |
| Retry budget（10–20% 上限） | 故障期間對重試放大設下硬上限 | 對方部分退化時，少數暫時性失敗不會重試 |
| 單層重試 | 徹底消除 `3^N` 倍數風暴 | 團隊必須明確界定由哪一層負責重試 |

當逾時與 retry budget 仍不足以保護過載的相依服務時，下一步是在本地快速失敗，透過斷路器、艙壁隔離與負載卸載自保，詳見[斷路器、艙壁隔離與負載卸載](/blog/circuit-breakers-bulkheads-and-load-shedding)。

## 在 CI 中驗證逾時與重試

在正式環境掉包暴露問題之前，先在 Continuous Integration（CI）攔截逾時與重試退化：

1. **靜態檢查無上限 client：** 禁止使用未設定 connect、read 與 total timeout 的裸 `fetch`、`axios` 或 `http.Client{}`。
2. **測試 deadline 耗盡：** 啟動刻意延遲超過逾時的本地 stub 伺服器，斷言 client 在預算內中止且零殘留 socket。
3. **驗證重試分類與預算：** 確認 `400` 絕不重試、`503` 在剩餘 deadline 內帶 jitter 退避，且連續 100 次 `503` 會在 10–20% 預算耗盡後停止重試。
4. **確認 idempotency key 重用：** 斷言每次重試具副作用的 `POST` 都沿用同一個 `Idempotency-Key`，而非重新產生新的 Universally Unique Identifier（UUID）。

> [!PRINCIPLE] 核心原則
> 每一次網路呼叫都需要明確的時間預算，而每一次重試都需要隨機延遲、嚴格上限與 idempotency。少了 deadline 傳遞與 retry budget，自動重試只會把短暫的變慢變成系統自己引發的中斷。
