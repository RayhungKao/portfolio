---
title: "攻擊發生在哪裡：跨瀏覽器、edge、伺服器與儲存層的信任邊界"
---

**你會學到：** 什麼才是真正的 trust boundary（信任邊界）、現代 web app 裡的五條邊界、每一站沒驗證時實際會怎麼出事，以及為什麼「非瀏覽器呼叫端」與「對外請求」是最容易被忽略的隱藏邊界。

資安漏洞很少從「密碼學被破解」開始。沒有人會去暴力破解 AES-256 或 SHA-256 來打一個普通的網站。絕大多數的入侵，是因為某一個元件**信任了從「較不可信」元件跨過來的資料**，卻沒有先驗證它的來源、格式或權限。

這條線，就是 **trust boundary**。

## 五站，五條邊界

追蹤一個典型的請求，從使用者的瀏覽器走進一套現代架構——最前面是 CDN edge，後面是 Next.js Backend-for-Frontend（BFF）、獨立的 HTTP API、關聯式資料庫與物件儲存，再加上對第三方服務的呼叫：

![Five trust boundaries in a modern web stack](diagram:security-trust-boundaries)

每一個箭頭都代表兩側元件不共享相同的身分、權限，也沒有辦法直接檢查對方。下表整理了每一條邊界跨過去的東西、開發者最常犯的錯誤假設，以及接收方必須拿出的驗證證據：

| 邊界 | 跨過去的東西 | 常見的錯誤假設 | 邊界上必須做的驗證 |
| --- | --- | --- | --- |
| 1. Browser → Edge | HTTP request、cookie、header、JSON body、上傳檔案 | 「這個請求來自我的 React 表單，前端已經驗證過了。」 | Edge WAF／rate limit、TLS、嚴格解析、magic bytes 檢查 |
| 2. Edge → Origin | 轉送的請求、`CF-Connecting-IP`、TLS 終止後的流量 | 「打到我伺服器的封包一定都經過 Cloudflare。」 | Outbound-only tunnel 或防火牆 IP 白名單，外加 edge 注入的 origin secret header |
| 3. Web app (BFF) → API | 內部 HTTP 呼叫、bearer token、解析過的參數 | 「Next.js middleware 或 UI 已經把沒權限的按鈕藏起來了。」 | Token 驗證、schema 驗證、查詢時強制帶入 `account_id` 檢查所有權 |
| 4. API → Storage | SQL query、object key、檔案 bytes | 「不可變的資料列或存進去的檔案寫完就不會變了。」 | 參數化查詢、最小權限 DB role、trigger 與讀取時 SHA-256 驗證 |
| 5. API → External services | 對外抓網址、寄信、webhook、金流呼叫 | 「使用者貼的網址一定在公網上，而且回應很快。」 | 連線當下驗證解析後的 IP、手動追轉址並重驗、設 timeout 與大小上限 |

## 最容易爆開的三條邊界

抽象原則很好背，真正難的是在程式碼裡抓出那個錯誤假設。

### 邊界 1：前端驗證是 UX，不是資安

前端表單可能會限制 `maxLength={100}`、在 `<input accept="image/png">` 只讓選 PNG，或是把非擁有者的「刪除」按鈕停用。這些限制連一個最簡單的 `curl` 都擋不住：

```bash
# 直接繞過 React 驗證、停用的按鈕與選檔器副檔名限制
curl -X POST https://api.example.com/v1/assets \
  -H "Authorization: Bearer <token>" \
  -F "file=@payload.html;type=image/png"
```

保留前端驗證，是因為它能讓正常使用者立刻得到清楚的提示；但永遠不要拿它當成伺服器的防線。大小上限、MIME magic bytes、字串長度、合法 enum 值與資源所有權，全部都必須在伺服器端重新檢查。

### 邊界 2：無條件相信轉送過來的 header

當伺服器放在 CDN 後面時，它會讀 `CF-Connecting-IP` 或 `X-Forwarded-For` 來做 rate limit 與紀錄 audit log。如果你伺服器的公網 IP 與 port 443 直接暴露在外，攻擊者可以繞過 CDN 直打進來：

```http
GET /v1/auth/email HTTP/1.1
Host: api.example.com
CF-Connecting-IP: 198.51.100.42
```

每次換一個偽造的 IP header，看起來就像全新的訪客，輕鬆繞過 IP rate limit。正確解法是從架構層把邊界 2 鎖死：用 outbound-only tunnel 關掉入站 HTTP port（或防火牆只放行 CDN 公布的 IP 範圍），並驗證由 edge 注入的 origin secret header（見 [The edge security layer](/blog/edge-security-layer)）。

### 邊界 3：只把授權檢查放在前端層

在 Next.js 搭配獨立 API 的架構裡，很容易想把 session 檢查與導轉都寫在 `proxy.ts` / `middleware.ts`，就以為後面的 `/v1/*` 很安全。這個假設會在兩個地方破功：

1. **直接打 API 的呼叫端**（CLI、webhook、手機 App、AI agent）完全不會經過 Next.js。
2. **就算走 BFF**，某個 route handler 在轉發動態 ID（例如 `/api/brands/[id]` → `/v1/brands/[id]`）時，也可能漏掉所有權檢查。

把 API 當成驗證、授權與 rate limit 的最終權威。BFF 專心做瀏覽器專屬的防禦：把 token 鎖進 `HttpOnly` cookie、檢查 CSRF header，以及用嚴格的 CSP 輸出 HTML。

## 團隊最常忘記的兩個方向

大部分架構圖只畫「從左到右」的箭頭（使用者發進來的請求），但另外兩個方向的風險一樣大：

- **後端自己當 client（邊界 5）：** 當某個 API 接收使用者輸入的網址去檢查網站、抓頭像或呼叫 webhook 目標時，目的地是攻擊者決定的。如果沒有 IP 驗證與 timeout 上限，你的後端就會變成打進內網的跳板（見 [When your backend is a client: preventing SSRF](/blog/preventing-ssrf)）。
- **非同步與間接入口：** 金流或寄信服務打進來的 webhook、背景 worker 消費的 queue payload、以及影像處理 worker 解析的上傳檔案。它們通常沒有瀏覽器 session，權限卻往往比一般 HTTP request 還高——所以這些入口的邊界檢查一樣不能少。

## 發 PR 前的兩分鐘習慣：先沿著邊界畫一遍

每次新增路由、外部串接或儲存路徑時，花兩分鐘問這四個問題：

1. **這筆資料跨過了五條邊界中的哪幾條？** 如果多了一個新節點（例如第三方 webhook 或 CDN 快取），就順手補一條線。
2. **呼叫端真正的身分與最壞的輸入是什麼？** 不要看你的 UI 送什麼；假設攻擊者是自己手刻 HTTP request、header、檔名與網址。
3. **跨過邊界後，靠哪個硬性機制驗證？** 明確寫出名字：簽章驗證、Zod／JSON schema parse、`WHERE account_id = $2`、magic bytes 檢查、SHA-256 雜湊或 DB trigger。
4. **如果這一層破了，下一層由誰接手？** 知道退路在哪裡，才能分辨這個 bug 只是小故障，還是會演變成整站外洩。

> [!PRINCIPLE] 核心原則
> 信任到邊界為止。每一個元件都要親自驗證收到的身分、格式與授權，不要假設上一站已經幫你檢查好了。
