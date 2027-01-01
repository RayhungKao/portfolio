---
title: "邊緣安全層：WAF、源站密鑰、HSTS 與零入站通道"
---

**你會學到：** 就算套了 CDN，攻擊者還是怎麼查出你的源站 IP、如何用零入站通道與防火牆白名單封死源站直連、如何用 `crypto.timingSafeEqual` 驗證邊緣注入的 origin secret 並無停機輪替、為什麼必須開啟 TLS Full（Strict）與 Managed WAF，以及怎麼漸進部署 HSTS 才不會踩進 `preload` 陷阱。

在[邊緣層：CDN 與反向代理](/blog/edge-layer)裡，我們談過 **CDN（Content Delivery Network，內容傳遞網路）** 如何在流量打到主機前吸收洪峰與快取靜態資源。這篇聚焦在同一個邊界的安全控制：確保來自網際網路的每一個請求都必須經過邊緣防線，絕不能繞過。

## 1. 源站 IP 是怎麼外洩的（就算前面套了 CDN）

把 **VPS（Virtual Private Server，虛擬私有伺服器）** 或負載平衡器藏在 Cloudflare 或 CloudFront 後面，只要源站仍監聽公開 IP，就很容易產生虛假的安全感。攻擊者常透過四個被動管道反查出源站 IP：

- **歷史 DNS（Domain Name System）紀錄：** SecurityTrails 這類服務會長期保存網域啟用 CDN 代理前曾經指向過的 `A` 紀錄。
- **憑證透明度（CT，Certificate Transparency）日誌：** 每一張公開信任的 **TLS（Transport Layer Security）** 憑證都會公開寫入不可竄改的 CT 日誌。只要某個被遺忘的測試子網域（`origin.example.com` 或 `staging.example.com`）共用同一台主機 IP，源站位址就會直接曝光。
- **對外流量洩漏：** 應用程式伺服器直接寄發系統信件、送出 webhook 或觸發 SSRF 回呼時，對外出口 IP 會留在郵件標頭或對方日誌裡。
- **全網掃描器：** Shodan 與 Censys 會掃描整個 IPv4 的 443 port，把所有 TLS 憑證符合 `*.example.com` 的伺服器直接建檔。

一旦攻擊者拿到源站 IP，只要一行指令——`curl -H "Host: app.example.com" https://203.0.113.42/api/auth/login`——就能完全繞過你的 **WAF（Web Application Firewall，網頁應用程式防火牆）**、DDoS 防護與邊緣速率限制。

## 2. 關掉入站 Port：防火牆白名單 vs 零入站通道

要徹底杜絕直連源站，有兩種經過實戰驗證的做法：

1. **私有 VPC 搭配防火牆白名單：** 把應用程式放進私有 **VPC（Virtual Private Cloud）** 子網路，放在 **ALB（Application Load Balancer，應用程式負載平衡器）** 後面，並在安全群組設定 443 port *只接受* CDN 公布的 IP 網段（同時自動化同步網段更新）。
2. **純對外加密通道（Outbound-only tunnel）：** 在源站跑一個通道程式（如 `cloudflared` 或 AWS PrivateLink／VPC Lattice），由源站主動對邊緣建立加密連線，並把主機防火牆上的**所有入站 HTTP／HTTPS port（80 與 443）徹底關掉**，讓源站 IP 對外完全零暴露。

![在 Cloudflare Edge 與純對外加密通道後方的零入站源站](diagram:edge-zero-inbound-tunnel)

**維運權衡：** 對外通道免去了公開 IP 暴露與防火牆白名單漂移的煩惱，非常適合單台 VPS 或跨雲架構。代價是通道程式本身成為可用性路徑的一環——請在不同實例或可用區至少跑兩份備援通道副本，避免單一程序重啟掉流量，並把通道健康狀態納入監控。

## 3. 用 `crypto.timingSafeEqual` 驗證 Origin Secret

就算套了防火牆白名單或通道，仍建議加上第二道驗證，防止路由設錯或同 CDN 跨租戶繞過（別家客戶在同一 CDN 建立指向你源站 IP 的 zone）：讓邊緣（例如 Cloudflare Transform Rule 或 CloudFront Custom Origin Header）在每個轉發請求自動注入共享密鑰 header（`x-origin-secret`），API 端缺少或不符就立刻拒絕。

絕不要用 `===` 或 `!==` 比對密鑰——一般字串比對會在第一個不符的字元就提前中斷，可能透過回應時間差洩漏密鑰長度或前綴：

```ts
// 壞例子：非固定時間比對，且遇到缺漏或陣列型 header 行為不可靠
app.use((req, res, next) => {
  if (req.headers['x-origin-secret'] !== process.env.ORIGIN_SECRET) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  next();
});
```

正確做法是把兩邊都先雜湊成固定 32 位元組再用 `crypto.timingSafeEqual` 比對，同時支援「目前密鑰」與「下一把密鑰」以達成零停機輪替：

