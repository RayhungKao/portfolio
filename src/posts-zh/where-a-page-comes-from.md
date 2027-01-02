---
title: "網頁是怎麼來的：瀏覽器、伺服器與 HTTP"
---

**你會學到：** 一個請求從輸入網址到畫面出現的完整路徑、構成網頁的三種語言各自負責什麼，以及為什麼開發環境和正式環境的行為會不一樣。

這個系列後面的每一篇文章，都建立在同一個畫面上：從輸入網址到看見網頁之間，到底發生了什麼事。其實比想像中短得多。

## 一個網頁是一連串的請求

網頁不是單一一個檔案。瀏覽器向伺服器要一個頁面、拿到 HTML，讀完之後發現還需要其他檔案，於是再繼續要。

![瀏覽器與伺服器之間構成單一頁面的請求鏈](diagram:page-request-chain)

這張圖裡有三個角色：

- **瀏覽器（client）**：跑在使用者裝置上的程式，負責發出請求，並把拿到的結果畫成畫面。例如：手機上的 Chrome。
- **伺服器（server）**：回應請求的電腦。例如：`example.com` 背後那台回傳部落格頁面的機器。
- **HTTP**：雙方約定好的提問與回答格式。例如：`GET /blog` 是一個問題，而帶著狀態碼 `200` 和一段 HTML 的回應就是答案。

## 瀏覽器收到什麼

| 語言 | 負責什麼 | 範例 |
| --- | --- | --- |
| HTML | 內容與結構 | 標題、段落、連結、文章列表。 |
| CSS | 外觀 | 顏色、版面配置、字型、深色主題。 |
| JavaScript | 行為與資料 | 處理點擊、驗證表單、載入更多文章。 |

## 一個請求的路徑

1. **DNS 查詢**：瀏覽器把 `example.com` 轉成 IP 位址，就像查電話號碼一樣。
2. **建立連線**：連向那個位址（如果網址是 `https` 開頭，就會加上 TLS）。
3. **送出請求**：送出 `GET /blog`。
4. **回傳 HTML**：伺服器回傳該頁面的 HTML。
5. **後續請求**：HTML 裡提到了樣式表、script 和圖片，瀏覽器會逐一向伺服器請求這些檔案。
6. **渲染畫面**：瀏覽器把所有東西組合起來，畫出網頁。

HTML 通常只是開始。後面很多篇文章討論的，都是第一次回應裡裝了什麼，以及是誰把它產出來的。

## HTTP 與 HTTPS

HTTPS 就是外層包了 TLS 的 HTTP。TLS 提供三件事：**加密**（咖啡廳 Wi-Fi 上的其他人看不見傳輸內容）、**身分驗證**（你連上的確實是真正的 `example.com`），以及**完整性**（內容在傳輸途中沒有被竄改）。瀏覽器會把純 HTTP 的頁面標示為「不安全」。

這不只是網址列上有沒有鎖頭圖示（Chrome 後來已將鎖頭改為調整設定圖示，tune icon）的問題。所謂的 secure context（安全環境），是指瀏覽器夠信任、願意解鎖強大功能的頁面：透過 HTTPS 提供，或是來自 `localhost`（或 `127.0.0.1`）的頁面。這些需要 secure context 才能用的功能包括 Service Worker、定位（geolocation）、相機和麥克風。

所以在 `http://localhost:3000` 上，就算沒有 HTTPS，相機和 Service Worker 也能正常運作。但同一個頁面如果從手機用 `http://192.168.1.10:3000` 開啟，就不算 `localhost`，瀏覽器會把這兩項功能都擋掉。

## 四種環境，兩種行為

同一個 App 會在好幾個地方跑，但不是每個地方都用 HTTPS。開發時在 `localhost` 上用純 HTTP 只是最省事的預設值，不是最佳實務。遇到下面任何一種情況時，就該換成本機 HTTPS：

- 你從手機或同一個網路上的其他裝置測試，例如 `http://192.168.1.10:3000`。
- 你要測試標了 `Secure` 的 cookie 或 OAuth callback。
- 你用自訂的本機網域，例如 `http://app.local:3000`，而不是 `localhost`。

| 環境 | 協定 | 說明 |
| --- | --- | --- |
| 開發（Development） | 預設在 `localhost` 上跑 HTTP | 遇到上面幾種情況時，用 mkcert 之類的工具在本機啟用 HTTPS。 |
| 測試（Test） | HTTP，通常跑在 CI 上 | End-to-end 測試（例如 Playwright 或 Cypress）雖然會開真實瀏覽器，但連的是 `localhost`，所以純 HTTP 沒問題。 |
| 預備（Staging） | HTTPS | 設定要跟正式環境一致，有問題才能在這裡先抓出來。 |
| 正式（Production） | 只用 HTTPS | 把 HTTP 轉址到 HTTPS，並加上 HSTS header，讓瀏覽器之後不再嘗試走 HTTP。 |

開發環境和正式環境之間的落差，經常會引出一組很固定、可預期的 bug：

- 標了 `Secure` 的 cookie 不會透過純 HTTP 傳送。現代瀏覽器（包含 Safari 17.4+）對 `localhost` 開了特例，但舊版 Safari 沒有，且這個特例仍不適用於非 `localhost` 的區網 IP（如 `http://192.168.1.10:3000`）——所以在 `localhost` 能正常登入，換用其他裝置透過純 HTTP 測試時仍可能無聲無息地失敗。
- 設了 `SameSite=None` 的 cookie 必須同時標上 `Secure`，因此在純 HTTP 下會直接消失。Cookie 屬性的細節請見[身分驗證：session 與 JWT](/blog/authentication-session-vs-jwt)。
- 在 OAuth 服務商那邊註冊的 redirect URL 寫的是 `https://example.com/callback`，不是 `http://localhost:3000/callback`。
- CORS 只允許某個 origin，但頁面是從另一個 origin 提供的。
- Mixed content（混合內容）：在 HTTPS 頁面中，現代瀏覽器會直接封鎖主動混合內容（`http://` 的 `<script>`、CSS、`fetch()`、`<iframe>`），並將被動混合內容（`http://` 的圖片、音訊、影片）自動升級（autoupgrade）為 HTTPS（若對方主機不支援 HTTPS 則會載入失敗）。

Staging 環境和環境變數能攔下大多數這類問題，[部署與環境設定](/blog/deployment-and-env-setup)會詳細談。大多數靜態託管平台也都會自動幫你簽發憑證。

## 前端與後端

「前端」指的是跑在瀏覽器裡的程式碼；「後端」指的是跑在伺服器上的程式碼。JavaScript 兩邊都能跑，所以光看語言名稱，並不能知道程式是在哪裡執行的。下一篇文章就會把這件事拆開來看。

> [!PRINCIPLE] 核心原則
> 一個網頁是一連串的請求與回應，而 HTML 只是第一個回應而已。
