---
title: "Webhook 安全：簽章驗證、時間戳防重放與冪等處理"
---

**你會學到：** 為什麼公開的 webhook 端點是偽造請求的首要目標、如何對原始位元組正確驗證 HMAC 與 RSA 簽章（避開「先 parse JSON 再驗證」的經典地雷）、時間戳容忍視窗如何擋住重放攻擊、如何在單一資料庫交易中同時處理重複投遞與亂序事件、怎麼用 IETF `Idempotency-Key` 保護用戶端寫入，以及 CI 裡應該驗證哪些情境。

Webhook 是一種「反向 API 呼叫」：當外部事件發生（帳單付款成功、訂閱取消、信件退信），第三方供應商（如 Stripe、GitHub 或 **AWS SNS（Amazon Web Services Simple Notification Service）**）會直接送一筆 HTTP `POST` 到你的伺服器。由於外部供應商不會帶上使用者的瀏覽器 session cookie，你的 webhook 路由（`POST /v1/webhooks/billing`）在 session 層本來就是公開未認證的（見 [SaaS 威脅地圖](/blog/where-attacks-happen) 威脅 #7）。

**攻擊對象與目標：** 你的帳務狀態、租戶方案權限與內部背景佇列。只要少了嚴格的密碼學驗簽與防重放機制，任何找到 webhook 網址的攻擊者都能：

1. **偽造事件：** 直接 `curl -X POST https://api.example.com/v1/webhooks/billing -d '{"type":"invoice.paid","tenant_id":"ten_evil"}'`，免費把自己的帳號升級成企業版。
2. **重放合法事件：** 攔截一筆真正帶簽章的 webhook 並重送 20 次，觸發重複加值或重複寄信。
3. **利用亂序投遞：** 當網路重試讓較舊的 `subscription.active` 晚於 `subscription.canceled` 抵達時，沒有時序保護的處理器就會覆蓋取消狀態，讓已退訂的帳號繼續白用。

## 每個 Webhook 處理器必跑的四道檢查

### 1. 源站閘門（縱深防禦）
把 webhook 放在獨立的 API 網域（`api.example.com/v1/webhooks/...`）並置於 CDN 與 WAF 後方，搭配邊緣注入的源站密鑰標頭（`x-origin-secret`），防止掃描器繞過邊緣限流直接打到你的源站 IP（見[邊緣安全層](/blog/edge-security-layer)）。

### 2. 對原始位元組驗證密碼學簽章
對於 **HMAC（Hash-based Message Authentication Code，雜湊訊息鑑別碼）** 類型的 webhook（Stripe、GitHub、Slack），供應商是用共享密鑰對 HTTP body 的**原始位元組序列**簽章。線上最常見的踩坑，是全域先掛了 `express.json()` 解析 JSON，驗簽時再 `JSON.stringify(req.body)` 拼回去：

```ts
// 壞例子：JSON.parse -> JSON.stringify 會改變空白、鍵值順序與 Unicode 跳脫。
// 合法 webhook 驗簽一直失敗，結果開發團隊乾脆把驗簽關掉！
app.use(express.json());
app.post('/v1/webhooks/billing', (req, res) => {
  const sig = crypto
    .createHmac('sha256', WEBHOOK_SECRET)
    .update(JSON.stringify(req.body))
    .digest('hex');
  if (sig !== req.headers['x-webhook-signature']) return res.status(401).end(); // 且有時間側信道風險！
});
```

務必在 webhook 路由讀取**未解析的原始 `Buffer`**，把簽章時間戳一併納入 HMAC 輸入（`${timestamp}.${rawBody}`），並以 `crypto.timingSafeEqual` 做固定時間比對，杜絕時間側信道推測簽章：

```ts
// 正確寫法：原始 Buffer + 時間戳容忍視窗 + 固定時間 HMAC 比對
import crypto from 'node:crypto';

const MAX_SKEW_SECONDS = 300; // 5 分鐘防重放視窗

app.post(
  '/v1/webhooks/billing',
  express.raw({ type: 'application/json', limit: '256kb' }),
  async (req, res) => {
    const header = req.header('x-webhook-signature') ?? '';
    const parts = Object.fromEntries(header.split(',').map((kv) => kv.split('=')));
    const timestamp = Number(parts.t);
    const receivedHex = parts.v1 ?? '';

    // 檢查 3：時間戳容忍視窗（防重放）
    const nowSec = Math.floor(Date.now() / 1000);
    if (!Number.isFinite(timestamp) || Math.abs(nowSec - timestamp) > MAX_SKEW_SECONDS) {
      return res.status(400).json({ error: 'Stale or invalid webhook timestamp' });
    }

    // 檢查 2：針對 `${timestamp}.${rawBody}` 計算原始位元組 HMAC
    const rawBody = req.body as Buffer;
    const expected = crypto
      .createHmac('sha256', WEBHOOK_SECRET)
      .update(`${timestamp}.`)
      .update(rawBody)
      .digest();
    const received = Buffer.from(receivedHex, 'hex');

    if (received.length !== expected.length || !crypto.timingSafeEqual(expected, received)) {
      return res.status(401).json({ error: 'Invalid webhook signature' });
    }

    await handleVerifiedEvent(JSON.parse(rawBody.toString('utf8')));
    return res.status(200).json({ received: true });
  },
);
```

