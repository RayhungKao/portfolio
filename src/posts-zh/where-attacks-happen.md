---
title: "攻擊發生在哪裡：從系統架構畫出信任邊界與威脅地圖"
---

**你會學到：** 怎麼把任何現代 SaaS 應用抽象成核心服務與五條 trust boundary（信任邊界）、八大主流攻擊（XSS、CSRF、Origin Bypass、IDOR、SQL 注入、惡意上傳、SSRF／偽造 webhook、供應鏈與密鑰外洩）**究竟出現在架構圖的哪個位置**、高流量衝擊與網路分區如何迫使系統在 **CAP（Fail-Open vs Fail-Closed）** 之間做取捨，以及發 PR 前兩分鐘就能抓出邊界漏洞的檢查習慣。

資安漏洞很少從「密碼學被破解」開始。沒有人會去暴力破解 AES-256 或 SHA-256 來打一個普通的網站。絕大多數的入侵，是因為某一個元件**信任了從「較不可信」元件跨過來的資料**，卻沒有先驗證它的來源、格式或權限。

這條線，就是 **trust boundary**。在談任何防禦工具或 HTTP header 之前，最好的起點是先回到 system design，把整座系統的服務與資料流畫出來。

## 從系統設計抽象化：五站，五條邊界

把框架名稱拿掉，幾乎所有線上 SaaS 應用都能抽象成同一套多層資料流：**Browser 或 Mobile App** 透過 **Edge / CDN / Ingress** 連到 **Web Frontend（BFF）**，再呼叫後面的 **Core API / Services**；API 背後接的是 **Primary DB、Cache、Object Storage、Message Queue 與 Secrets/KMS**、負責重工作的 **Async Worker（非同步背景程式）**，以及雙向往來的 **External services & IdP（外部服務：對外抓網址、SSO/OIDC、寄信、金流與 webhook）**：

![Five trust boundaries in a modern web stack](diagram:security-trust-boundaries)

每一條虛線都代表兩側元件不共享相同的身分、權限，也沒有辦法直接檢查對方：

| 邊界 | 跨過去的東西 | 常見的錯誤假設 | 邊界上必須做的驗證 |
| --- | --- | --- | --- |
| 1. Browser → Edge | HTTP request、cookie、header、JSON body、上傳檔案 | 「這個請求來自我的前端表單，前端已經驗證過了。」 | Edge WAF／rate limit、TLS、嚴格解析、magic bytes 檢查 |
| 2. Edge → Origin | 轉送的請求、`CF-Connecting-IP`／`X-Forwarded-For`、TLS 終止後的流量 | 「打到我伺服器的封包一定都經過 CDN 或負載平衡器。」 | VPC 隔離、outbound-only tunnel 或防火牆 IP 白名單，外加 edge 注入的 origin secret 驗證 |
| 3. Web app (BFF) → API | 內部 HTTP／RPC 呼叫、bearer token、解析過的參數 | 「前端 middleware 或 UI 已經把沒權限的按鈕藏起來了。」 | Token 驗證、schema 驗證、查詢時強制帶入 `tenant_id` 檢查所有權 |
| 4. API → Storage | SQL query、object key、檔案 bytes | 「不可變的資料列或存進去的檔案寫完就不會變了。」 | 參數化查詢、最小權限 DB role、trigger 與讀取時 SHA-256 驗證 |
| 5. API → External services | 對外抓網址、寄信、webhook、金流呼叫 | 「使用者貼的網址一定在公網上，而且回應很快。」 | 連線當下驗證解析後的 IP、手動追轉址並重驗、設 timeout 與大小上限 |

## 威脅地圖：八大主流攻擊分別打在哪個服務與資料流

把所有常見的 web 資安威脅——連同分散式高流量與網路分區邊界——直接釘在同一張 SaaS 系統設計圖上，資安就不再是一堆零散難背的英文縮寫，每一種攻擊都對應到**特定的服務或資料流箭頭**：

![Universal SaaS architecture map: security threats and traffic / outage / CAP boundaries](diagram:security-threat-map)

