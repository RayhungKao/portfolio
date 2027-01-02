---
title: "CI 自動化安全測試：SAST、DAST 與安全端對端測試"
---

**你會學到：** 靜態應用程式安全測試（SAST）、動態應用程式安全測試（DAST）與安全端對端（E2E）測試各自擅長攔截什麼（以及各自的盲點）、怎麼把 OWASP ZAP 與 Semgrep 接進持續整合（CI）而不被誤報淹沒、多租戶 SaaS 必寫的壞例子對照好例子安全測試，以及為什麼每寫一條新安全測試都要故意破壞防護一次來驗證它真的有用。

寫在文件或 PR checklist 裡的安全規範，只要趕進度或團隊換血，幾週內就會開始失效；寫進 CI 自動化測試裡的安全規則，會在未來的每一個 pull request 永遠幫你把關。

## 安全測試金字塔：SAST、DAST 與安全 E2E 比較

就跟功能測試一樣，自動化安全驗證也適合疊成金字塔（對應[縱深防禦](/blog/defence-in-depth-three-stages)）。每一層檢查的面向不同，也各自補齊其他兩層的盲點：

| 測試層級 | 檢查對象 | 常見工具 | 速度與 CI 階段 | 最擅長抓到的問題 | 盲點 |
| --- | --- | --- | --- | --- | --- |
| **SAST**（靜態） | 原始碼與抽象語法樹（AST），不啟動程式 | Semgrep、CodeQL、ESLint 安全規則 | 數秒；每次 push 與 PR | 危險寫法（`eval`、SQL 字串拼接、`dangerouslySetInnerHTML`、弱亂數） | 無法驗證執行期標頭、反向代理設定或多租戶商業邏輯 |
| **DAST**（動態） | 透過真實 HTTP 探測運作中的服務 | OWASP ZAP（Zed Attack Proxy）基準掃描 | 1–3 分鐘；PR 或 staging | 遺漏安全標頭（`CSP`、`HSTS`、`X-Content-Type-Options`）、cookie 屬性、外露除錯路徑 | 不懂你的授權邏輯，也難以測透登入後的多步驟流程 |
| **安全 E2E**（端對端） | 真實認證、真實資料庫與真實瀏覽器的完整流程 | Playwright、Cucumber、HTTP 整合測試 | 2–5 分鐘；PR 合併門檻 | 授權漏洞（IDOR `404`）、CSRF `403`、SSRF 阻擋、CSP nonce 驗證、資料庫不可變觸發器 | 執行較慢、維護成本高；不應拿來重複測純邏輯的單元規則 |

這三層沒有任何一層可以取代另外兩層。**OWASP ZAP 根本不可能知道**租戶 B 不該讀到租戶 A 的 `project_id`——也就是 **IDOR（Insecure Direct Object Reference，不安全的直接物件參照）**——因為在掃描器眼裡，那只是一個正常的 `200 OK` JSON 回應。反過來，**Semgrep 也無法證明**你的反向代理或 Next.js middleware 在執行期真的送出了 `Strict-Transport-Security`（**HSTS，HTTP Strict Transport Security**）或合法的 **CSP（Content Security Policy）** nonce。

## SAST 與 DAST 實戰（以及如何馴服誤報）

### SAST：幾秒內攔截危險寫法
SAST 工具在程式還沒跑起來之前就先解析語法。舉例來說，Semgrep 或 ESLint 規則能在幾秒內擋下 SQL 字串拼接、`innerHTML` 賦值，或拿 `Math.random()` 而非 `crypto.randomBytes()` 產生安全 token。

```ts
// 壞例子：字串拼接直接招來 SQL injection——SAST 會立刻報錯
const row = await db.query(`SELECT * FROM projects WHERE id = '${req.params.id}'`);

// 正確寫法：參數化查詢把資料與 SQL 語法徹底分開
const row = await db.query('SELECT * FROM projects WHERE id = $1 AND tenant_id = $2', [
  req.params.id,
  req.user.tenantId,
]);
```

導入 SAST 最大的實務取捨是**誤報（false positives）**。第一天就把所有吵雜的社群規則全開，只會訓練工程師習慣性忽略掃描警告。比較健康的做法是從高信噪比的基準規則（例如 Semgrep 的 `p/owasp-top-ten` 或 CodeQL 預設查詢）起步，再補上符合自家框架的客製規則——例如只要有人新增 `dangerouslySetInnerHTML` 或 raw SQL helper 就自動標記，強制人工審查確認。

### DAST：驗證真實的 HTTP 回應
DAST 用外部掃描器的視角探測真正跑起來的網站。在 CI 裡針對該 PR 建出來的臨時容器跑 **OWASP ZAP** baseline scan，專門抓原始碼單元測試看不到的退化：重構時不小心弄丟 `Content-Security-Policy` 或 `X-Content-Type-Options: nosniff`、session cookie 漏設 `HttpOnly`／`Secure`／`SameSite=Lax`，或是內部的 `/metrics`、`/debug` 路徑意外暴露在公開埠口上。

## 每個 SaaS 應用都該寫的高價值安全 E2E 測試

安全 E2E 測試負責把你的**領域不變量（domain invariants）**固定下來——也就是專屬於你資料模型與信任邊界的規則。請永遠同時測「有權限的正常路徑」與「無權限的攻擊路徑」：

