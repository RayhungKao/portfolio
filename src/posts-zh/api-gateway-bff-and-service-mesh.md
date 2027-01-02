---
title: "API Gateway、Backend-for-Frontend 與 Service Mesh"
---

**你會學到：** 南北向與東西向流量的邊界、Application Programming Interface（API）Gateway 和 Backend-for-Frontend（BFF）的分工、哪些邏輯該放在 gateway 而哪些不該、Service Mesh 如何拆分 data plane 與 control plane（Envoy sidecar 對比 ambient mesh），以及什麼時候才值得付出 mesh 的延遲與維運成本。

當系統成長到超過幾個服務之後，外部 client 不該知道內部主機名稱、連接埠，或單一畫面背後是由哪十個後端服務拼湊出來的。與此同時，內部服務彼此溝通時也需要一致的路由、加密、重試與遙測能力，不可能讓每個團隊用四種不同語言各自重寫一套網路層。

這其實是兩個截然不同的流量平面：**南北向流量（north-south traffic）**是從外部 client（瀏覽器、行動 App、第三方 webhook）進入平台的流量，而**東西向流量（east-west traffic）**則是微服務之間在叢集內部的互動。把兩者混為一談，或把商業邏輯塞進邊緣 proxy，會製造出拖垮所有團隊的脆弱瓶頸。

```text
Internet ──► [API Gateway] ──► [Web BFF / Mobile BFF] ──► Service Mesh (East-West)
             (North-South:     (Client aggregation &      (mTLS, L7 load balancing,
              TLS, authN,       payload shaping)           telemetry, retries)
              rate limits)
```

## 南北向入口：API Gateway 與 BFF 的分工

**API Gateway**（例如 Envoy Gateway、Kong、NGINX 或 AWS API Gateway）是所有外部流量的共同大門。它負責終止 Transport Layer Security（TLS）、執行邊緣限流、驗證 JSON Web Token（JWT）或 API key、串接 Web Application Firewall（WAF），並依主機名與路徑把請求導向內部上游服務。

**Backend-for-Frontend（BFF）**位在 API Gateway 後方，專門服務單一類型的 client——例如給瀏覽器用的 `web-bff`、給 iOS/Android 用的 `mobile-bff`，以及給外部合作夥伴用的 `partner-api`。行動端首頁在延遲較高的行動網路上，需要把三個服務（`profile`、`orders`、`notifications`）聚合成一包精簡 payload；而網頁管理後台則需要完整表格、CSV 匯出與 cookie session。

| 關注點 | API Gateway | Backend-for-Frontend（BFF） | 領域微服務 |
| --- | --- | --- | --- |
| 負責範圍 | 全平台所有外部流量 | 單一 client 體驗（Web、Mobile、Partner） | 單一限界上下文（帳務、庫存、訂單） |
| 核心職責 | TLS、路由、限流、token 驗證 | 扇出聚合、payload 塑形、client 認證流程 | 商業規則、不變量、持久化狀態 |
| 負責團隊 | 平台／基礎設施團隊 | 前端／client 產品團隊 | 領域後端團隊 |
| 常見技術 | Envoy、Kong、NGINX、託管雲端 gateway | Node.js/TypeScript、Go、GraphQL federation | 由各領域團隊自行選擇語言 |
| 發布節奏 | 低頻率、高嚴謹度的設定變更 | 跟著 client App 節奏發布 | 獨立的領域服務發布排程 |

把 API Gateway 和 BFF 拆開，能避免一種常見的組織失靈：平台團隊不再因為每個行動畫面調整而排滿工單，前端團隊也不必和第三方 API 使用者搶同一組共用 REST endpoint。

## 哪些東西該放進 Gateway，哪些不該

把系統變成「分散式單體」最快的方法，就是把 API Gateway 養成充滿自訂外掛、定價規則與資料庫查詢的 Enterprise Service Bus（ESB）。寫在 gateway 裡的每一行商業邏輯都卡在*全站所有流量*的關鍵路徑上，既難寫單元測試，又逼迫單一產品團隊每次改規則都得動到共用 gateway 的部署。

比較塞滿商業邏輯的 gateway，與只負責邊緣橫切關注點、把聚合與規則交給 BFF 及領域服務的寫法：

```yaml
# Bad: gateway plugin inspects database state and calculates discount tiers inline
routes:
  - path: /v1/checkout
    plugins:
      - custom-lua-vip-discount-lookup   # Queries Postgres from the edge proxy!
      - custom-lua-inventory-merge       # Orchestrates 3 upstream services inside NGINX
    upstream: orders-service
```

```yaml
# Fixed: gateway handles cross-cutting edge concerns only; BFF/domain services own logic
routes:
  - match:
      path: /v1/mobile/*
    filters:
      - jwt_verify: { jwks_uri: "https://auth.example.com/.well-known/jwks.json" }
      - rate_limit: { requests_per_minute: 300, key: "jwt.sub" }
      - header_strip: ["x-internal-role", "x-tenant-override"]
    upstream: mobile-bff
```

一個實用的判斷準則是：只要某條規則會跟著產品經理改規格而變動，它就該放在領域服務裡（純 UI 資料組裝則放 BFF），絕不該寫進 API Gateway。同時注意修正範例裡的 `header_strip`：gateway 必須把外部請求帶進來的內部專用 header 全部剝除，防止呼叫端偽造身分或路由中繼資料。

## 東西向流量：Service Mesh 架構