若是**憑證型 webhook**（如 AWS SNS），在信任內容前必須驗證三件事：(a) `SigningCertURL` 使用 `https:` 且完全符合供應商官方主機白名單（防止 **SSRF（Server-Side Request Forgery，伺服器端請求偽造）**——見[防範 SSRF](/blog/preventing-ssrf)）、(b) `TopicArn` 與預期主題完全相符、(c) 使用下載的憑證驗證 **RSA（Rivest-Shamir-Adleman）** 簽章。

### 3. 時間戳容忍視窗（防重放）
因為供應商簽的是 `${timestamp}.${rawBody}`，攻擊者無法竄改時間戳而不破壞 HMAC。拒收超過 5 分鐘（300 秒）的請求能大幅壓縮重放視窗；再搭配事件去重，就能把重放攻擊徹底封死。

### 4. 冪等去重與亂序保護
Webhook 供應商只保證**至少送達一次（at-least-once）**，不保證*剛好一次*也不保證*嚴格照順序*。在更新商業狀態的**同一筆 PostgreSQL 交易**內同時處理去重與時序檢查：

```sql
-- 1. 以 (provider, event_id) 原子去重
INSERT INTO webhook_events (provider, event_id, event_created_at, received_at)
VALUES ($1, $2, $3, now())
ON CONFLICT (provider, event_id) DO NOTHING
RETURNING event_id;

-- 2. 用供應商事件時間戳防止舊事件覆蓋新狀態
UPDATE tenant_subscriptions
SET status = $4, last_event_at = $3
WHERE tenant_id = $5
  AND (last_event_at IS NULL OR last_event_at < $3);
```

如果第一步沒有回傳任何列，代表這筆事件已經處理過——立刻提交並回傳 `200 OK` 讓供應商停止重試。如果第二步因為已有更新的事件而更新 0 列，就能安全保留最新狀態，不會把取消的訂閱改回啟用。

## 快速回應、非同步處理與定期對帳

多數供應商在 5–30 秒內沒收到 `2xx` 就會判定逾時並啟動指數重試。同步處理器務必精簡：驗簽、把事件寫入資料庫（重度工作如產生 PDF 或寄信丟進背景 worker），接著立刻回 `200 OK`。

由於長時間停機或密鑰輪換失誤仍可能漏接 webhook，請搭配一支**排程對帳任務**（例如每小時一次）主動呼叫供應商 API 拉取近期變動的訂閱與帳單。Webhook 負責即時通知，對帳任務保證最終一致性。

## 用 `Idempotency-Key` 保護一般用戶端寫入

相同的去重觀念也適用於用戶端發起的寫入（如 `POST /v1/projects` 或 `POST /v1/invoices`），防止行動網路在伺服器已寫入、但用戶端尚未收到 `201 Created` 時重試造成重複建單。依照 **IETF `Idempotency-Key` HTTP Header Field 草案**：

- 接受用戶端帶來的 UUID 標頭 `Idempotency-Key`，將 `(tenant_id, idempotency_key, request_hash, status, response_body)` 保留 24 小時。
- **完全相同重試（同 key + 同 payload 雜湊）：** 直接回傳先前存好的原始回應，不再重複建立資料。
- **內容不一致（同 key + 不同 payload 雜湊）：** 回傳 `422 Unprocessable Entity`，防止寫錯的用戶端拿同一把 key 亂送不同請求。
- **併發處理中重複送達：** 當第一筆請求還沒跑完時回傳 `409 Conflict`。

## 在 CI 裡驗證 Webhook 安全邊界

在 CI 針對真實 webhook 端點跑四條端對端測試：

1. **竄改內容：** 替合法 payload 簽章後改掉其中一個位元組，斷言回傳 `401 Unauthorized` 且資料庫無任何變動。
2. **過期重放：** 用 10 分鐘前的時間戳簽章，斷言遭 `400` 拒絕。
3. **重複投遞：** 把同一筆有效簽章的 `invoice.paid` 連送兩次，斷言兩次都回 `200 OK`，但租戶點數餘額只增加**一次**。
4. **亂序投遞：** 先送 `subscription.canceled`（`t = 200`），再送較舊的 `subscription.active`（`t = 100`），斷言租戶訂閱狀態仍維持 `canceled`。

> [!PRINCIPLE] 核心原則
> 絕不要因為 JSON 格式看起來很像真的就相信一筆 webhook。對原始位元組做固定時間密碼學驗簽、強制短時間戳視窗、在單一資料庫交易中完成去重與亂序保護，並定期向供應商 API 對帳。
