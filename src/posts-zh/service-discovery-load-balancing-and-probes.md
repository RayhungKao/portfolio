---
title: "服務發現、負載平衡與健康探針"
---

**你會學到：** Client-side 與 server-side 服務發現的差異、為什麼 Layer 4（L4）負載平衡在多工 HTTP/2 與 gRPC 上會失效、`startupProbe`、`readinessProbe` 與 `livenessProbe` 各自該檢查什麼（以及為什麼在 liveness 檢查資料庫會引發災難），以及如何用 `preStop` 與 `SIGTERM` 排空達成零掉包關機。

在單台靜態伺服器的年代，Internet Protocol（IP）位址幾乎不會變動。但在跑在 Kubernetes 或彈性容器叢集上的微服務架構裡，pod IP 是隨時會消失的：自動擴縮在流量尖峰加開實例、節點排程更新、滾動部署一天就能把所有容器換過好幾輪。

想在不斷變動的拓撲中穩定導流，需要三個環節緊密配合：**服務發現**負責追蹤活著的端點、**負載平衡**要選對網路層，而**健康探針加上優雅關機**則確保流量絕不會打到還沒準備好或正在關閉的 pod。

## Client-side 與 Server-side 服務發現

每一次服務呼叫都從把邏輯名稱（例如 `inventory.internal`）解析成一或多個健康端點開始，常見有兩種模式：

| 模式 | 運作方式 | 常見實作 | 權衡 |
| --- | --- | --- | --- |
| Server-side 發現 | Client 呼叫固定的虛擬 IP 或主機名；外部負載平衡器或核心路由表負責轉發到健康的 pod。 | Kubernetes `ClusterIP` Service（`kube-proxy` / eBPF）、雲端 Application Load Balancer（ALB）。 | Client 實作簡單、不需額外函式庫，但多了一跳網路或缺乏請求層級的路由感知。 |
| Client-side 發現 | Client（或本機 sidecar proxy）直接從註冊中心取得即時端點清單並自行挑選實例。 | Headless Kubernetes Domain Name System（DNS）、Consul、Envoy Endpoint Discovery Service（EDS）。 | 不需額外負載平衡跳躍，並支援進階策略（最少請求、同區域優先、異常剔除），但需要聰明的 client 或 service mesh。 |

純靠 DNS 做服務發現有個經典陷阱：**Time to Live（TTL）快取**。就算你把 DNS TTL 設成 5 秒，許多語言執行環境與 Java Virtual Machine（JVM）解析器若未特別設定，預設仍可能長期快取 A/AAAA 紀錄，導致部署結束很久後，client 還在往早已終止的 pod IP 送請求。像 Envoy EDS 這類由控制平面主動推送的協定，能在數毫秒內把端點增減同步到 sidecar，徹底避開快取過期。關於 sidecar proxy 如何處理東西向流量，請見[API Gateway、BFF 與 Service Mesh](/blog/api-gateway-bff-and-service-mesh)。

## 為什麼 L4 負載平衡在 HTTP/2 與 gRPC 上會失靈

標準的 Kubernetes `ClusterIP` Service 運作在 **Layer 4（L4）**——也就是 Transmission Control Protocol（TCP）連線層。每當 client 建立一條新 TCP socket，`kube-proxy` 會挑選一個後端 pod，並在整條連線存活期間把流量全部釘在那個 pod 上。

對短連線的 HTTP/1.1 來說，L4 分配還算均勻；但碰到 **HTTP/2** 與 **gRPC**，L4 負載平衡會徹底失靈。HTTP/2 會把成千上萬條並行的 Remote Procedure Call（RPC）串流多工在**同一條長連線 TCP** 上：

- 假設 Service A 啟動了 1 個 pod，呼叫擁有 2 個 pod 的 Service B。Service A 建立了一條長連線 HTTP/2，被 L4 釘在 Pod B-1 上。
- 流量突然暴增 5 倍，Horizontal Pod Autoscaler（HPA）把 Service B 從 2 個 pod 擴充到 10 個。
- 因為 Service A 持續重複使用原本那條 TCP 連線，**100% 的流量仍然全部釘死在 Pod B-1 上**，而 Pod B-2 到 B-10 的 Central Processing Unit（CPU）使用率全部掛零。最後 Pod B-1 記憶體耗盡崩潰。

