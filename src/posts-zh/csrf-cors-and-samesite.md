---
title: "CSRF、CORS 與 SameSite：如何確認請求真的來自你自己的頁面"
---

**你會學到：** CSRF（Cross-Site Request Forgery，跨站請求偽造）如何在不需要 XSS 的情況下濫用瀏覽器自動附帶的 cookie、SOP（Same-Origin Policy，同源政策）與 CORS（Cross-Origin Resource Sharing，跨來源資源共用）和 CSRF 的精確差異、錯誤的 `Access-Control-Allow-Origin` 設定如何直接外洩私密 SaaS 資料、如何用 `SameSite=Lax` 搭配 `Sec-Fetch-Site` 與 `Origin` 打造無狀態雙層防禦，以及 OAuth 回呼與多子網域的實務邊界情境。

只要瀏覽器會在送出請求時自動帶上 [`HttpOnly` session cookie](/blog/cookies-tokens-and-bff)，一種隱蔽的攻擊就成了可能：**CSRF（Cross-Site Request Forgery，跨站請求偽造）**。不同於把程式注入你網域內的 XSS，CSRF 利用的是瀏覽器的預設行為——當*另一個網站*觸發對你端點的請求時，瀏覽器仍會把使用者的登入 cookie 一併送出去。

## CSRF 攻擊實際上是怎麼運作的

理解 CSRF 要從瀏覽器的基石規則開始：**SOP（Same-Origin Policy，同源政策）**。兩個網址只有在協定（scheme）、主機（host）與連接埠（port）完全相同時才屬於同一個 **origin**（例如 `https://app.example.com:443`）。SOP 會阻止 `https://evil.example` *讀取* `https://app.example.com` 的回應內容，**但不會阻止 `evil.example` 對 `app.example.com` 送出請求**。

### 具體攻擊手法

- **目標對象：** 一名已透過 session cookie 登入 `https://app.example.com` 的 SaaS 使用者（例如工作區管理員）。
- **攻擊方式：** 在登入狀態仍有效時，受害者點開 Email 連結或瀏覽了惡意網站 `https://evil.example`。該頁面藏著一個會自動送出的 HTML 表單：
  ```html
  <!-- 放在 https://evil.example 上的惡意頁面 -->
  <form action="https://app.example.com/api/projects/123/delete" method="POST">
    <input type="hidden" name="confirm" value="true" />
  </form>
  <script>document.forms[0].submit();</script>
  ```
- **造成的後果：** 若 session cookie 缺少 `SameSite` 保護且伺服器未驗證請求來源，瀏覽器會乖乖附上受害者的 cookie 送出這筆 `POST`。伺服器看到合法 session，直接刪除專案 `123`（或把攻擊者加為管理員）並回傳 `200 OK`。攻擊者看不到回應，但根本不需要看——破壞已經寫進資料庫了。

## 為什麼 CORS 不能防 CSRF（而且設錯 CORS 會外洩資料）

工程師常把 SOP、CORS 與 CSRF 混為一談，因為三者都跟跨來源流量有關。請把各自職責分清楚：

| 機制 | 控制什麼 | 能擋下跨站狀態變更（CSRF）嗎？ |
| --- | --- | --- |
| **同源政策（SOP）** | 瀏覽器預設規則，禁止某個 origin *讀取*另一個 origin 的回應 | **不能**——表單與簡單 `fetch` 依然會打到伺服器 |
| **CORS（`Access-Control-Allow-*`）** | 伺服器主動*放寬* SOP，允許白名單內的 origin 讀取回應或送自訂標頭 | 對簡單請求**不能**；只會攔截需要 preflight 的請求 |
| **CSRF 防禦（`SameSite` + Fetch Metadata + `Origin`）** | 阻擋瀏覽器或伺服器執行由其他網站觸發的*非預期狀態變更* | **可以** |

### 為什麼 CORS 擋不住 CSRF

瀏覽器把跨來源請求分成**預檢請求（preflighted request，會先送 `OPTIONS` 確認）**與**簡單請求（simple request，直接略過 `OPTIONS`）**。一個帶 `Content-Type: application/x-www-form-urlencoded`、`multipart/form-data` 或 `text/plain` 的 HTML `<form method="POST">` 就屬於**簡單請求**。就算你的伺服器完全沒回傳任何 CORS 標頭，瀏覽器還是會把 `POST` 直接送進後端並執行寫入，*等到回應回來時*才攔截 `evil.example` 不讓它讀取結果。