在後續章節深入各層防禦之前，先用白話講清楚地圖上這八種威脅**到底怎麼發生、會破壞什麼、又出現在哪一條資料流**。

### 1. XSS（Cross-Site Scripting，跨站腳本攻擊）——*瀏覽器渲染流程*
攻擊者把惡意 JavaScript 偷渡進應用程式會顯示的字串裡（例如帳號名稱、留言或網址參數）。當其他使用者打開頁面時，瀏覽器分不清哪段是你的程式、哪段是攻擊者的字串，於是直接用你的網域權限執行它。腳本一旦跑起來，就能讀走畫面上的私密資料、偷走存在 `localStorage` 的登入 token，或冒充受害者呼叫你的 API。*（深入閱讀：[XSS from first principles](/blog/xss-from-first-principles) 與 [Strict CSP](/blog/strict-csp-vs-allowlists)。）*

### 2. CSRF（Cross-Site Request Forgery，跨站請求偽造）——*瀏覽器 → Edge / BFF 的 cookie 資料流*
只要網站用 session cookie 維持登入，瀏覽器在發請求給你的網域時會自動把 cookie 帶上去。攻擊者的惡意網頁（`evil.example`）可以藏一個自動送出的 `<form method="POST">`，趁受害者還登入著，偷偷從受害者的瀏覽器發請求到 `app.example.com/api/items/123` 刪資料。如果 cookie 與伺服器沒檢查請求來源，伺服器就會乖乖幫受害者執行。*（深入閱讀：[CSRF, CORS and SameSite](/blog/csrf-cors-and-samesite)。）*

### 3. DDoS、暴力破解與 Origin Bypass（繞過邊緣層）——*網際網路 → Edge → Origin 資料流*
攻擊者一是狂打昂貴的 endpoint（寄登入驗證信、搜尋、上傳）耗光 CPU 與寄信額度；二是找出源站伺服器的真實 IP 直接連線，整層繞過 CDN 的防火牆與限流，還能隨意偽造 `CF-Connecting-IP` 這類 header。*（深入閱讀：[Rate limiting](/blog/rate-limiting-and-abuse-control) 與 [The edge security layer](/blog/edge-security-layer)。）*

### 4. IDOR 與 Broken Authorization（授權失效）——*Web (BFF) / API Client → Core API 資料流*
**IDOR（Insecure Direct Object Reference，不安全物件直接參考）** 是 OWASP API 安全榜首。已登入的攻擊者（租戶 B）拿著自己完全合法的 token，把網址裡的資源 ID 換成租戶 A 的（例如 `GET /v1/projects/proj_from_A`）。如果 API 只驗了*你是誰*（authentication，驗證），卻忘了驗*這筆資料是不是你的*（authorization，授權），就會直接把租戶 A 的私密資料吐出來。*（深入閱讀：[Authentication vs authorization](/blog/authn-authz-and-idor)。）*

### 5. SQL Injection（SQL 注入）與資料竄改——*API → DB & Object Storage 資料流*
**SQL injection** 是把未經處理的使用者輸入直接字串拼接進 SQL 指令，而不是用參數化查詢，讓攻擊者改寫查詢語意、整張表倒出來或刪光。**資料竄改（Data tampering）** 範圍更廣：包含寫壞的程式或權限過大的資料庫帳號覆寫掉「不該被修改的歷史紀錄」，或是物件儲存裡的檔案被靜悄悄掉包。*（深入閱讀：[Database-level integrity](/blog/database-level-integrity)。）*

### 6. 惡意檔案上傳與解壓縮炸彈——*API → Async Worker → Storage 資料流*
開放使用者上傳檔案等於直接把未知二進位資料交給解析器。攻擊者可以把 HTML／JavaScript 改副檔名成 `logo.png`（MIME 偽造）、在 SVG 向量圖裡偷塞 `<script>` 觸發 Stored XSS，或是上傳一張壓縮後只有 50 KB、解開卻是 50,000 × 50,000 像素的 PNG「解壓縮炸彈」，瞬間把檔案處理 worker 吃到 OOM（記憶體耗盡）當機。*（深入閱讀：[Handling untrusted uploads](/blog/handling-untrusted-uploads)。）*