要讓 HTTP/2 與 gRPC 均勻分流，必須在 **Layer 7（L7）** 進行負載平衡——以每筆請求／串流為單位，而非以 TCP 連線為單位。實務上有兩種乾淨的做法：

1. **Sidecar 或 L7 proxy（Envoy / Linkerd / Istio）：** Proxy 終止來自 client 的 HTTP/2 連線，並透過 EDS 掌握所有健康後端 pod，再用 power-of-two-choices（`least_request`）把個別 RPC 串流均勻分發出去。
2. **Client-side gRPC 負載平衡：** 讓 gRPC client 連向 headless Kubernetes Service（`clusterIP: None`）或 xDS 控制平面，啟用 `round_robin` 策略，並在伺服器端設定 `max_connection_age`，促使 client 定期重新連線到新擴充出來的 pod。更多 gRPC 傳輸層細節請見[同步 RPC、REST、gRPC 與 Schema 演進](/blog/sync-rpc-rest-grpc-and-schema-evolution)。

## Kubernetes 探針與 Liveness 陷阱

Kubernetes 用三種截然不同的健康探針來管理 pod 的生命週期：

| 探針 | 回答的問題 | 失敗時的動作 | 應該檢查什麼 |
| --- | --- | --- | --- |
| `startupProbe` | 啟動較慢的應用程式初始化完成了嗎？ | 成功前暫緩 `livenessProbe` 與 `readinessProbe`；超過 `failureThreshold` 就殺掉 pod。 | 本地啟動完成（設定載入、快取預熱）。 |
| `readinessProbe` | 這個 pod 現在能接正式流量嗎？ | 把 pod IP 移出 Service 端點清單；**不會重啟**容器。 | 本地就緒狀態、關鍵本地資源池或是否進入關機排空。 |
| `livenessProbe` | 行程是不是死鎖或永久卡死了？ | 由 `kubelet` **直接殺掉並重啟**容器。 | 僅限行程內部健康（event loop 回應、內部 watchdog）。 |

> [!WARNING] 絕對不要在 `livenessProbe` 裡檢查下游資料庫或外部 API
> 在 `/healthz`（liveness）裡去 ping PostgreSQL 或 Redis，是 Kubernetes 裡最具破壞力的反模式之一。只要資料庫發生一次 10 秒的主從切換，叢集裡所有 pod 的 `livenessProbe` 就會在同一時間全部失敗。`kubelet` 立刻把整批 pod 全數殺掉重啟；等它們同時重新開機時，又會帶著龐大的連線風暴撞向剛恢復的資料庫——把原本 10 秒的切換拖成 20 分鐘的大中斷。重啟你的應用程式 pod，永遠修不好遠端的資料庫。

對比一下危險的探針設定與正式環境的安全寫法：

```yaml
# 錯誤做法：liveness 去檢查資料庫、沒有 startup 探針，也沒有 preStop 排空視窗。
livenessProbe:
  httpGet:
    path: /health/full-db-check
    port: 8080
  periodSeconds: 5

# 修正做法：liveness 僅檢查本機行程、readiness 把關流量、preStop 預留排空時間。
startupProbe:
  httpGet:
    path: /health/startup
    port: 8080
  failureThreshold: 30
  periodSeconds: 2
readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  periodSeconds: 5
  failureThreshold: 2
livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  periodSeconds: 10
  failureThreshold: 3
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 10"]
terminationGracePeriodSeconds: 45
```

## 零掉包的優雅關機

就算探針設對了，滾動部署時還是常常冒出一小波 `502 Bad Gateway` 或 `Connection Reset`。元兇是 Kubernetes 終止 pod 時的競態條件（race condition）。

當 Kubernetes 刪除一個 pod，**有兩件事會同時平行發生**：
1. 控制平面把 pod IP 從 `EndpointSlices` 移除，`kube-proxy`、Envoy 與 ingress controller 非同步更新各自的路由表（通常需要 500 ms 到 5 秒）。
2. `kubelet` 立刻送出 `SIGTERM` 給容器。

