---
title: "攻擊發生在哪裡：從系統架構畫出信任邊界與威脅地圖"
---

**你會學到：** 怎麼把任何現代 SaaS 應用抽象成五條 trust boundary（信任邊界）、八大主流攻擊**究竟出現在架構圖的哪個位置**、每種威脅用白話講到底在做什麼、高流量與網路分區如何迫使系統在 **CAP（Fail-Open vs Fail-Closed）** 之間做取捨，以及發 PR 前兩分鐘就能抓出邊界漏洞的檢查習慣。

資安漏洞很少從「密碼學被破解」開始。沒有人會去暴力破解 AES-256 或 SHA-256 來打一個普通的網站。絕大多數的入侵，是因為某一個元件**信任了從「較不可信」元件跨過來的資料**，卻沒有先驗證它的來源、格式或權限。

這條線，就是 **trust boundary**。在談任何防禦工具或 HTTP header 之前，先回到 system design，把整座系統的服務與資料流畫出來。

## 從系統設計抽象化：五站，五條邊界

把框架名稱拿掉，幾乎所有線上 SaaS 都能抽象成同一套多層資料流：**Browser 或 Mobile App** 透過 **Edge / CDN / Ingress** 連到 **Web Frontend（BFF）**，再呼叫 **Core API / Services**；背後接著 **Primary DB、Cache、Object Storage、Message Queue、Secrets/KMS**、**Async Worker** 與 **External services & IdP**：

![Five trust boundaries in a modern web stack](diagram:security-trust-boundaries)

每一條虛線都代表兩側元件不共享相同的身分、權限，也沒有辦法直接檢查對方：

| 邊界 | 跨過去的東西 | 常見的錯誤假設 | 邊界上必須做的驗證 |
| --- | --- | --- | --- |
| 1. Browser → Edge | HTTP request、cookie、header、JSON、上傳檔案 | 「前端表單已經驗證過了。」 | Edge WAF／rate limit、TLS、嚴格 schema 解析、magic bytes 檢查 |
| 2. Edge → Origin | 轉送的請求、`CF-Connecting-IP`／`X-Forwarded-For` | 「打進伺服器的封包一定都經過 CDN。」 | 私有 VPC／outbound-only tunnel／IP 白名單 ＋ origin secret 驗證 |
| 3. Web (BFF) → API | 內部 HTTP／RPC 呼叫、bearer token、參數 | 「UI 已經把沒權限的按鈕藏起來了。」 | Token 驗證、schema 檢查、查詢強制帶 `tenant_id` 驗證所有權 |
| 4. API → Storage | SQL query、object key、檔案 bytes | 「不可變資料列與存好的檔案不會再變。」 | 參數化查詢、最小權限 DB role、trigger 與讀取時 SHA-256 驗證 |
| 5. API → External | 對外抓網址、寄信、webhook、金流呼叫 | 「使用者貼的網址一定指向快速且公開的網站。」 | 連線當下驗解析後 IP、手動追轉址並重驗、設 timeout 與大小上限 |

## 威脅地圖：八大主流攻擊打在架構的哪個位置

把八大 web 資安威脅——連同分散式高流量與網路分區邊界——直接釘在同一張 SaaS 系統設計圖上，資安就不再是一堆零散難背的英文縮寫，每一種攻擊都對應到**特定的服務或資料流箭頭**：

![Universal SaaS architecture map: security threats and traffic / outage / CAP boundaries](diagram:security-threat-map)

以下用白話講清楚地圖上這八種威脅到底在做什麼：