請求進入叢集後，服務之間會頻繁互相呼叫。如果沒有 mesh，每個服務都得在程式碼裡引入特定語言的函式庫來處理 mutual TLS（mTLS）、gRPC 的 Layer 7（L7）負載平衡、重試、逾時與分散式追蹤。在同時跑 Go、TypeScript、Java 與 Python 的多語言組織裡，要讓四套網路 SDK 保持行為一致幾乎是一份全職工作。

**Service Mesh**（例如 Istio 或 Linkerd）把這些橫切網路能力從應用程式碼抽離到透明的基礎設施 proxy 裡，並分成兩個平面：

- **Control plane**（例如 `istiod`）：監看服務探索狀態、簽發短生命週期的 X.509 身分憑證，並把路由、授權與遙測設定推送給各個 proxy。
- **Data plane**：攔截每一個進出封包，強制執行 mTLS 與 L7 政策、在多個 pod 之間平衡 gRPC 請求，並輸出指標與 OpenTelemetry trace。

### Envoy sidecar 與 Ambient mesh 的比較

過去的 service mesh 會在每個應用 pod 裡注入一個專屬的 proxy 容器（最常見的是 Envoy），也就是 **sidecar 模式**。較新的架構（如 Istio **ambient mesh**）把 data plane 拆成兩層：每台節點共用一個 Layer 4（L4）proxy（`ztunnel`），替節點上所有 pod 處理 mTLS 與基本 L4 授權；只有真正需要 HTTP/gRPC 路由、重試或 header 層級授權的服務，才在 namespace 層級額外部署 L7 **waypoint proxy**。

| 面向 | 每個 pod 配 Envoy sidecar | Ambient mesh（`ztunnel` + waypoint） | 不用 mesh（應用函式庫 + gateway） |
| --- | --- | --- | --- |
| 記憶體與 CPU 開銷 | 每個 pod 約 50–100 MB RAM 與 0.1–0.5 vCPU | 每節點共用 L4 proxy；僅在需要處加 L7 proxy | 最低（無 proxy 跳躍） |
| 額外跳躍延遲 | 每次 RPC 多 2 次 proxy 跳躍（p99 約 1–3 ms） | 純 L4 約 0.5–1 ms；啟用 L7 waypoint 再加 1–2 ms | 0 次 proxy 跳躍 |
| 升級影響範圍 | 升級 Envoy 必須重啟每個應用 pod | 升級節點或 waypoint proxy 不必重啟應用 | 需在各服務 repo 升級 SDK |
| 多語言一致性 | 高（對應用程式碼透明） | 高（對應用程式碼透明） | 低（需維護各語言 SDK） |
| 維運複雜度 | 高（init container、iptables、啟動競爭條件） | 中高（較新的維運模型） | 低 |

> [!WARNING] 別在第一天就導入 Service Mesh
> 對於只有 5–15 個服務、使用一兩種語言的平台，Service Mesh 在除錯時間、記憶體與升級負擔上的代價，往往遠大於收益。先從 API Gateway、依 client 類型拆分 BFF，以及輕量的共用 HTTP/gRPC client 封裝起步。等到多語言規模、合規要求的強制 mTLS（詳見[東西向零信任、mTLS 與服務身分](/blog/east-west-zero-trust-mtls-and-identity)）或 L7 流量切分真的值得養一支專職平台團隊時，再導入 mesh。

## 常見故障場景與維運取捨

有兩個真實世界反覆發生的故障，最能說明邊界清晰的重要性：

1. **Gateway、BFF 與 mesh 層層疊加重試。** 如果 API Gateway 重試 3 次、BFF 重試 3 次、Service Mesh sidecar 再重試 3 次，下游單一故障請求會瞬間膨脹成 $3 \times 3 \times 3 = 27$ 次呼叫，立刻引爆重試風暴。重試只應定義在**單一**層級，並在 mesh 關閉非冪等 `POST` 路由的自動重試（詳見[逾時、重試、Jitter 與重試風暴](/blog/timeouts-retries-jitter-and-retry-storms)）。
2. **Sidecar 啟動競爭與 OOM 終止。** 在 sidecar mesh 裡，應用容器可能在 Envoy sidecar 還沒完成 `iptables` 規則與憑證拉取前就開始連資料庫，導致部署時不斷 crash-loop。應啟用 Kubernetes 原生 sidecar 容器設定（init container 設 `restartPolicy: Always`），並替 proxy 設定合理的記憶體上限，避免流量尖峰觸發 Out-Of-Memory（OOM）殺掉 sidecar 而中斷整顆 pod 的連線。

## 在 CI 中驗證 Gateway 與 Mesh 政策

路由規則與 mesh 政策本質上就是線上程式碼——路徑前綴或重試設定寫錯一個字，就可能讓整個叢集的流量掉進黑洞。務必在合併前於 Continuous Integration（CI）自動驗證：

```bash
# 1. Validate Kubernetes Gateway API / Istio manifests statically
istioctl analyze --use-kube=false infra/mesh/

# 2. Enforce guardrails: block non-idempotent retries and require header stripping at edge
conftest test infra/gateway/*.yaml infra/mesh/*.yaml --policy policy/traffic/
```

把靜態 manifest 檢查搭配針對臨時 gateway 容器的自動化煙霧測試：從外部送出偽造的 `x-internal-role: admin` header，斷言上游服務絕對收不到該 header。

> [!PRINCIPLE] 核心原則
> 讓 API Gateway 保持精簡、只處理南北向邊緣關注點，用 BFF 依 client 需求聚合資料而不讓 UI 細節滲入領域服務，並只在多語言東西向規模真的划算時才承擔 Service Mesh 的延遲、記憶體與維運成本。