如果你的伺服器一收到 `SIGTERM` 就馬上關掉監聽中的 socket，那些路由表還沒更新完的 ingress controller 送來的新請求，就會當場被拒絕。

乾淨的四步驟關機流程可以消除這些掉包：

1. **`preStop` 等待（5–15 秒）：** 在 `EndpointSlice` 移除同步到每個節點與負載平衡器的期間，繼續正常接受請求。
2. **將 readiness 切為 `503`：** 收到 `SIGTERM`（或進入 `preStop`）時，立刻讓 `/health/ready` 回傳失敗，防止新流量再被導進來。
3. **停止接受新連線並發出排空訊號：** 關閉監聽器，對 HTTP/1.1 回應附上 `Connection: close`，或對 HTTP/2／gRPC 送出 `GOAWAY` 訊框，讓 client 把新串流開到其他 pod。
4. **等待處理中請求完成，再關閉資源池：** 等執行中的 handler 全數跑完（時間上限為 `terminationGracePeriodSeconds` 扣掉 `preStop` 秒數），送出殘留遙測資料、關閉資料庫連線池，最後以狀態碼 `0` 結束。

```ts
let isShuttingDown = false

app.get('/health/ready', (_req, res) => {
  res.status(isShuttingDown ? 503 : 200).json({ ok: !isShuttingDown })
})

process.on('SIGTERM', () => {
  isShuttingDown = true
  // 停止接受新的 TCP 連線，同時讓處理中的請求順利跑完。
  server.close(async () => {
    await dbPool.end()
    process.exit(0)
  })
})
```

## 維運權衡

| 選擇 | 換得的好處 | 付出的代價 |
| --- | --- | --- |
| 為 gRPC 導入 L7 proxy / service mesh | 在自動擴充的 pod 間達成真正的逐請求負載平衡 | Sidecar 帶來額外的記憶體、CPU 開銷與維運複雜度 |
| 拉長 `preStop` 等待時間（10–15 秒） | 滾動更新期間幾乎零 `502` 錯誤 | 整批部署完成的速度稍微變慢 |
| 嚴格限定本機行程的 `livenessProbe` | 資料庫瞬斷時零連鎖重啟風暴 | 若資料庫驅動真的進入異常狀態，需靠連線池自癒或 readiness 剔除，而非重啟 pod |
| 在 `readinessProbe` 檢查相依服務 | 當單一 pod 失去對外連線時能即時停止導流 | 若所有 pod 同時連不到資料庫，把全部 pod 移出端點可能導致 ingress 回傳 `503`，反而繞過應用程式層的備援回應 |

當服務發現、L7 負載平衡與優雅關機都就位後，pod 就能乾淨地加入與退出叢集——這正是[零停機發布、Canary 部署與 Feature Flags](/blog/zero-downtime-rollouts-canary-and-flags)裡安全發布策略的基礎。

## 在 CI 中驗證探針與優雅關機

不需要等到正式環境出事，才發現探針寫錯或關機太粗暴。在 Continuous Integration（CI）就能自動把關：

1. **Manifest 靜態規則檢查：** 用策略工具（例如 Open Policy Agent（OPA）／Conftest 或 Kyverno）掃描 Kubernetes YAML，強制要求設定 `readinessProbe`、`livenessProbe`、`preStop` 等待以及 `terminationGracePeriodSeconds >= 30`，並確認 liveness 與 readiness 沒有指向同一個深度檢查路徑。
2. **相依服務故障下的 liveness 測試：** 在容器化的整合測試裡封鎖測試資料庫的埠口，斷言 `/health/live` 依然回傳 `200 OK`（不會觸發重啟迴圈）。
3. **處理中請求的 `SIGTERM` 排空測試：** 送出一筆需要 1.5 秒處理的請求，在 200 ms 後對伺服器行程送出 `SIGTERM`，斷言：（a）`/health/ready` 立刻回傳 `503`、（b）處理中的請求完整收到 `200 OK`、（c）行程在 5 秒內以結束碼 `0` 乾淨退出。

> [!PRINCIPLE] 核心原則
> 依據即時就緒狀態導流、在 Layer 7 平衡多工協定、讓 liveness 嚴格只看本機行程，並且永遠等到端點移除傳播完成後再關閉監聽 socket。
