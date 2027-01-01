---
title: "斷路器、艙壁隔離與負載卸載"
---

**你會學到：** 斷路器的 Closed、Open 與 Half-Open 狀態如何實現快速失敗與備援、艙壁隔離如何阻擋吵鬧鄰居拖垮共用資源池、Little's Law 與自適應並行限制如何取代靠猜的靜態上限，以及分級負載卸載與背壓如何在過載時保住核心流量。

在[逾時、重試、Jitter 與重試風暴](/blog/timeouts-retries-jitter-and-retry-storms)裡，逾時與 retry budget 限制了單一呼叫能拖多久。但就算逾時壓到俐落的 300 ms，只要每秒往已經掛掉的相依服務送 2,000 次請求，還是會白白佔掉 600 個並行 worker 槽位，只為了等待註定失敗的結果。更糟的是，單一個變慢的下游端點可能耗盡共用連線池，連帶拖垮同一個行程裡原本完全健康的功能。

為了不讓局部退化演變成整個叢集雪崩，具韌性的服務會同時結合 client 端的故障隔離（斷路器與艙壁隔離）與 server 端的准入控制（自適應並行限制、負載卸載與背壓）。

![Microservices resilience pipeline](diagram:microservices-resilience-flow)

## 斷路器與快速失敗備援

**斷路器（circuit breaker）**會包住對外的相依服務呼叫，並在滑動時間視窗內監控近期的錯誤率或慢速呼叫比例。當下游明顯故障時，斷路器不會讓每筆請求都傻傻等到逾時，而是跳脫並在微秒內直接失敗——同時給吃緊的下游喘息恢復的空間。

| 狀態 | 流量行為 | 狀態轉換條件 |
| --- | --- | --- |
| Closed | 所有請求正常通過，同時持續統計失敗率與慢速呼叫比例。 | 當錯誤率或慢速呼叫比例超過門檻（例如 10 秒內至少 20 次呼叫且錯誤率 ≥50%）時，跳脫至 **Open**。 |
| Open | 請求在本地快速失敗，直接拋出斷路錯誤或回傳備援資料，不再發起網路呼叫。 | 經過冷卻視窗（例如 15–30 秒）後，轉為 **Half-Open**。 |
| Half-Open | 放行少量探測額度（例如 3–5 筆並行請求）測試下游是否已恢復。 | 探測成功則回到 **Closed**；只要探測失敗就立刻切回 **Open**。 |

對比一下盲目持續打向故障推薦引擎的寫法，與快速跳脫並退回備援資料的寫法：

```ts
// 錯誤做法：每次載入商品頁都花 300 ms 等一個已經掛掉的推薦服務。
async function getProductPageBad(productId: string) {
  const [product, recs] = await Promise.all([
    catalogClient.getProduct(productId),
    recsClient.getRecommendations(productId), // 300 ms 後失敗，整頁跟著掛掉
  ])
  return { product, recommendations: recs }
}

// 修正做法：用斷路器包住非必要相依服務，失敗時平順退回備援。
async function getProductPage(productId: string) {
  const product = await catalogClient.getProduct(productId)
  let recommendations: Recommendation[] = []

  if (recsBreaker.allowRequest()) {
    try {
      recommendations = await recsClient.getRecommendations(productId)
      recsBreaker.recordSuccess()
    } catch (err) {
      if (isDependencyFailure(err)) recsBreaker.recordFailure()
      recommendations = await fallbackCache.getPopularItems(product.category)
    }
  } else {
    // Open 狀態：微秒內快速失敗，直接回傳快取的備援清單。
    recommendations = await fallbackCache.getPopularItems(product.category)
  }

  return { product, recommendations }
}
```

> [!WARNING] 絕對不要把 client 4xx 錯誤算進斷路器失敗
> 只有傳輸層失敗、逾時與 `5xx` 伺服器錯誤，才該算作相依服務故障。如果某個呼叫端送出格式錯誤的參數、觸發大量 `400 Bad Request` 或 `404 Not Found`，而你的斷路器把它算成失敗，單一個有 bug 的 client 就能把整個平台的斷路器打成 Open，連累所有正常使用者。