### 7. SSRF 與偽造 Webhook——*API ↔ External Services 雙向資料流*
- **SSRF（Server-Side Request Forgery，伺服器端請求偽造）** 打的是**對外**資料流：當後端幫使用者抓網址（做連結預覽或網站檢查）時，攻擊者故意填進內網位址，例如 `http://169.254.169.254/latest/meta-data/`（雲端主機的臨時 IAM 憑證介面）或 `http://127.0.0.1:6379`（內網快取），讓你的伺服器變成打進自家內網的跳板。*（深入閱讀：[Preventing SSRF](/blog/preventing-ssrf)。）*
- **偽造 Webhook** 打的是**由外部打進來**的回呼：金流或寄信服務通知你時不會帶瀏覽器 session cookie，所以網路上任何猜到 `/webhooks/*` 網址的人都能直接 POST 假的「付款成功」或「信件退信」事件——除非你對原始 bytes 驗證密碼學簽章。*（深入閱讀：[Webhook security](/blog/webhook-security)。）*

### 8. 供應鏈攻擊與密鑰外洩——*建置與部署管線（CI/CD）*
攻擊不見得是從正式環境的 HTTP 打進來的。只要有一份 `.env` 或 API key 被不小心 commit 進 git、某個第三方 npm／PyPI 套件遭劫持，或是 CI workflow 用了未鎖定 commit SHA 的外部 Action，攻擊者就能在第一個使用者請求進來之前直接拿下整套系統。*（深入閱讀：[Secrets management](/blog/secrets-management) 與 [Supply chain security](/blog/supply-chain-security)。）*

## 高流量衝擊、網路分區與 CAP：可用性本身就是資安

在 microservice 或分散式 SaaS 架構裡，資安（CIA 三要素：機密性、完整性、**可用性**）與系統可靠度本來就無法切割。架構圖上的每一條箭頭都是不可靠的網路連線，每一個 service 都必須假設自己隨時會遇到**短時間極高流量、封包遺失、網路分區與機器突然中斷**——不管背後是惡意 DDoS 還是部分故障引發的重試風暴（retry storm）。

當網路分區（**CAP 定理**裡的 **P**）發生時，每一道資安防線都必須明確在**一致性（C：Fail-Closed，寧可拒絕）**與**可用性（A：Fail-Open，優先服務）**之間選邊站：

| 邊界／故障情境 | 處理錯誤的後果 | 建議的 CAP 選擇與防護設計 |
| --- | --- | --- |
| **A. 短時間極高流量與重試風暴**（DDoS、爆量流量、連鎖重試） | 單一慢服務把執行緒／資料庫連線池吃乾，拖垮整座 SaaS | 在 Edge／Ingress 吸收洪峰、回 `429`/`503` 搭配 `Retry-After` 實施 backpressure、用有上限的 **Message Queue** 緩衝重工作，並在內部呼叫加上 timeout 與 **Circuit Breaker** |
| **B. AuthN / AuthZ / KMS / 主資料庫發生網路分區** | 無法驗證權限卻放行請求，直接造成跨租戶外洩 | **CP（Fail-Closed）：** 直接回 `503 Service Unavailable`。故障期間絕不跳過 token 驗簽、租戶權限檢查或 webhook 簽章驗證 |
| **B. Rate-Limit 快取（Redis）發生網路分區** | Redis 短暫重啟就讓所有正常付費客戶進不去網站 | **AP（Fail-Open ＋ Edge 兜底）：** 應用層先放行並立刻觸發高優先告警，靠最前面的 Edge 限流頂住明顯洪峰 |
| **C. 封包遺失、機器中斷與重複送達** | Client、Queue 或 Webhook 重試導致重複扣款或資料狀態錯亂 | 所有寫入與背景消費者都做成**冪等（Idempotent）**：寫入帶 `Idempotency-Key`，Webhook 與 job 在同一個 DB transaction 內做 `UNIQUE` 去重 |

