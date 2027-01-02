---
title: "東西向零信任：mTLS、服務身分與 Token Exchange"
---

**你會學到：** 邊界防火牆與 IP 白名單為何在叢集內失效、如何用 mutual Transport Layer Security（mTLS）搭配短效 SPIFFE/SPIRE 憑證驗證 workload、如何撰寫預設拒絕的服務間授權政策，以及何時改用 OAuth 2.0 Token Exchange（RFC 8693）防範 confused deputy 問題。

傳統網路安全採用城堡護城河模型：在邊緣放防火牆與 API Gateway、於入口驗證使用者，之後便無條件信任內網流量。在微服務叢集裡，這個假設立刻瓦解。

Kubernetes pod 網路預設扁平互通：被攻陷的縮圖 pod 可直接連線到帳務服務 `8080` 連接埠；webhook 預覽的 Server-Side Request Forgery（SSRF）漏洞就能讓外部攻擊者橫向存取內部管理介面；且 pod 頻繁重啟並更換 Internet Protocol（IP）位址，IP 防火牆規則很快過時。

**零信任（Zero trust）**改用更嚴格的原則：每條東西向連線都必須加密、收發*雙方*都經過密碼學身分驗證，並針對當次動作明確授權。

## Mutual TLS 與 SPIFFE/SPIRE Workload 身分

標準 TLS 只驗證伺服器給 client 看。**Mutual TLS（mTLS）**要求呼叫端與被呼叫端在交握時，都出示叢集內部 Certificate Authority（CA）簽發的 X.509 憑證。

靜態長效 API key 或手動輪換憑證無法在數百顆短命 pod 間擴展，外洩後更會長期有效。業界的密碼學 workload 身分標準是 **Secure Production Identity Framework for Everyone（SPIFFE）**，由 **SPIRE**（SPIFFE Runtime Environment）實作並獲 Istio 與 Linkerd 原生採用。

SPIRE 不把身分綁在 IP 位址或靜態密鑰上，而是向容器執行環境與 Kubernetes API 驗證每一顆 pod 的真實屬性，接著簽發短生命週期的 **SPIFFE Verifiable Identity Document（SVID）**——一份有效期限僅數分鐘到數小時、到期前在記憶體中自動輪換的 X.509 憑證——並在 Subject Alternative Name（SAN）裡寫入 Uniform Resource Identifier（URI）：

```text
spiffe://prod.acme.internal/ns/checkout/sa/checkout-service
       └─ trust domain ────┘ └─ namespace ─┘ └─ workload identity ─┘
```

當 `checkout-service` 向 `billing-service` 建立 mTLS 連線時，`billing-service` 不會相信任何 pod 都能偽造的 `X-Caller-Service: checkout` HTTP header，而是直接從 TLS 對端憑證取出經過密碼學驗證的 SPIFFE ID。

## 服務對服務的授權政策

只有身分驗證（「誰在呼叫？」）而沒有授權（「它能不能呼叫這個方法？」）毫無意義。每個 namespace 都應從**預設拒絕（default-deny）**起步，再以最小權限白名單結合呼叫端的 SPIFFE 身分與 Layer 7（L7）HTTP 方法與路徑（或 gRPC 方法）。

比較過於寬鬆的政策與最小權限的 Istio `AuthorizationPolicy`：

```yaml
# Bad: allows any workload in the cluster to call every endpoint on billing-service
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-billing-all
  namespace: billing
spec:
  selector:
    matchLabels:
      app: billing-service
  action: ALLOW
  rules:
    - from:
        - source:
            namespaces: ["default", "checkout", "marketing"]
```

```yaml
# Fixed: default-deny plus explicit SPIFFE principal and L7 method/path allowlist
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-all
  namespace: billing
spec: {}
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: billing-charge-allowlist
  namespace: billing
spec:
  selector:
    matchLabels:
      app: billing-service
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - "cluster.local/ns/checkout/sa/checkout-service"
      to:
        - operation:
            methods: ["POST"]
            paths: ["/v1/charges"]
```

套用修正後的政策，即使行銷縮圖服務或 `checkout` namespace 裡其他無關的 pod 被攻陷，也完全無法觸及 `/v1/charges`；就連 `checkout-service` 本身也不能對 `billing-service` 發出 `DELETE /v1/invoices/*`。另外務必注意，遷移完成後要把 mTLS 模式設為 `STRICT`（而非 `PERMISSIVE`）；留在 `PERMISSIVE` 會讓攻擊者只要改發明文 HTTP 就能繞過身分檢查。

## 終端使用者 Token 傳遞與 OAuth 2.0 Token Exchange

mTLS 證明了*哪個服務*在呼叫，但許多領域檢查還需要知道*哪位終端使用者*發起這筆請求（例如退款前確認訂單 `ord_4821` 屬於 Alice）。團隊在多跳之間傳遞使用者身分通常有兩種做法：

| 做法 | 運作方式 | 安全風險 | 維運成本 |
| --- | --- | --- | --- |
| 直接轉發原始 JWT | 服務 A 把使用者的邊緣 JSON Web Token（JWT）原封不動轉給服務 B，再轉給服務 C | **高：** 任何被攻陷的中間服務都握有權限寬廣的 token，可重放到使用者能存取的所有 API | 低（無額外 token 服務呼叫） |
| OAuth 2.0 Token Exchange（RFC 8693） | 服務 A 向 Security Token Service（STS）交換一張短效、縮權的 token，將 `aud` 限定為 `billing-service`，並在 `act` 記錄服務 A | **低：** token 綁定目標受眾、縮小權限範圍，無法在其他服務重放 | 中（多一次 STS 呼叫；可用短效記憶體快取緩解） |