備援方案本身也需要維運紀律。如果備援是讀取共用快取，務必確保快取能抵擋快取雪崩（見[分散式快取、快取雪崩與熱點鍵](/blog/distributed-caching-stampedes-and-hot-keys)）。如果相依服務屬於強制性檢查——例如請款前的防詐欺驗證——直接快速失敗並回傳明確錯誤，遠比捏造一個假成功安全得多。

## 艙壁隔離阻擋吵鬧鄰居

船身會用防水隔板——也就是**艙壁（bulkheads）**——切成多個獨立隔間，這樣其中一艙破洞進水時，整艘船不會跟著沉沒。在微服務裡，艙壁隔離就是切分有限資源——執行緒池、Hypertext Transfer Protocol（HTTP）連線池、資料庫連線或 worker 佇列——讓單一個變慢的相依服務或高負載租戶無法餓死其他功能。

想像一個電商的 Backend for Frontend（BFF）服務，所有對外 HTTP 呼叫共用同一個 100 條連線的池子。結帳 API 平常只需 40 ms，但某個報表匯出端點突然卡到 5 秒。不到半秒鐘，慢速報表呼叫就把 100 條連線全數佔滿。即使結帳服務本身完全健康，結帳請求還是得排在報表後面等到逾時。

依照關鍵程度與相依對象切分資源池，就能鎖住爆炸半徑：

- **依相依服務切分連線池與信號量：** 給 `checkout` 專屬的 60 條連線池，並給 `recommendations` 嚴格限制最多 15 筆並行處理中請求（`maxInFlight = 15`）。當推薦服務卡住時，第 16 筆請求立刻被拒絕，而結帳依然完整保有 60 條可用連線。
- **依租戶或工作類型隔離：** 把互動式使用者流量與背景批次匯入拆到不同的 worker 部署或佇列，避免單一個企業客戶上傳超大型 CSV 檔時拖慢其他所有租戶的延遲。

## 自適應並行限制

靜態的並行上限（`maxConcurrent = 100`）向來很脆弱。設太高，伺服器在拒絕任何請求前就先記憶體交換（swap）或把 Central Processing Unit（CPU）排程塞爆；設太低，機器擴容後反而白白拒絕本來處理得完的健康流量。

**Little's Law** 說明了並行數與延遲之間的必然連動：

$$L = \lambda \times W$$

這裡的 $L$ 是平均處理中的並行請求數，$\lambda$ 是每秒抵達吞吐量，$W$ 是平均回應時間。一旦服務進入飽和，吞吐量 $\lambda$ 停止上升、延遲 $W$ 飆高——如果伺服器不主動設上限，處理中的並行數 $L$ 就會跟著暴漲。

**自適應並行限制（adaptive concurrency limits）**不靠人工寫死的數字，而是透過觀察實際延遲來動態調整並行天花板：

- **Additive Increase Multiplicative Decrease（AIMD）：** 借鏡 Transmission Control Protocol（TCP）壅塞控制，當延遲維持在目標門檻以下且沒有請求被丟棄時，緩慢提高上限（例如每個視窗 `+1`）；一旦延遲超標或出現逾時，立刻大幅砍低上限（例如 `× 0.9` 或 `× 0.8`）。
- **Vegas / Gradient 演算法：** 追蹤無負載基準的 Round-Trip Time（RTT，即 `minRTT`）與當前 RTT 的比值。只要排隊延遲讓當前 RTT 開始偏離 `minRTT`，上限就會在逾時真正爆發前主動收縮。

## 分級負載卸載與背壓

當湧入的需求超過服務的自適應並行上限時，伺服器只有兩種選擇：全部塞進無上限的佇列直到 Out-Of-Memory（OOM）殺掉容器，或是立刻卸載多餘負載。

