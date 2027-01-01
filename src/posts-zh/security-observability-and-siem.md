---
title: "安全可觀測性：Grafana 抓得到什麼、漏掉什麼，以及 SIEM 從哪裡接手"
---

**你會學到：** 現有的應用可觀測性堆疊（Prometheus、Loki、Grafana）已經能偵測哪些攻擊、上線第一天就能接好的具體告警查詢語法、應用監控的四大盲點以及 SIEM（Security Information and Event Management，安全資訊與事件管理）從哪裡接手，還有如何做好日誌遮罩避免監控系統變成二次外洩源。

當一個 SaaS 應用已經把結構化 log 與指標送到可觀測性堆疊（例如透過 OpenTelemetry 或 Grafana Alloy 寫入 Prometheus 與 Loki，並在 Grafana 視覺化）時，團隊很快會問一個務實的問題：*這套系統可以直接兼任我們的安全監控嗎？*

誠實的答案是：**可以，對小團隊初期大約涵蓋 60–70% 的需求——但它不是完整的安全偵測與回應平台。** 應用可觀測性原本設計來回答*「為什麼結帳變慢？」*或*「哪個 pod 在噴 `500`？」*；而安全監控必須回答更棘手的問題：*「在 API 全都回傳 `200 OK` 的情況下，有沒有攻擊者正悄悄掃描邊界、在使用者瀏覽器裡執行腳本，或偷偷拉高雲端權限？」*

## 應用可觀測性已經抓得到哪些攻擊

只要 API 會輸出結構化 JSON log 並記錄基本 HTTP 指標，上線第一天不需要額外採購廠商，就能靠五種高訊噪比訊號抓出大量常見攻擊：

1. **`401`、`403`、`404` 比率暴增：** `/api/auth/login` 突然湧入大量 `401 Unauthorized`，代表撞庫（credential stuffing）或暴力破解登入。單一已登入 `tenant_id` 在短時間內對連續的專案 ID 觸發大量 `403 Forbidden` 或 `404 Not Found`，則是典型的 IDOR（Insecure Direct Object Reference，不安全直接物件參考）掃描特徵。
2. **速率限制觸發（`429 Too Many Requests`）：** 持續出現 `429` 通常指向爬蟲、自動化濫用迴圈，或針對高成本端點（PDF 轉檔、圖片處理、Large Language Model (LLM) 生成）的荷包耗盡攻擊（denial-of-wallet）。
3. **邊界拒絕事件（boundary rejection）：** 在你的[邊緣安全層](/blog/edge-security-layer)、Backend-for-Frontend（BFF）與 API 的每一道安全邊界，都應輸出一致的結構化事件（例如 `event="boundary_rejected"`），搭配低基數（low-cardinality）的 `reason` 標籤：`invalid_origin_secret`、`invalid_webhook_signature`、`csrf_cross_site` 或 `ssrf_blocked_cidr`。
4. **完整性不符告警（integrity mismatch）：** 當應用從物件儲存讀取檔案並驗證 SHA-256 校驗碼（見[資料庫層級完整性](/blog/database-level-integrity)）時，哪怕只有*一筆* `integrity_mismatch` 事件，都是必須立刻叫人的異常——代表儲存損毀或遭未授權竄改。
5. **第三方服務濫用異常：** 交易型 Email 的退信率（bounce）或客訴率突然飆高、對外 webhook 失敗率異常，往往比使用者回報更早出現，代表攻擊者正把你的重設密碼或邀請功能當成垃圾信跳板。

### 上線第一天就能用的具體告警查詢

好的安全告警要夠精準，避免告警疲勞，同時能在幾分鐘內抓到持續試探：

```promql
# Prometheus (PromQL)：偵測撞庫或認證端點暴力破解
# 當認證路由的 401/403 回應在 5 分鐘內超過每分鐘 20 次時觸發
sum by (route, status) (
  rate(http_requests_total{route=~"/api/auth/.*", status=~"401|403"}[5m])
) * 60 > 20
```

```logql
# Loki (LogQL)：偵測重複的安全邊界拒絕事件
# 一次涵蓋偽造 webhook、CSRF 攔截、繞過來源驗證與 SSRF 探測
sum by (reason) (
  count_over_time(
    {service="api"} | json | event="boundary_rejected" [5m]
  )
) > 10
```

每一條告警都應附上簡短的 runbook 連結，寫明這個訊號代表什麼、如何區分是程式 bug 還是真實攻擊，以及第一步該採取哪個圍堵動作。

## Grafana 類可觀測性的四大盲點

就算 PromQL 與 LogQL 寫得再精準，應用可觀測性堆疊仍有四個結構性盲點：