```ts
// 壞例子：只測租戶 A 讀得到自己的專案，完全測不到 IDOR 漏洞
test('owner can fetch project', async ({ request }) => {
  const res = await request.get(`/api/projects/${tenantAProject.id}`, {
    headers: { Cookie: tenantACookie },
  });
  expect(res.status()).toBe(200);
});

// 正確寫法：證明租戶 B 讀不到也探測不到租戶 A 的專案（IDOR 防禦）
test('other tenant cannot read project (returns 404)', async ({ request }) => {
  const res = await request.get(`/api/projects/${tenantAProject.id}`, {
    headers: { Cookie: tenantBCookie },
  });
  expect(res.status()).toBe(404);
  expect(await res.text()).not.toContain(tenantAProject.name);
});
```

幾乎每個 SaaS 專案的 CI 都值得納入以下六條高槓桿安全 E2E 測試：

1. **多租戶隔離（IDOR）：** 用租戶 A 建立資源，再拿租戶 B 的憑證呼叫所有讀取、修改與刪除端點，一律斷言回傳 `404`（見 [認證、授權與 IDOR](/blog/authn-authz-and-idor)）。
2. **CSP nonce 與 XSS（Cross-Site Scripting，跨站腳本攻擊）驗證：** 把 `"><img src=x onerror="window.__xss=1">` 存進專案名稱，用 Playwright 打開頁面，斷言 `window.__xss === undefined`、每個 `<script>` 都帶有回應標頭的 CSP nonce，且瀏覽器 console 零 CSP 違規（見[從第一性原理看 XSS](/blog/xss-from-first-principles)與 [CSP Nonce 與 Hash](/blog/csp-nonce-vs-hash)）。
3. **CSRF（Cross-Site Request Forgery，跨站請求偽造）攔截：** 對變更狀態的請求（`POST`、`PATCH`、`DELETE`）帶上 `Sec-Fetch-Site: cross-site` 或外部 `Origin` 標頭，斷言回傳 `403`（見 [CSRF、CORS 與 SameSite](/blog/csrf-cors-and-samesite)）。
4. **Webhook 與來源密鑰驗證：** 不帶共享 origin secret 或帶上錯誤的 **HMAC（Hash-based Message Authentication Code）** 簽章呼叫受保護的 webhook 端點，斷言遭到拒絕（見 [Webhook 安全](/blog/webhook-security)與[邊緣安全層](/blog/edge-security-layer)）。
5. **檔案上傳與 SSRF（Server-Side Request Forgery，伺服器端請求偽造）攔截：** 上傳偽裝成圖片的 HTML／SVG 檔案，並嘗試抓取雲端中繼資料網址（`http://169.254.169.254/latest/meta-data/`），斷言兩者皆遭阻擋（見[處理不可信上傳](/blog/handling-untrusted-uploads)與[防範 SSRF](/blog/preventing-ssrf)）。
6. **資料庫不可變性：** 直接對 append-only 的稽核或版本資料表下 raw SQL `UPDATE`／`DELETE`，斷言 PostgreSQL trigger 確實拋出例外（見[資料庫層級完整性](/blog/database-level-integrity)）。

## 變異測試你的安全測試：故意破壞防護一次

一條全綠的安全測試，依然可能毫無防護力。常見假象包括：測到拼錯的網址所以本來就回 `404`、只斷言 `status !== 200` 卻沒發現伺服器其實炸出 `500`，或者測試環境 mock 掉了真正負責授權的 middleware。

每寫完一條新安全測試，合併前請手動做一次**變異測試（mutation testing）**：

1. 寫完安全測試，確認它在現有防護程式碼上通過。
2. **故意用一個可編譯的小改動破壞這項安全防護**——例如拿掉 SQL 裡的 `AND tenant_id = $2`、把 `<script>` 的 `nonce` 屬性移除，或暫時註解掉 CSRF 的 `Origin` 檢查。
3. **跑一次測試，親眼確認它因為「對的原因」失敗**（例如租戶 B 拿到了 `200` 而不是 `404`）。如果漏洞都打開了測試還是一片綠，代表測試本身有問題，先修測試。
4. 還原安全防護，確認測試重新轉綠。

## 實務取捨與維持 CI 速度

如果每按一次儲存就跑完整瀏覽器與 DAST 掃描，開發節奏會被拖垮，團隊很快就會想辦法繞過 CI。請把管線分層設計：

- **快速 PR 回饋層（約 30–60 秒）：** SAST（Semgrep／ESLint）、機密掃描（`gitleaks`）、相依套件稽核，以及快速的單元／元件安全測試（URL 白名單解析、JSON Web Token（JWT）過期驗證、schema 檢查）。
- **合併把關層（約 2–5 分鐘）：** 在臨時啟動的真實 PostgreSQL、Redis 與 headless Chromium 上跑安全 E2E 測試，並對建置好的應用容器執行 OWASP ZAP baseline scan。
- **定期重構測試金字塔：** 當 E2E 測試越跑越慢時，把純解析或純渲染斷言往下搬到單元／元件測試，讓昂貴的完整瀏覽器與資料庫 E2E 專注守住真正的信任邊界。

> [!PRINCIPLE] 核心原則
> 用 SAST 攔截危險程式碼、用 DAST 守住 HTTP 與標頭衛生、用安全 E2E 驗證多租戶隔離與商業不變量——並且每條新測試都故意破壞防護一次，證明它真的守得住大門。
