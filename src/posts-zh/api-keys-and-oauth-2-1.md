---
title: "API Key 與 OAuth 2.1：設計安全的非瀏覽器存取機制"
---

**你會學到：** 為什麼瀏覽器 session cookie 絕不能拿來當程式用憑證、生產等級 API key 的五個核心條件（附具體 TypeScript 與 SQL 實作）、什麼時候該導入 OAuth 2.1 與 PKCE（RFC 7636）做委派授權、Refresh Token Rotation 如何抓出憑證外洩，以及 CI 裡應該自動化驗證哪些憑證邊界。

透過 `HttpOnly` cookie 與 **BFF（Backend for Frontend，前端專屬後端）** 保護的瀏覽器 session，是為了在網頁上點擊操作的人類使用者設計的（見 [Cookie、Token 與 BFF](/blog/cookies-tokens-and-bff)）。一旦你的 SaaS 需要服務瀏覽器以外的呼叫者——例如 **CLI（Command-Line Interface，命令列工具）**、**CI（Continuous Integration，持續整合）** 流程、排程同步腳本，或給 AI 代理人使用的 **MCP（Model Context Protocol）** 伺服器——這些呼叫者沒有瀏覽器 cookie jar，也沒有互動式登入畫面。

如果直接把網頁 session token 拿給機器重用，會製造極高風險的破口：**攻擊者專門盯著 git 歷史紀錄、CI 建置日誌或遭入侵的第三方整合裡外洩的憑證**。只要漏出的 token 擁有完整租戶權限、永不過期又無法單獨撤銷，攻擊者就能用一行 `curl` 在離線環境無限重放，直接繞過瀏覽器防護與 **MFA（Multi-Factor Authentication，多因素認證）**。

## 生產等級 API Key 的五個必要條件

當開發者要替**自己的** CLI、Terraform provider 或 CI runner 建立憑證時，API key 是最合適的工具。切記絕不要把明文 key 存進資料庫，也不要發放沒有權限範圍的「萬能鑰匙」。生產等級的 API key 設計必須具備五個特性：

1. **可辨識且區分環境的前綴：**
   正式環境採用 `app_live_<random>`、測試環境採用 `app_test_<random>`。像 `gitleaks` 或 GitHub Secret Scanning 這類密鑰掃描工具能瞬間辨識高辨識度前綴，外洩幾秒內就能發出告警甚至自動撤銷；開發者也不會不小心把正式 key 貼進本機 `.env`。
2. **高熵亂數搭配僅存雜湊：**
   使用至少 256-bit 的密碼學安全亂數（`crypto.randomBytes(32)`），在建立當下**只顯示明文一次**，資料庫裡只存它的 **SHA-256（Secure Hash Algorithm 256-bit）** 雜湊值與短查詢前綴。不同於低熵的人類密碼（需要 `Argon2id` 或 `bcrypt` 這類慢速雜湊來抵抗離線暴力破解），256-bit 均勻亂數在數學上無法暴力窮舉，因此使用高速的 `SHA-256` 既安全又能讓每次 API 請求的驗證延遲趨近於零。
3. **最小權限 Scope：**
   把每把 key 限制在明確權限，例如 `projects:read` 或 `invoices:write`，而不是整座租戶的刪除或帳務權限。每個路由都必須同時檢查 scope 與 `tenant_id` 隔離（見[認證 vs 授權](/blog/authn-authz-and-idor)）。
4. **有效期限與獨立單把撤銷：**
   支援選填 `expires_at` 與即時寫入 `revoked_at`，讓使用者能單獨撤銷某一台外洩的 CI runner，而不必把自己的瀏覽器登出或中斷其他整合服務。
5. **逐把歸因與獨立限流：**
   在稽核日誌記錄 `key_id`，並以 `key_id` 作為限流鍵，讓一支失控的腳本能被精準限速與追蹤，不拖累同一租戶的其他流量。

### 壞例子 vs 正確寫法：儲存與驗證 API Key

```ts
// 壞例子：資料庫直接存明文 key、用一般字串比對、沒有任何 scope 限制
const row = await db.query(
  'SELECT tenant_id FROM api_keys WHERE raw_key = $1',
  [token],
);
```

只要攻擊者拿到一份唯讀資料庫備份或透過 SQL injection 讀出資料表，所有客戶的正式 API key 就會立刻淪陷。正確做法是只存前綴與 SHA-256 雜湊，並用固定時間比對函式（`crypto.timingSafeEqual`）避免時間側信道洩漏：

```ts
// 正確寫法：前綴查詢 + SHA-256 雜湊 + 固定時間比對 + 撤銷與過期檢查
import crypto from 'node:crypto';

export function generateApiKey(env: 'live' | 'test') {
  const secret = crypto.randomBytes(32).toString('base64url');
  const prefix = `app_${env}_${secret.slice(0, 8)}`;
  const plaintext = `app_${env}_${secret}`;
  const keyHash = crypto.createHash('sha256').update(plaintext).digest();
  return { prefix, plaintext, keyHash }; // 明文只回傳一次；資料庫只存 prefix 與 keyHash
}

export async function verifyApiKey(bearerToken: string, requiredScope: string) {
  const prefix = bearerToken.slice(0, 17); // 例如 "app_live_" (9) + 8 碼
  const row = await db.query(
    `SELECT id, tenant_id, key_hash, scopes, expires_at, revoked_at
     FROM api_keys
     WHERE key_prefix = $1`,
    [prefix],
  );
  const key = row.rows[0];
  if (!key || key.revoked_at || (key.expires_at && key.expires_at < new Date())) {
    return null;
  }

  const candidateHash = crypto.createHash('sha256').update(bearerToken).digest();
  if (!crypto.timingSafeEqual(candidateHash, key.key_hash)) {
    return null;
  }
  if (!key.scopes.includes(requiredScope)) {
    throw new ForbiddenError(`Missing scope: ${requiredScope}`);
  }
  return { keyId: key.id, tenantId: key.tenant_id };
}
```