| 盲點 | 為什麼應用監控會漏掉 | 如何補齊缺口 |
| --- | --- | --- |
| **1. 它只觀測，不攔截** | 指標每 15–60 秒抓一次、告警評估視窗常設 1–5 分鐘；等 Slack 響起來，自動化腳本早就打了幾千次請求。 | 在前端與入口架好 [WAF（Web Application Firewall）、速率限制與 Strict CSP](/blog/edge-security-layer)，在毫秒內完成即時攔截。 |
| **2. 瀏覽器端攻擊** | 當 Strict CSP（Content Security Policy，內容安全政策）擋掉被注入的 `<script>` 時，瀏覽器會在本地靜默中止執行——後端 API 根本收不到請求，也不會寫半行 log。 | 設定 CSP 違規回報（`Reporting-Endpoints` / `report-to`）並搭配前端錯誤追蹤工具（例如 Sentry，且務必濾除個資）。 |
| **3. 主機、容器與雲端執行期入侵** | 若攻擊者透過套件漏洞拿到 reverse shell，在容器裡跑 `curl \| sh` 或挖礦程式，你的 Node.js HTTP log 會完全安靜無聲。 | 加入主機與容器執行期安全（例如監控 Linux syscall 的 Falco 或 AWS GuardDuty）與雲端控制平面稽核日誌。 |
| **4. 長期不可竄改稽核與跨來源關聯** | 應用 log 通常只留 14–30 天，且握有管理員權限的人可以修改或刪除；應用 log 也無法把「雲端 IAM 金鑰新增」與「資料庫大量匯出」關聯起來。 | 將 CDN WAF log、雲端稽核日誌（如 AWS CloudTrail）、資料庫稽核日誌與應用 log 串流進具備 **WORM（Write-Once-Read-Many，單寫多讀）** 不可變儲存的 **SIEM**。 |

### 為什麼 WORM 稽核日誌如此關鍵

攻擊者一旦取得管理員帳號或 CI 部署角色權限，第一件事往往是抹除足跡。一般日誌索引不是保留期太短，就是允許被修改刪除。**WORM（Write-Once-Read-Many，單寫多讀）** 儲存機制——例如 Amazon S3 Object Lock 的合規模式（compliance mode）或 Google Cloud Storage 的 bucket 保留鎖——能確保在保留期限屆滿前（依 SOC 2、ISO 27001 或 PCI-DSS 規範通常為 1–7 年），**任何人（包含雲端 root 帳號）都無法刪除或竄改已歸檔的稽核日誌**。

## SIEM 從哪裡接手：精實 SaaS 與受監管企業對照

**SIEM（Security Information and Event Management）** 平台做了兩件一般可觀測性工具不做的事：把跨層級的安全遙測資料（邊緣 CDN、身分提供者、雲端 IAM（Identity and Access Management）、資料庫、端點與應用）正規化成統一格式，並執行跨來源關聯規則（例如*「同一個 IP 先觸發 WAF 封鎖、從新國家登入管理員帳號，又在 10 分鐘內匯出 50,000 筆資料」*）。

團隊不需要第一天就買昂貴的企業級 SIEM，但要清楚每個階段該具備哪些能力：

| 能力 | 精實／早期 SaaS 標準 | 大型／受監管企業標準 |
| --- | --- | --- |
| **應用指標與結構化日誌** | Prometheus + Loki + Grafana 搭配安全告警規則 | 完整可觀測性平台 + 專職安全營運團隊 |
| **邊緣攻擊遙測** | CDN Security Events 儀表板（如 Cloudflare WAF 事件） | 持續串流匯入 SIEM |
| **瀏覽器 CSP 與崩潰遙測** | CSP `report-to` 端點 + Sentry（已遮罩個資） | 整合 SOAR（Security Orchestration, Automation, and Response）自動分流 |
| **雲端與 IAM 活動** | 開啟 CloudTrail；針對 root 登入、IAM 政策變更與新存取金鑰告警 | 集中式 CloudTrail + VPC（Virtual Private Cloud）Flow Logs + Security Hub |
| **威脅偵測與保留期** | 手動告警劇本 + 90 天 S3/R2 歸檔 | **SIEM**（Datadog Cloud SIEM、Microsoft Sentinel、Splunk）+ 多年期 WORM 歸檔 |

## 日誌遮罩陷阱：別讓監控變成二次外洩

日誌是最容易不小心外洩機密與 PII（Personally Identifiable Information，個人識別資訊）的地方。工程師除錯時常順手把整包 `req` 或 `err` 丟進 logger，結果把 `Cookie`、`Authorization: Bearer ...` token、API key、重設密碼連結與客戶 Email 全部明文送進第三方日誌平台——只要任何一個監控系統帳號遭竊，攻擊者就能一次收割所有登入憑證。

```ts
// 壞例子：把 Cookie、Authorization 標頭與原始密碼/token 全部寫進日誌
logger.warn({ req, body: req.body }, 'auth failed');

// 正確寫法：只記錄不透明 ID、低基數原因，並設定明確的遮罩路徑
const logger = pino({
  redact: {
    paths: [
      'req.headers.authorization',
      'req.headers.cookie',
      'req.headers["x-api-key"]',
      '*.password',
      '*.token',
      '*.secret',
    ],
    censor: '[REDACTED]',
  },
});

logger.warn(
  {
    event: 'boundary_rejected',
    reason: 'invalid_session',
    request_id: req.id,
    tenant_id: req.auth?.tenantId ?? null,
    route: req.routePath,
    status: 401,
  },
  'Rejected unauthenticated request',
);
```

對所有日誌去處（Loki、Sentry、Datadog 或 SIEM）一律遵守同一條鐵律：**只記錄 ID、事件類型、狀態碼、截斷後的雜湊與 `request_id` 關聯鍵——絕不記錄原始憑證、session cookie、token 或不必要的個人資料。** 這樣既能完整重建攻擊時間軸，也不會把可觀測性系統變成高價值攻擊目標。

> [!PRINCIPLE] 核心原則
> 可觀測性告訴你應用內部*發生了*異常。請把它與邊緣即時攔截、瀏覽器 CSP 違規回報、雲端 IAM 稽核日誌、嚴格的日誌遮罩搭配使用；隨規模與合規需求成長，再補上具備 WORM 不可變歸檔的 SIEM。