健康的服務會落實**背壓（backpressure）**，對每一層內部佇列都設下明確上限，並在邊緣直接用 `503 Service Unavailable`（若是單一租戶配額超標則用 `429 Too Many Requests`）加上 `Retry-After` 標頭拒絕超載流量：

```http
HTTP/1.1 503 Service Unavailable
Retry-After: 2
X-Load-Shed-Reason: concurrency-limit-exceeded
Content-Type: application/json

{"error":"service_overloaded","retry_after_seconds":2}
```

事故期間，並不是每一筆請求都同等重要。**分級負載卸載（priority-based load shedding）**會在 API gateway 或服務入口為請求標上優先級（例如結帳與驗證為 `P0`、瀏覽商品為 `P1`、分析與背景同步為 `P2`）。當並行數達到上限的 70% 時先丟棄 `P2`；達到 85% 時再丟棄 `P1`；`P0` 則持續穩定運作，直到逼近真正的硬體極限。

搭配短而有界的 **Last-In, First-Out（LIFO）** 佇列（例如 controlled delay / CoDel），伺服器會優先處理呼叫端還在等的新鮮請求，而不是已經被 client 逾時放棄的舊請求。

## 維運權衡

| 機制 | 核心保護效果 | 主要代價／常見失效模式 |
| --- | --- | --- |
| 斷路器 | 停止持續打向已故障的相依服務 | 門檻設定不當會反覆在 Open/Closed 之間震盪，或因 `4xx` client 錯誤誤觸跳脫。 |
| 艙壁隔離 | 封鎖吵鬧鄰居與慢速下游 | 靜態切分資源池時，若某個池子閒置，會降低整體尖峰利用率。 |
| 自適應並行限制（AIMD / Vegas） | 隨硬體變動自動微調飽和上限 | 容易受突發 garbage collection 停頓或合法重查詢比例變化影響 `minRTT`。 |
| 分級負載卸載 | 在極端尖峰下保住核心營收路徑 | 高度依賴正確的優先級分類；如果每個團隊都把自己標成 `P0`，卸載就會失靈。 |

當服務已經懂得在過載時保護自己，下一個挑戰就是確保流量只被導向健康的實例，並在重啟時平順排空連線，這會在[服務發現、負載平衡與健康探針](/blog/service-discovery-load-balancing-and-probes)中展開。

## 在 CI 中驗證韌性控制

故障隔離的邏輯很容易接錯線，而且在順風順水的整合測試中完全看不出來。建議在 Continuous Integration（CI）裡逐項驗證：

1. **斷路器狀態機測試：** 讓 stub 相依服務連續回傳 20 次 `503`，斷言斷路器從 `Closed → Open`，驗證下一次呼叫不經過網路就直接回傳備援資料；接著快轉假時鐘越過冷卻期，驗證 `Half-Open` 探測成功會關回 `Closed`、失敗則重新跳回 `Open`。同時斷言連續 50 次 `400` 回應不會觸發跳脫。
2. **艙壁隔離測試：** 用會阻塞的 stub 把 `recommendations` 艙壁的所有槽位佔滿，接著並行發送請求到 `checkout`，斷言結帳仍維持原本的延遲 Service Level Objective（SLO）且零拒絕。
3. **負載卸載與優先級測試：** 在整合測試中將並行上限設低（例如 `maxInFlight = 4`），用慢速 `P2` 請求把服務灌滿，斷言 `P2` 收到帶有 `Retry-After` 標頭的 `503`，而 `P0` 請求依然全部成功。

> [!PRINCIPLE] 核心原則
> 想在過載下存活，關鍵在於快速說不。斷路器阻止你繼續呼叫壞掉的相依服務，艙壁隔離避免一條慢路徑耗乾共用資源池，而自適應分級卸載則犧牲低價值工作，換取關鍵流量的穩定與低延遲。
