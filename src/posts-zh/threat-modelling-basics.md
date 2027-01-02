---
title: "不流於形式的 threat modelling：資產、攻擊者與 blast radius"
---

**你會學到：** 取代笨重資安表格的四個問題、怎麼用白話版 STRIDE 有系統地找威脅、一個真實「貼網址檢查」功能的 threat model 完整示範，以及怎麼用 blast radius（爆炸半徑）區分「上線前必擋」與「可誠實延後」的項目。

很多團隊跳過 threat modelling（威脅建模），是因為想到要開一整週的工作坊、做合規文件、填僵化的風險分數矩陣。但對小型產品或新功能來說，只要花十五分鐘問完四個直白的問題，就能在**寫下第一行 code 之前**抓出大多數高衝擊的設計缺陷——那時候改架構的成本最低。

## 四個問題

1. **我們要蓋什麼？** 在白板或 markdown 裡畫出資料流：呼叫端、endpoint、queue、storage 與外部服務（見 [攻擊發生在哪裡](/blog/where-attacks-happen)）。
2. **有哪些東西值得保護？** 列出具體資產——session token、使用者 Email、私有檔案、不可變的歷史紀錄、雲端憑證、帳務狀態、寄信網域信譽，以及運算預算（CPU、RAM、egress）。
3. **哪裡可能出事？** 沿著每一條 trust boundary 檢查攻擊者可能怎麼濫用。
4. **我們打算怎麼處理？** 針對每個風險，誠實選一個決定：*mitigate*（修設計）、*contain*（縮小 blast radius）、*detect*（發生時發告警），或 *accept*（寫清楚為什麼先延後、以及什麼條件會觸發重審）。

## 六個問題找出「哪裡可能出事」（白話版 STRIDE）

與其在架構圖的箭頭上憑感覺瞎猜，不如直接用經典的六字訣 **STRIDE**，換成工程師日常的白話問句：

| 字母 | 威脅 | 在每條邊界問的白話問題 | 具體 Web 例子 |
| --- | --- | --- | --- |
| **S** | Spoofing（偽冒） | 有人可以假裝成別人嗎？ | 偽造 webhook、假造 `CF-Connecting-IP`、竊取 session cookie |
| **T** | Tampering（竄改） | 資料在傳輸或儲存時會被偷改嗎？ | 改寫不可變版本列、偷改別人草稿、掉包物件儲存裡的檔案 |
| **R** | Repudiation（否認） | 有人做了操作卻沒留下證據嗎？ | 刪帳號或輪換金鑰卻沒有任何 audit log 紀錄 |
| **I** | Information disclosure（外洩） | 有人能讀到不該看的東西嗎？ | IDOR（`GET /projects/:id` 漏帶 `tenant_id`）、log 印出密鑰、外露 stack trace |
| **D** | Denial of service（阻斷服務） | 單一呼叫端能打爆 CPU、RAM 或帳單嗎？ | 圖片解壓縮炸彈、沒有限流的登入驗證信、無窮轉址迴圈 |
| **E** | Elevation of privilege（提權） | 呼叫端能拿到超出預期的權限嗎？ | 用 DB superuser 跑 API、SSRF 偷到主機 IAM 憑證、相信前端 JSON 傳來的 `isAdmin: true` |

## 實戰示範：幫「貼網址檢查」功能做 threat model

假設你要新增一個功能：使用者貼上任何網址，後端主動去抓這個網站的 favicon、Open Graph 圖片與 metadata。

**1. 資料流：** `Browser → Web BFF (/api/checks) → Core API (/v1/checks) → 外部網站（使用者輸入的網址）→ Primary DB + Object Storage（縮圖）`。

**2. 值得保護的資產：** 雲端主機憑證、內網私有服務（DB、快取）、API worker 的記憶體與 CPU、資料庫空間，以及其他租戶的檢查紀錄。

**3. 沿邊界找到的威脅：**

