---
title: "跨區故障轉移、腦裂風險與混沌演練"
---

**你會學到：** Multi-Availability Zone（Multi-AZ）、Active-Passive 與 Active-Active 拓樸怎麼權衡 Recovery Point Objective（RPO）與 Recovery Time Objective（RTO）、為什麼天真的 Domain Name System（DNS）故障轉移會釀成腦裂，以及怎麼執行可控爆炸半徑的穩態混沌工程 Game Day。

沒有演練過的災難復原計畫只是一廂情願。許多團隊花大錢養了第二個雲端區域，卻在真正斷線那天發現備援資料庫的 schema 過期、備援區域的 API 配額不夠，或是把複本升為主庫後同時出現兩個主節點，直接把客戶訂單寫亂。

區域層級的韌性始於根據真實的資料遺失與停機預算挑選正確的備援模型，接著在受控的故障中反覆證明它真的能運作。

## Multi-AZ 與 Multi-Region 拓樸比較

所有故障轉移架構都由兩個數字決定：
- **Recovery Point Objective（RPO，復原點目標）：** 你最多能承受遺失多久的資料（例如帳務分類帳是 0 秒，分析事件則是 60 秒）。
- **Recovery Time Objective（RTO，復原時間目標）：** 故障轉移期間服務最多能中斷多久（例如 30 秒或 15 分鐘）。

| 拓樸 | 典型 RPO | 典型 RTO | 寫入複雜度 | 相對成本 |
| --- | --- | --- | --- | --- |
| **Multi-AZ**（單一區域） | 0 秒（同步複寫） | 10–60 秒（自動切換） | 低；單一主節點、AZ 間延遲 < 2 ms | 1.2×–1.5× |
| **Multi-Region Active-Passive**（溫備援） | 1–60 秒（非同步複寫延遲） | 2–15 分鐘（隔離＋升主＋切流量） | 低；同一時間只有一個區域可寫入 | 1.6×–2.0× |
| **Multi-Region Active-Active**（多主寫入） | 約 0 秒 | < 30 秒（流量導往存活區域） | 極高；跨洲 RTT 80–150 ms、衝突解決困難 | 2.5×–4.0× |

**Multi-AZ** 應該是你的預設基準線。同一個區域內的不同 Availability Zone 相隔數公里、電力與冷卻各自獨立，但距離又夠近（往返延遲小於 2 ms），足以支撐資料庫同步複寫並達成零資料遺失。

只有在整個雲端區域中斷（區域控制平面故障、光纖切斷或法規要求）會違反商業 SLA 時，才需要跨到 **Multi-Region**。在兩種跨區模式之間，對多數 SaaS 系統來說，**Active-Passive 溫備援**（備援區跑著縮容後的無狀態 pod 與持續同步的唯讀複本，隨時準備擴容接手）遠比 **Active-Active** 安全得多。真正的多主 Active-Active 會直接把你推入跨洋延遲與並行寫入衝突的泥淖（見[分散式謬誤、CAP 與 PACELC](/blog/distributed-fallacies-and-cap-pacelc)）。如果你真的需要在兩大洲提供在地寫入，請優先選擇**區域單元分片（regional cell sharding）**——讓每個租戶的資料歸屬單一區域——而不是對同一筆資料做多主寫入。

## DNS 故障轉移與腦裂風險

Domain Name System（DNS）故障轉移——健康檢查失敗時把 `A` 或 `CNAME` 紀錄指向備援區——有兩個臭名昭彰的陷阱。

第一，**DNS Time to Live（TTL）只是建議，不是保證**。就算你把 TTL 設成 30 秒，企業內部的遞迴解析器以及 JVM／Node 的 HTTP keep-alive 連線池仍可能繼續把流量送往舊 IP 好幾分鐘。若你在意低延遲與快速切換，請在各區域前端加上全球 **Border Gateway Protocol（BGP）Anycast** 邊緣代理（例如 Cloudflare、AWS Global Accelerator 或 Cloud Load Balancing），讓流量在幾秒內切換，不必苦等用戶端 DNS 快取過期。

第二，**未經協調的切換會釀成腦裂（split-brain）**。想像一次網路分區：外部健康檢查連不到區域 A，自動化腳本就把區域 B 的資料庫升為主庫；但區域 A 其實還活著，並持續接收那些 DNS 還沒更新的行動端請求。此時兩個區域同時改寫同一位客戶的餘額或庫存，事後要人工核對與修補資料會是一場惡夢。

```yaml
# 錯誤做法：單一健康檢查失敗就盲目自動切換 DNS，且沒有隔離舊主庫
failover_policy:
  trigger: region_a_http_5xx_for_30s
  actions:
    - promote_db: region-b-replica        # 區域 A 可能還在持續接收寫入！
    - update_dns: { target: region-b, ttl: 300 }

# 正確做法：具備隔離機制、撤銷寫入租約與邊緣流量切換的故障轉移腳本
failover_policy:
  trigger: quorum_health_check_failed_3_of_5_probes_for_120s
  approval: break_glass_oncall_confirm    # 避免短暫網路抖動導致反覆切換
  actions:
    - fence_primary: revoke_region_a_db_writer_role_and_sg_egress
    - verify_replication_drain: max_lag_seconds=5
    - promote_db: region-b-replica
    - shift_anycast_weights: { region_a: 0, region_b: 100 }
    - scale_standby_asg: { service: order, min_replicas: 12 }
```