1. **XSS（Cross-Site Scripting，跨站腳本）——*瀏覽器渲染流*：** 攻擊者把惡意 JavaScript 偷渡進畫面顯示的字串（帳號名、留言或網址）。受害者瀏覽器直接用你的網域權限執行它，讀走畫面資料、偷走 `localStorage` 的 token，或冒充受害者呼叫 API。*（[XSS 原理](/blog/xss-from-first-principles)、[Strict CSP](/blog/strict-csp-vs-allowlists)）*
2. **CSRF（Cross-Site Request Forgery，跨站請求偽造）——*瀏覽器 → Edge / BFF cookie 流*：** 瀏覽器會自動帶上 session cookie，因此惡意網站（`evil.example`）可趁受害者登入時偷偷送出隱藏 `<form method="POST">` 執行刪改操作，除非 cookie 與伺服器驗證請求來源。*（[CSRF、CORS 與 SameSite](/blog/csrf-cors-and-samesite)）*
3. **DDoS、暴力破解與 Origin Bypass——*網際網路 → Edge → Origin 流*：** 一是狂打昂貴 endpoint（登入驗證信、搜尋、上傳）耗光 CPU 與預算；二是找出源站真實 IP 直連，整層繞過 CDN 限流並偽造 `CF-Connecting-IP`。*（[Rate limiting](/blog/rate-limiting-and-abuse-control)、[邊緣層安全](/blog/edge-security-layer)）*
4. **IDOR 與授權失效（Broken AuthZ）——*Web (BFF) / API Client → Core API 流*：** OWASP API 安全榜首。已登入的租戶 B 拿合法 token 把網址 ID 換成 `GET /v1/projects/proj_from_A`；若 API 只驗身分、漏驗所有權，就會直接吐出租戶 A 的私密資料。*（[AuthN vs AuthZ](/blog/authn-authz-and-idor)）*
5. **SQL Injection 與資料竄改——*API → DB & Object Storage 流*：** 未參數化的 SQL 拼接會讓攻擊者改寫查詢倒出或刪光資料表；更廣義的竄改則包含程式 bug 或過大權限的 DB 帳號覆寫不可變歷史紀錄，或偷換物件儲存裡的檔案。*（[資料庫層完整性](/blog/database-level-integrity)）*
6. **惡意檔案上傳與解壓縮炸彈——*API → Async Worker → Storage 流*：** 攻擊者把 HTML／JS 改名成 `logo.png`（MIME 偽造）、在 SVG 裡塞 `<script>` 觸發 Stored XSS，或上傳 50 KB 卻解開成 50,000 × 50,000 像素的 PNG 讓 worker 瞬間 OOM 當機。*（[處理不可信上傳](/blog/handling-untrusted-uploads)）*
7. **SSRF 與偽造 Webhook——*API ↔ External Services 雙向流*：** **SSRF（伺服器端請求偽造）**誘騙後端對外抓網址功能去打內網（如 `http://169.254.169.254/latest/meta-data/` 偷雲端憑證或 `127.0.0.1:6379`）；**偽造 Webhook** 則是直接對公開 `/webhooks/*` 送假付款／退信事件，必須對原始 bytes 驗證密碼學簽章。*（[防禦 SSRF](/blog/preventing-ssrf)、[Webhook 安全](/blog/webhook-security)）*
8. **供應鏈攻擊與密鑰外洩——*建置與部署管線（CI/CD）*：** 不小心 commit 進 git 的 `.env`／API key、被劫持的 npm／PyPI 套件，或未鎖定 commit SHA 的 CI Action，都能在第一個正式請求進來前直接拿下整座系統。*（[密鑰管理](/blog/secrets-management)、[供應鏈安全](/blog/supply-chain-security)）*

## 高流量衝擊、網路分區與 CAP：可用性本身就是資安

在 microservice 或分散式 SaaS 架構裡，資安（機密性、完整性、**可用性**）與可靠度無法切割。架構圖上的每條箭頭都是不可靠的網路，每個 service 都必須假設自己隨時會遇到**短時間極高流量、封包遺失、網路分區與機器突然中斷**——不論起因是惡意 DDoS 或故障引發的重試風暴。