- **提權／外洩（SSRF，伺服器端請求偽造）：** 攻擊者故意填進內網位址，誘騙伺服器幫他打自家內網——例如 `http://169.254.169.254/latest/meta-data/`（雲端主機的憑證介面），或是一個會 `302` 轉址到 `http://127.0.0.1:6379`（內網快取）的公開網址。
- **阻斷服務（慢速／超大回應與爆量流量）：** 攻擊者貼一個吐出 10 GB 資料或卡住 5 分鐘的網址，把 worker 連線池塞爆並拖垮其他租戶。
- **外洩（IDOR，不安全物件直接參考）：** 租戶 B 拿自己合法的登入 token，把網址裡的 ID 換成租戶 A 的（`GET /v1/checks/<A的id>`），偷看別人的檢查報告。
- **竄改／XSS（跨站腳本攻擊）：** 抓回來的 HTML 藏著 `<script>`，或 SVG 縮圖夾帶惡意 JavaScript，如果直接畫進報告頁面就會在瀏覽者的分頁裡執行。

**4. 寫 code 前先定下的決定：**

- 抽一個共用的 `publicFetch` helper：連線當下驗證解析後的 IP、手動追轉址並每一跳重驗，限制最多 5 次轉址、8 秒 timeout、2 MB 回應上限——*mitigate*。
- 雲端主機強制開啟 **IMDSv2**（Instance Metadata Service v2，讀取主機憑證前必須先透過 `PUT` 取得 session token，直接擋掉單純的 `GET` 型 SSRF）、隔離內網服務，並將重型抓取丟進有上限的 queue 搭配 circuit breaker——*contain*。
- `check_reports` 查詢一律帶 `WHERE id = $1 AND tenant_id = $2`，別人的 ID 回 `404`——*mitigate*。
- 抓回來的文字一律經過框架跳脫（escaping），縮圖重新轉成 PNG，並套用 **Strict CSP**（要求瀏覽器只執行帶有伺服器隨機 nonce 或建置期雜湊值的腳本）——*mitigate + contain*。
- 記錄被拒絕的 SSRF 請求，對異常 `404` 與 rate limit 尖峰設告警——*detect*。

在紙上花五分鐘，就在第一個 PR 出現之前消滅了四個嚴重漏洞。

## 用 blast radius 排序，不要糾結抽象分數

不是每個漏洞都該用同樣的急迫度處理。與其爭論某個問題算「6.4 分」還是「7.1 分」，不如直接看 **blast radius**——如果這單一個洞現在被利用，會炸掉多少東西？

| 漏洞 | Blast radius | 優先級 |
| --- | --- | --- |
| 資料庫密碼或雲端 IAM key 外洩 | 整個產品、所有使用者、所有歷史資料 | 上線前立刻修 |
| `GET /projects/:id` 漏加 `tenant_id` 過濾（IDOR） | 所有租戶的私人資料 | 上線前立刻修 |
| SSRF 打到雲端 metadata endpoint | 主機上的雲端憑證被偷走 | 上線前立刻修 |
| 沒有使用者輸入的靜態頁缺 CSP header | 立即風險低，但 defence in depth 較弱 | 全面推廣前補齊 |
| 偶爾有吵鬧爬蟲打到已快取的公開頁 | 少量頻寬消耗 | 監控並在需要時加 rate limit |

## 記錄你刻意延後的項目

把延後的項目寫下來，不是逃避資安，而是讓個人開發者或小團隊的優先順序保持誠實。每一筆被接受的風險都要有**三個欄位**：

1. **延後了什麼**（例如：「先用單台主機部署，沒有 Multi-AZ」或「暫緩自動化收集 CSP violation report」）。
2. **為什麼現在可接受**（例如：「免費 v1 階段，已有每日加密異地備份並實測過還原」）。
3. **明確的重審觸發條件**（例如：「第一位付費客戶簽約，或同時在線突破 500 人」）。

沒有觸發條件，「之後再做」就會安靜地變成「永遠不做」。

> [!PRINCIPLE] 核心原則
> 好的 threat modelling 短小、具體，而且綁在一張架構圖上。用 STRIDE 掃過每一條邊界、優先修補 blast radius 最大的漏洞，並幫每個延後的風險綁上重審的觸發條件。