```ts
import crypto from 'node:crypto';
import type { Request, Response, NextFunction } from 'express';

function constantTimeEquals(provided: string, expected: string): boolean {
  // 先雜湊成固定 32 bytes，確保 timingSafeEqual 連長度都不會洩漏
  const a = crypto.createHash('sha256').update(provided).digest();
  const b = crypto.createHash('sha256').update(expected).digest();
  return crypto.timingSafeEqual(a, b);
}

const VALID_SECRETS = [
  process.env.ORIGIN_SECRET_CURRENT,
  process.env.ORIGIN_SECRET_NEXT,
].filter((s): s is string => Boolean(s));

export function verifyOriginSecret(req: Request, res: Response, next: NextFunction) {
  const header = req.headers['x-origin-secret'];
  const provided = typeof header === 'string' ? header : '';

  if (!provided || !VALID_SECRETS.some((secret) => constantTimeEquals(provided, secret))) {
    return res.status(403).json({ error: 'Direct origin access denied' });
  }
  return next();
}
```

測試環境與正式環境務必使用不同的 origin secret，並在日誌收集管線中過濾掉 `x-origin-secret`，避免密鑰外洩進觀測系統。

## 4. TLS Full（Strict）、Managed WAF 與精準速率限制

邊緣本身的配置同樣有三個核心柱子：

- **一律使用 TLS Full（Strict），絕不用 Flexible：** CDN 的「Flexible」模式在邊緣終止 HTTPS 後，用**明文 HTTP** 連回源站，讓憑證與 session cookie 在回源路途中裸奔。務必啟用 **Full（Strict）** 搭配有效源站憑證（或開啟 **mTLS（Mutual TLS，雙向 TLS）** 如 Authenticated Origin Pulls，由源站以加密方式驗證 CDN 的用戶端憑證）。
- **開啟 Managed WAF 規則集：** 啟用 CDN 託管的 WAF（例如 OWASP Core Rule Set 與針對最新 **CVE（Common Vulnerabilities and Exposures）** 的虛擬修補），在自動化 **SQLi（SQL Injection）** 探測、路徑穿越掃描與漏洞機器人消耗源站 CPU 前直接丟棄。
- **精準的邊緣速率限制：** 在廣泛 WAF 之外，針對高成本或撞庫高風險端點（如 `/api/auth/*`、`/api/billing/*` 與重設密碼）加上嚴格的 per-IP 與 per-account 限流（見[速率限制與濫用控制](/blog/rate-limiting-and-abuse-control)）。

**維運權衡：** 過於激進的 WAF 規則偶爾會誤擋合法的 SaaS 請求（例如客戶在 webhook 說明欄打了幾個看似 SQL 的關鍵字）。新規則上線前，先開 `Log`／`Simulate` 模式觀察 24–48 小時，確認沒有誤報後再切到 `Block`。

## 5. HSTS 與 `preload` 陷阱

**HSTS（HTTP Strict Transport Security）** 指示瀏覽器未來造訪你的網域時一律拒絕明文 HTTP，防範公共 Wi-Fi 上的 **MITM（Man-in-the-Middle，中間人）** SSL 降級攻擊：

```http
Strict-Transport-Security: max-age=31536000
```

請循序漸進啟用 HSTS，切忌從網路文章直接照抄最激進的設定：

1. 先在主機名加上短效 `max-age=300`（5 分鐘），確認所有重導向與憑證鏈在 HTTPS 下完全正常。
2. 確認穩定後再拉長到 `max-age=31536000`（一年）。
3. **小心 `includeSubDomains; preload` 陷阱：** 一旦提交到瀏覽器 HSTS preload 清單（`hstspreload.org`），Chrome、Firefox 與 Safari 會把你的主網域**連同所有子網域**寫死成強制 HTTPS。只要團隊底下有任何舊行銷微網站、內部工具（`metrics.example.com`）或本機 HTTP 開發別名沒有有效 TLS，瀏覽器會直接鎖死且無法略過——而申請從 preload 清單移除往往需要數個月。除非你完全掌控並強制全網域樹走 HTTPS，否則別貿然加上 `preload`。

## CI 自動化驗證

在 **CI（Continuous Integration，持續整合）** 與部署後煙霧測試（smoke test）中自動驗證邊緣與源站契約：

- 單元測試 `verifyOriginSecret`，斷言缺少 header、空字串、陣列 header 與錯誤密鑰都回傳 `403`，而 `ORIGIN_SECRET_CURRENT` 與 `ORIGIN_SECRET_NEXT` 皆能通過。
- 部署後自動對測試與正式環境檢查 `https://app.example.com` 是否回傳 `Strict-Transport-Security`（`max-age >= 31536000`），且 HTTP 80 port 乾淨重導向到 HTTPS（`301`／`308`）。
- 定期從 VPC 外部掃描源站 IP，確認 80 與 443 port 保持關閉，或對沒有邊緣密鑰的請求一律拒絕。

> [!PRINCIPLE] 核心原則
> 只有在攻擊者繞不過去的情況下，邊緣安全才算數。用零入站通道或嚴格 VPC 白名單關掉公開 HTTP port、在 API 端以固定時間比對驗證邊緣注入的 origin secret、強制 TLS Full（Strict）與 Managed WAF，並謹慎漸進部署 HSTS，別盲目踩進 `preload` 陷阱。