當網路分區（**CAP** 裡的 **P**）發生時，每道防線都必須在**一致性（Fail-Closed，寧可拒絕）**與**可用性（Fail-Open，優先服務）**之間明確選邊：

| 邊界／故障情境 | 處理錯誤的後果 | 建議的 CAP 選擇與防護設計 |
| --- | --- | --- |
| **A. 短時間極高流量與重試風暴** | 單一慢服務吃乾執行緒／DB 連線池，連鎖拖垮整座 SaaS | Edge／Ingress 吸收洪峰、回 `429`/`503`＋`Retry-After` 實施 backpressure、用有上限的 **Message Queue** 緩衝重工作，並設 timeout 與 **Circuit Breaker** |
| **B. AuthN / AuthZ / KMS / 主資料庫網路分區** | 無法驗證權限卻放行，直接釀成跨租戶外洩 | **CP（Fail-Closed）：** 回 `503 Service Unavailable`，故障期間絕不跳過 token、租戶權限或簽章驗證 |
| **B. Rate-Limit 快取（Redis）網路分區** | 快取短暫重啟就把所有正常付費客戶擋在門外 | **AP（Fail-Open ＋ Edge 兜底）：** 應用層先放行並觸發高優先告警，靠最前端 Edge 限流頂住明顯洪峰 |
| **C. 封包遺失、機器中斷與重試** | 重試的寫入、job 或 webhook 導致重複扣款或狀態錯亂 | 所有寫入與消費者做成**冪等（Idempotent）**：寫入帶 `Idempotency-Key`，Webhook 與 job 在同一個 DB transaction 內做 `UNIQUE` 去重 |

## 最容易破功的三個錯誤假設

- **把前端驗證當成資安（邊界 1）：** `maxLength`、`<input accept="image/png">` 與停用按鈕都只是 UX。一行 `curl -F "file=@payload.html;type=image/png"` 就能整層繞過——檔案大小、magic bytes、schema 與所有權一律要在伺服器端重驗。
- **沒鎖源站就直接相信轉送的 IP header（邊界 2）：** 如果伺服器 port 443 直接暴露在公網，攻擊者只要直連 IP 並每次換一個假的 `CF-Connecting-IP: 198.51.100.42`，就能輕鬆繞過 IP 限流。必須把源站關進私有 VPC 或 outbound-only tunnel，並驗證 edge 注入的 origin secret。
- **只在 Web/BFF 層檢查授權（邊界 3）：** CLI、手機 App、webhook 與 AI agent 根本不走前端，而 BFF 轉發 `/api/projects/[id]` 這類動態路由也容易漏驗所有權。請把 Core API 當作 AuthN、AuthZ 與 rate limit 的最終權威，BFF 專心處理瀏覽器專屬防禦（`HttpOnly` cookie、CSRF 檢查、Strict CSP）。

## 發 PR 前的兩分鐘習慣

每次新增路由、外部串接或儲存路徑前，花兩分鐘問四個問題：

1. **這筆資料跨過了架構圖上的哪個服務與邊界？**
2. **那條邊界對應到八大威脅與 CAP 故障模式中的哪幾種？** 假設攻擊者手刻每一個 header、檔名與網址，且下游網路隨時會丟包或爆量。
3. **跨過邊界後，靠哪個硬性機制驗證？** 明確寫出名字：簽章驗證、Zod／JSON schema parse、`WHERE tenant_id = $2`、magic bytes、SHA-256 或 DB trigger。
4. **如果這一層破了或發生網路分區，下一層怎麼接手？** 事先想清楚退路與 fail-open／fail-closed 規則，才能分辨這只是小故障還是整站外洩。

> [!PRINCIPLE] 核心原則
> 信任到邊界為止。先把每個新功能放回通用 SaaS 架構圖上，點出每一站的威脅類別與 CAP 故障模式，再在邊界當下親自驗證身分、格式與授權，不要假設上一站已經幫你檢查好了。