### 錯誤的 CORS 設定如何造成資料外洩

反過來說，寬鬆的 CORS 設定會主動*打破* SOP，把私密資料雙手奉送給網路上任何網站：

```ts
// 壞例子：盲目把請求帶來的 Origin 標頭原封不動回傳，還開啟憑證傳輸
const origin = req.headers.get('origin');
if (origin) {
  res.headers.set('Access-Control-Allow-Origin', origin); // 直接信任 https://evil.example！
  res.headers.set('Access-Control-Allow-Credentials', 'true');
}
```

另一個常見地雷是寫成 `origin.endsWith('example.com')`，結果連 `https://notexample.com` 都放行！只要攻擊者在 `https://evil.example` 呼叫 `fetch('https://app.example.com/api/invoices', { credentials: 'include' })`，伺服器一反射對方的 origin，瀏覽器就會把受害者的所有帳單資料交出去。

```ts
// 正確寫法：嚴格精確比對白名單（若是同源 BFF，甚至直接不要回傳任何 CORS 標頭）
const ALLOWED_ORIGINS = new Set(['https://app.example.com']);
const origin = req.headers.get('origin');
if (origin && ALLOWED_ORIGINS.has(origin)) {
  res.headers.set('Access-Control-Allow-Origin', origin);
  res.headers.set('Access-Control-Allow-Credentials', 'true');
  res.headers.set('Vary', 'Origin'); // 避免 CDN 把某個 origin 的 CORS 標頭快取給別人
}
```

## 現代瀏覽器的無狀態雙層 CSRF 防禦

傳統網站會在每個 HTML 表單塞入 **synchronizer token**（每個 session 專屬的隨機隱藏欄位）。對於現代以 cookie 驗證的 BFF（`/api/*`），OWASP CSRF Prevention Cheat Sheet 與 MDN 推薦更乾淨的**無狀態雙層防禦**，省去多分頁 token 同步的維護痛點：

### 第一層：`SameSite` Cookie 屬性（`Lax`、`Strict` 與 `None`）

`SameSite` 決定瀏覽器在跨站請求時要不要附上 session cookie：

- **`SameSite=Strict`：** 任何跨站請求一律不帶 cookie。**實務取捨：** 使用者從 Gmail、Slack 或 OAuth 導回點擊 `https://app.example.com/invoices/42` 時，瀏覽器會拿掉 cookie，迫使明明已登入的使用者重登一次。
- **`SameSite=Lax`（推薦預設值）：** 跨站 `POST`、`PUT`、`PATCH`、`DELETE` 與背景子請求都不帶 cookie，但保留頂層安全的 `GET` 導覽，讓信件連結與書籤順暢運作。*（鐵律：絕不可讓 `GET` 請求修改狀態！）*
- **`SameSite=None; Secure`：** 所有跨站請求都帶 cookie。除非必須把元件嵌進第三方網站的 `<iframe>`，否則一律避免；若真要使用，必須搭配明確的 anti-CSRF token。

### 第二層：伺服器端 Fetch Metadata（`Sec-Fetch-Site`）與 `Origin` 驗證

千萬不要只靠 `SameSite=Lax`。首先，`SameSite` 判斷的是 **site** 邊界（可註冊網域 `example.com`）而非 **origin** 邊界：遭到入侵的兄弟子網域（如 `blog.example.com` 或 `docs.example.com`）仍被視為 `same-site`，一樣會帶出 `SameSite=Lax` cookie！其次，縱深防禦要求伺服器端具備獨立把關。

現代瀏覽器會自動送出 **Fetch Metadata** 標頭——特別是 `Sec-Fetch-Site`（值為 `same-origin`、`same-site`、`cross-site` 或 `none`）——屬於禁止前端 JavaScript 偽造的受保護標頭。請在每條非 `GET`/`HEAD` 的 BFF 路由上，將 `Sec-Fetch-Site`、精確 `Origin` 比對與 JSON `Content-Type` 檢查疊在一起：