> [!WARNING] 絕不要因為單一探針失敗就自動升級跨區資料庫
> 短暫的 ISP 路由抖動在單一觀測點看起來與整個區域斷線毫無差別。請要求跨多區域的多數決（quorum）健康探針一致確認，在升級備援庫前先明確隔離舊主庫（撤銷寫入憑證或封鎖安全群組對外連線），並搭配單調遞增的 [fencing token](/blog/distributed-locks-fencing-and-clocks)，確保過期的舊主節點無法送出遲到的寫入。

## 穩態混沌工程與可控爆炸半徑的 Game Day

混沌工程常被誤解成星期五下午隨機砍掉正式環境的 pod。實際上，嚴謹的混沌工程是一場四步驟的受控實驗：

1. **定義穩態（steady state）：** 用使用者體感的 Service Level Indicator（SLI）衡量，例如結帳成功率 ≥ 99.9% 且 P99 延遲 < 400 ms（見[分散式可觀測性：OpenTelemetry、追蹤與 SLO 告警](/blog/distributed-observability-otel-and-tracing)）。
2. **提出可證偽的假設：** 「如果 `az-1b` 裡的 `payment-service` 變慢 800 ms，`order-service` 會在 10 秒內觸發斷路器、卸載超額流量，並把整體結帳錯誤率壓在 0.5% 以下。」
3. **在可控爆炸半徑內注入故障：** 例如只鎖定單一 Availability Zone 或帶有合成測試標頭的請求，同時掛上**自動中止條件**，一旦真實錯誤預算消耗過快就立刻停止實驗。
4. **修補找出的弱點並把檢查自動化：** 多數團隊第一次辦 Game Day 抓到的都是樸實卻致命的問題：漏設逾時、重試風暴把流量放大 5 倍（見[逾時、重試、Jitter 與重試風暴](/blog/timeouts-retries-jitter-and-retry-storms)），或備援區自動擴容撞上雲端 vCPU 配額上限。

```yaml
# 錯誤做法：無邊界混沌實驗，一次砍掉正式環境所有付款 pod，既無時限也無安全煞車
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: kill-all-payments
spec:
  action: pod-kill
  mode: all
  selector:
    namespaces: [production]
    labelSelectors: { app: payment-service }

# 正確做法：限定單一 AZ 內單一 canary pod、持續 2 分鐘的延遲演練
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: payment-az1b-latency-drill
spec:
  action: delay
  mode: fixed
  value: "1"                              # 只影響單一 AZ 裡的 1 個 pod
  selector:
    namespaces: [production]
    labelSelectors: { app: payment-service, track: canary, topology.kubernetes.io/zone: us-east-1b }
  delay:
    latency: "800ms"
    jitter: "100ms"
  duration: "2m"                          # 硬性上限；若錯誤率 > 0.5% 則由 SLO 監控提早中止
```

請在上班時間按季舉辦排程 **Game Day**，讓整個值班團隊盯著儀表板一起演練故障注入與真實的單一 AZ 流量排空（若為跨區系統，則演練完整的區域撤離）。

## 在 CI 中驗證故障轉移與韌性

你不可能在每個 pull request 都模擬一次整個 AWS 區域斷線，但可以在 CI 中自動攔下最常見的故障轉移回歸：

- **基礎設施一致性檢查：** 在 CI 中驗證 Terraform plan，確認主區域的每一項資源變更（IAM 角色、密鑰參照、資料庫參數群組、自動擴容上限）都有同步套用到溫備援區域。
- **故障注入測試：** 在 Testcontainers 測試套件（見[微服務測試：契約測試與容器化環境](/blog/testing-microservices-contracts-and-containers)）裡加入 Toxiproxy，在服務間注入 TCP 黑洞與 2 秒延遲尖峰，驗證[斷路器與艙壁隔離](/blog/circuit-breakers-bulkheads-and-load-shedding)能在 SLA 內觸發且不外洩連線。
- **演練計分卡：** 每次季度 Game Day 都記錄實測的 RTO 與 RPO，並納入 SLO 檢討；只要實測 RTO 飄移超過目標，就視為 P1 工程缺陷優先修正。

> [!PRINCIPLE] 核心原則
> 從未演練過的備援機制，會在你最需要它的時候失靈。請依據真實的 RPO 與 RTO 預算選擇 Multi-AZ 或 Active-Passive，在升級備援庫前先隔離舊主節點以杜絕腦裂，並透過假設驅動、爆炸半徑受控的混沌 Game Day 持續驗證系統韌性。