注意狀態碼的區隔：無效、過期或已撤銷的 key 一律回 `401 Unauthorized`；合法但缺少 `invoices:write` 權限的 key 則回 `403 Forbidden`。

## 什麼時候 API Key 不夠用：導入 OAuth 2.1 與 PKCE

當開發者把 key 貼進自己的 CI secret store 時，API key 很好用。但只要涉及**第三方 SaaS 整合、行動 App 或遠端 AI 代理人**需要代表使用者操作，API key 就會立刻捉襟見肘：

- 要求一般使用者把長效 API key 複製貼上到另一家廠商的表單，體驗差又容易發給過大的權限。
- 缺乏標準化的同意授權畫面（consent screen），也沒有自動短效過期機制。

**OAuth 2.1**（整合過去十年 OAuth 2.0 安全最佳實踐的 IETF 草案）徹底移除了歷史地雷——包含會把 token 漏在網址 fragment 的 **Implicit Grant**，以及直接傳密碼的 **ROPC（Resource Owner Password Credentials）**——並強制要求四道防線：

1. **所有用戶端強制使用 Authorization Code + PKCE（RFC 7636）：**
   **PKCE（Proof Key for Code Exchange，授權碼交換證明金鑰）** 保護無法安全藏匿靜態 `client_secret` 的公開用戶端（CLI、桌面應用、行動 App 與遠端 MCP 用戶端），防止授權碼遭攔截：
   - 導向 `/oauth/authorize` 前，用戶端先產生高熵亂數 `code_verifier`，並計算 `code_challenge = BASE64URL(SHA256(code_verifier))`。
   - 發送授權請求時帶上 `code_challenge` 與 `code_challenge_method=S256`。
   - 授權伺服器重導回來並附上 `?code=abc123` 後，用戶端在 `POST /oauth/token` 交換 token 時必須同時提交 `code` **以及原始的 `code_verifier`**。
   - 即使本機惡意程式或瀏覽器外掛攔截了重導網址上的 `code=abc123`，也無法從 SHA-256 雜湊反推 `code_verifier`，換取 token 必然失敗。
2. **短效 Access Token + Refresh Token Rotation（輪換與重放偵測）：**
   將 access token 壽命壓短至 5–15 分鐘。每次 refresh 都簽發全新的 refresh token 並把舊的標記為已使用。一旦伺服器偵測到已用過的 refresh token 再次出現——這代表攻擊者偷走並重放了它——**立刻撤銷整個 token 家族**，同時切斷攻擊者與遭竊裝置。
3. **精確比對 `redirect_uri`：**
   逐位元組比對請求中的 `redirect_uri` 與註冊白名單。萬用字元或前綴比對（例如 `https://partner.example/*`）會讓攻擊者串接合作夥伴網站的開放重導漏洞，直接把授權碼導到自己伺服器。
4. **絕不在網址查詢字串傳遞 Token：**
   只接受 `Authorization: Bearer <token>` 標頭，避免 token 漏進 proxy 日誌、瀏覽器歷史與 `Referer` 標頭。

## 三種憑證類型比較

| 呼叫者 | 建議憑證 | 資料庫儲存方式 | 壽命與撤銷策略 |
| --- | --- | --- | --- |
| 瀏覽器登入使用者 | 經由 BFF 核發的 `HttpOnly`、`SameSite=Lax` 不透明 session cookie | SHA-256 雜湊 + 閒置與絕對過期時間 | 短閒置逾時；可依裝置個別撤銷 |
| 使用者自己的 CLI／CI 流程 | 帶前綴與 scope 的 API key（`app_live_...`），走 `Authorization: Bearer` | `key_prefix` + SHA-256 `key_hash` + `scopes` | 選填有效期限；單把即時撤銷 |
| 第三方應用／遠端 MCP 用戶端 | OAuth 2.1 Authorization Code + PKCE（`S256`） | 雜湊儲存的 refresh token 家族 + 短效 access token（**JWT（JSON Web Token）** 或不透明 token） | 5–15 分鐘 access token；輪換加上重放即整組撤銷 |

## 在 CI 裡驗證憑證邊界

在 CI 的 API 測試套件裡固化四條斷言，防止憑證防線退化：

1. **明文只現身一次：** 建立 API key，確認建立回應包含 `app_live_...`，接著呼叫 `GET /v1/api-keys`，斷言回應只含 `id`、`key_prefix`、`scopes` 與 `last_used_at`，絕不出現明文或雜湊。
2. **Scope 與撤銷即時生效：** 用僅有 `projects:read` 的 key 呼叫 `POST /v1/invoices`，斷言回 `403`；撤銷一把有效 key 後立刻重試，斷言回 `401`。
3. **強制 PKCE：** 拿合法授權碼呼叫 `POST /oauth/token`，但省略或帶入錯誤的 `code_verifier`，斷言回 `400 invalid_grant`。
4. **Refresh Token 重放偵測：** 重送一支已輪換過的舊 refresh token，斷言伺服器回 `400 invalid_grant` 並讓該家族中所有有效 token 一併失效。

> [!PRINCIPLE] 核心原則
> 依呼叫者選對憑證。把瀏覽器 session、機器用 API key 與委派存取的 OAuth 2.1 token 徹底分流——具備掃描前綴、靜態僅存雜湊、最小 scope、短效或可單獨撤銷，並用 CI 測試鎖定邊界。