```ts
// 正確寫法：給 cookie 驗證 BFF 寫入路由使用的無狀態 CSRF 守衛
const SAFE_METHODS = new Set(['GET', 'HEAD', 'OPTIONS']);
const CANONICAL_ORIGIN = 'https://app.example.com';

export function verifySameOriginMutation(req: Request): Response | null {
  if (SAFE_METHODS.has(req.method)) return null;

  // 1. Fetch Metadata 檢查（嚴格要求 same-origin，連兄弟子網域一併擋下）
  const fetchSite = req.headers.get('sec-fetch-site');
  if (fetchSite && fetchSite !== 'same-origin') {
    return new Response('Forbidden: cross-origin mutation rejected', { status: 403 });
  }

  // 2. Origin 標頭備援與嚴格精確比對
  const origin = req.headers.get('origin');
  if (origin) {
    if (origin !== CANONICAL_ORIGIN) {
      return new Response('Forbidden: origin mismatch', { status: 403 });
    }
  } else if (!fetchSite) {
    // 瀏覽器寫入請求同時缺少 Sec-Fetch-Site 與 Origin：預設拒絕（fail closed）
    return new Response('Forbidden: missing origin metadata', { status: 403 });
  }

  // 3. 在 JSON API 端點拒絕簡單 HTML 表單的 Content-Type
  const contentType = req.headers.get('content-type') ?? '';
  if (!contentType.toLowerCase().startsWith('application/json')) {
    return new Response('Unsupported Media Type', { status: 415 });
  }

  return null;
}
```

## 實務取捨與邊界情境

在正式 SaaS 上線嚴格來源驗證時，請預先處理三種常見邊界情境：

1. **OAuth／SAML／金流服務回呼：** 身分提供者（IdP）或金流閘道以 `POST` 打回 `/api/auth/callback` 時，本質上就是合法的 `cross-site` 請求。請*僅對該精確回呼路由*豁免 `Sec-Fetch-Site` 檢查，並改以綁定 `HttpOnly` cookie 的加密 `state` 參數加上 PKCE（Proof Key for Code Exchange）或 HMAC webhook 簽章驗證。
2. **多子網域 SaaS（`*.example.com`）：** 如果你在兄弟子網域託管行銷部落格或客戶自訂頁面，強制要求 `Sec-Fetch-Site: same-origin`（而不只是拒絕 `cross-site`）並搭配 [`__Host-` cookie](/blog/cookies-tokens-and-bff)，才能防止失守的兄弟子網域偽造對 `app.example.com` 的請求。
3. **高風險破壞性操作：** 對不可逆動作（刪除整個租戶工作區或轉移帳單所有權），額外要求在 JSON body 裡帶入使用者刻意輸入的確認字串（例如工作區 slug）或重新輸入密碼驗證。

## 在 CI 自動驗證 CSRF 與 CORS 防線

在 CI 加入三條快速 HTTP 整合測試，確保重構 middleware 時不會意外開洞：

- **攔截跨站寫入：** 帶合法 cookie 與 `Sec-Fetch-Site: cross-site`、`Origin: https://evil.example` 送出 `POST /api/projects` → 斷言回傳 `403 Forbidden` 且資料庫沒有新增任何紀錄。
- **攔截簡單表單提交：** 帶合法 cookie、同源標頭但 `Content-Type: application/x-www-form-urlencoded` 送出 `POST /api/projects` → 斷言回傳 `415 Unsupported Media Type`。
- **拒絕未授權 CORS 來源：** 帶 `Origin: https://evil.example` 送出 `GET /api/invoices` → 斷言回應沒有 `Access-Control-Allow-Origin`（絕不能回傳 `https://evil.example`，也不能搭配 `Access-Control-Allow-Credentials: true` 回傳 `*`）。

> [!PRINCIPLE] 核心原則
> CORS 只用來決定「誰能讀回應」，絕不要指望它擋下狀態變更。在每一條以 cookie 驗證的寫入端點上，把 `SameSite=Lax`、`Sec-Fetch-Site: same-origin`、精確 `Origin` 比對與 `application/json` 檢查疊成防線。