到處轉發原始邊緣 JWT 會製造典型的 **confused deputy（混淆代理人）**與 token 重放風險：如果一個低權限的報表服務只是為了讀取 Alice 的顯示名稱，就拿到了她的全權限 session JWT，那麼報表服務一旦有漏洞或遭入侵，攻擊者就能拿同一張 JWT 直接呼叫 `billing-service` 執行退款或匯出發票。

改用 **OAuth 2.0 Token Exchange（RFC 8693）**後，`checkout-service` 會向內部 Security Token Service（STS）換取一張只限定單一受眾（`billing-service`）與單一權限（`charges:create`）的委派 token：

```http
POST /oauth/token HTTP/1.1
Host: sts.internal.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<incoming-end-user-jwt>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&audience=spiffe://prod.acme.internal/ns/billing/sa/billing-service
&scope=charges:create
```

STS 驗證 `checkout-service` 的 mTLS 身分（或 client assertion）與使用者的 `subject_token` 後，會簽發一張短效委派 JWT（例如 60 秒）：

```json
{
  "sub": "user_9182",
  "aud": "spiffe://prod.acme.internal/ns/billing/sa/billing-service",
  "scope": "charges:create",
  "act": {
    "sub": "spiffe://prod.acme.internal/ns/checkout/sa/checkout-service"
  },
  "exp": 1798810620
}
```

此時 `billing-service` 會獨立執行*兩項*檢查：

1. **Workload 授權：** mTLS 對端憑證必須符合 `act.sub`（`checkout-service`），且具備呼叫 `POST /v1/charges` 的權限。
2. **使用者授權：** JWT 簽章有效、`aud` 符合 `billing-service` 本身、`scope` 包含 `charges:create`，且 `sub`（`user_9182`）確實擁有目標資源。

因為交換後的 token 綁定了 `billing-service` 的受眾且 60 秒即過期，遭入侵的 `reporting-service` 無法拿去別處濫用，而 `billing-service` 也不會被騙去替未授權的呼叫端行使自身權限——徹底消除 confused deputy 問題。

> [!WARNING] 切勿信任沒有密碼學綁定的自填使用者 Header
> 在內部服務之間傳遞純文字 header（例如 `X-User-Id: user_9182`），只有在*每一條*進入該服務的路徑都強制啟用 strict mTLS，且只允許受信任的 gateway 或 BFF 連線時才勉強安全。只要未來多放行第二個內部呼叫端，該呼叫端裡的任何 bug 都可能偽造其他租戶的 `X-User-Id`。務必驗證已簽章的 token，或結合嚴格的 principal 授權政策與受眾綁定的交換 token。

## 維運取捨與故障場景

零信任引入的元件同樣需要可靠性設計：

- **Control plane 與 CA 故障。** 若 SPIRE 或 `istiod` 斷線，既有 pod 在 SVID 到期前仍可通訊。將 SVID 效期設得足以撐過事故修復（例如 1–4 小時，而非 5 分鐘），並在憑證輪換失敗大於零時立刻告警。
- **STS 延遲與可用性。** 每次請求都打 STS 會增加延遲與關鍵相依。可依 `(user_sub, target_audience, scope)` 短暫快取交換後的 token，或只在信任邊界（如帳務、身分、租戶管理前）進行交換，不必在每一跳唯讀查詢都交換。
- **時鐘偏移（Clock skew）。** 節點時鐘漂移會讓短效 X.509 憑證與 60 秒 JWT 驗證失敗。每台節點都應監控 Network Time Protocol（NTP）同步，並在驗證端保留 5–10 秒的容許誤差。

這層東西向身分如何融入整體流量架構，請見[API Gateway、Backend-for-Frontend 與 Service Mesh](/blog/api-gateway-bff-and-service-mesh)，並在[以 OpenTelemetry 與分散式追蹤建立可觀測性](/blog/distributed-observability-otel-and-tracing)稽核追蹤中的 `sub` 與 `act` 身分。

## 在 CI 中驗證零信任政策

團隊常在處理事故時暫開 `PERMISSIVE` 或萬用字元白名單卻忘記移除，讓政策悄悄腐化。在 Continuous Integration（CI）強制執行零信任不變量：

```bash
# Reject PeerAuthentication in PERMISSIVE mode and any AuthorizationPolicy with wildcard principals
conftest test infra/mesh/security/*.yaml --policy policy/zero_trust/
```

搭配測試叢集（或 CI 中的臨時 kind 叢集）整合測試：啟動未授權測試 pod，分別以明文 HTTP 與錯誤 namespace 的 mTLS 憑證呼叫 `billing-service` 的 `POST /v1/charges`，斷言兩者皆回傳 `403 Forbidden` 或在 TLS 交握遭拒。

> [!PRINCIPLE] 核心原則
> 假設叢集內部網路本身不可信。用短生命週期的 mTLS SPIFFE 身分驗證每一個 workload，以預設拒絕與最小權限鎖定服務授權，並用受眾綁定的 OAuth 2.0 Token Exchange 取代寬權限終端使用者 JWT 轉發，讓任何被攻陷的服務都無法充當 confused deputy。