## 最容易爆開的三條邊界

看懂地圖是第一步，真正難的是在程式碼裡抓出那個錯誤假設。

### 邊界 1：前端驗證是 UX，不是資安

前端表單可能會限制 `maxLength={100}`、在 `<input accept="image/png">` 只讓選 PNG，或是把非擁有者的「刪除」按鈕停用。這些限制連一個最簡單的 `curl` 都擋不住：

```bash
# 直接繞過前端驗證、停用的按鈕與選檔器副檔名限制
curl -X POST https://api.example.com/v1/assets \
  -H "Authorization: Bearer <token>" \
  -F "file=@payload.html;type=image/png"
```

保留前端驗證，是因為它能讓正常使用者立刻得到清楚的提示；但永遠不要拿它當成伺服器的防線。大小上限、MIME magic bytes、字串長度、合法 enum 值與資源所有權，全部都必須在伺服器端重新檢查。

### 邊界 2：無條件相信轉送過來的 header

當伺服器放在 CDN 或負載平衡器後面時，它會讀 `CF-Connecting-IP` 或 `X-Forwarded-For` 來做 rate limit 與紀錄 audit log。如果你伺服器的公網 IP 與 port 443 直接暴露在外，攻擊者可以繞過 CDN 直打進來：

```http
GET /v1/auth/email HTTP/1.1
Host: api.example.com
CF-Connecting-IP: 198.51.100.42
```

每次換一個偽造的 IP header，看起來就像全新的訪客，輕鬆繞過 IP rate limit。正確解法是從架構層把邊界 2 鎖死：把源站關進私有 VPC 或 outbound-only tunnel（或防火牆只放行 CDN 公布的 IP 範圍），並驗證由 edge 注入的 origin secret。

### 邊界 3：只把授權檢查放在前端層

在 Web/BFF 搭配獨立 API 的架構裡，很容易想把 session 檢查與導轉都寫在前端 middleware，就以為後面的 `/v1/*` 很安全。這個假設會在兩個地方破功：

1. **直接打 API 的呼叫端**（CLI、webhook、手機 App、AI agent）完全不會經過前端層。
2. **就算走 BFF**，某個 route handler 在轉發動態 ID（例如 `/api/projects/[id]` → `/v1/projects/[id]`）時，也可能漏掉所有權檢查。

把 API 當成驗證、授權與 rate limit 的最終權威。BFF 專心做瀏覽器專屬的防禦：把 token 鎖進 `HttpOnly` cookie、檢查 CSRF header，以及用嚴格的 CSP 輸出 HTML。

## 發 PR 前的兩分鐘習慣：先沿著邊界畫一遍

每次新增路由、外部串接或儲存路徑時，花兩分鐘問這四個問題：

1. **這筆資料跨過了架構圖上的哪個服務與邊界？** 如果多了一個新節點（例如第三方 webhook 或 CDN 快取），就順手補一條線。
2. **那條邊界對應到上述八種威脅與 CAP 故障模式中的哪幾種？** 不要看你的 UI 送什麼；假設攻擊者是自己手刻 HTTP request、header、檔名與網址，並假設下游網路隨時可能丟包或爆量。
3. **跨過邊界後，靠哪個硬性機制驗證？** 明確寫出名字：簽章驗證、Zod／JSON schema parse、`WHERE tenant_id = $2`、magic bytes 檢查、SHA-256 雜湊或 DB trigger。
4. **如果這一層破了或發生網路分區，下一層怎麼處理？** 事先想清楚退路與 fail-open／fail-closed 策略，才能分辨這個問題只是小故障，還是會演變成整站外洩。

> [!PRINCIPLE] 核心原則
> 信任到邊界為止。先把每個新功能放回系統設計圖上，看清楚每一站對應的威脅類別，再在邊界當下親自驗證身分、格式與授權，不要假設上一站已經幫你檢查好了。
