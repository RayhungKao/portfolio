---
title: "零停機發布、Canary 部署與 Feature Flags"
---

**你會學到：** 滾動更新、藍綠部署、Canary 發布與流量鏡像的差異、自動化指標閘道如何在數秒內回滾異常 Canary、為什麼 feature flags 能把部署與上線解耦，以及 expand-and-contract 資料庫遷移如何讓新舊版本 pod 安全並存。

就算已經照著[服務發現、負載平衡與健康探針](/blog/service-discovery-load-balancing-and-probes)把健康探針與優雅關機做到滴水不漏，大多數正式環境事故仍然不是硬體壞掉造成的——而是**部署本身**引發的。新版本帶進一個隱蔽的記憶體洩漏、一條慢查詢，或一個破壞相容性的資料庫遷移，幾分鐘內整個叢集就開始大量吐出 `500` 錯誤。

零停機交付建立在兩個核心觀念上：當流量轉移到新程式碼時**嚴格限制爆炸半徑**，以及在版本 `N` 與 `N+1` 同時運行的重疊期內**保證向後相容**。

## 四種部署策略比較

團隊會依照能承受的爆炸半徑、基礎設施預算與回滾速度需求，挑選適合的發布策略：

| 策略 | 流量切換方式 | 回滾速度 | 主要代價 |
| --- | --- | --- | --- |
| 滾動更新（Rolling update） | 分批替換 pod（`maxUnavailable: 0`、`maxSurge: 25%`）。 | 數分鐘（重新部署上一版）。 | 新舊版本會同時存在；壞版本在被發現前可能已影響相當比例的使用者。 |
| 藍綠部署（Blue-Green） | 先起一套完整的平行環境（`green`），驗證通過後一次把路由器從 `blue` 切到 `green`。 | 數秒（把路由器切回 `blue`）。 | 切換期間運算資源暫時加倍；流量切換是全有或全無。 |
| Canary 發布 | 先導一小部分真實流量（1% → 5% → 25% → 100%）給新版本，並持續與基準版本比對指標。 | 數秒（把權重調回 0%）。 | 需要 L7 流量切分能力與可靠的 Service Level Indicator（SLI）遙測指標。 |
| 流量鏡像（Traffic shadowing） | 非同步複製真實讀取請求送到新版本，並直接丟棄其回應，不影響原本回傳給使用者的結果。 | 對使用者零衝擊（不在正式回應路徑上）。 | 必須隔離副作用（絕不可對正式金流閘道鏡像 `POST /payments/charge`）。 |

## 自動化指標閘道的 Canary 回滾

靠工程師盯著儀表板看 30 分鐘的手動 Canary，只要每天部署超過幾次就會徹底失靈。正式環境的漸進式交付控制器（例如 Argo Rollouts 或 Flagger）會在每個階段自動查詢即時的黃金指標——錯誤率、P99 延遲與飽和度——來決定放行或中止。

```yaml
# 搭配嚴格指標閘道的自動化 Canary（Argo Rollouts 範例）。
strategy:
  canary:
    steps:
      - setWeight: 5
      - pause: { duration: 3m }
      - analysis:
          templates:
            - templateName: checkout-slo-gate
      - setWeight: 25
      - pause: { duration: 5m }
      - analysis:
          templates:
            - templateName: checkout-slo-gate
      - setWeight: 100
```

只要 `checkout-slo-gate` 偵測到 `5xx` 錯誤率超過 `0.5%`，或 P99 延遲比基準 pod 高出 `20%` 以上，控制器就會自動中止發布，把 100% 流量切回穩定版本——往往連值班工程師都還沒收到告警就已經復原。可靠的 Canary 閘道仰賴乾淨的分散式遙測，這會在[分散式可觀測性、OpenTelemetry 與追蹤](/blog/distributed-observability-otel-and-tracing)深入探討。

## 用 Feature Flags 解耦部署與上線

把程式碼送上正式伺服器（**deploy**），和讓使用者看到新功能（**release**），本來就是兩件不同的事。**Feature flags** 正是把兩者拆開的工具。

有了 feature flags，團隊可以把尚未完工或高風險的改動包在預設為 `false` 的開關後面，持續在主幹分支部署，再照節奏分階段開啟：

1. **僅限內部員工**（依信箱網域或組織識別碼指定）。
2. **Beta 租戶**（主動加入測試的帳號）。
3. **百分比放量**（1% → 10% → 50% → 100%，用 `tenant_id` 做確定性雜湊，確保同一位使用者重新整理頁面時不會在開關之間來回跳動）。

如果新的計價引擎在放量到 10% 時算錯折扣，把 flag 切回 `false` 就是毫秒級生效的**緊急止血開關（kill switch）**——不用重建容器、不用等流水線，也不必連帶回滾同一次發布裡其他完全正常的提交。

> [!WARNING] 把發布用 Flag 當成短期技術債來管
> 每多一個 flag 就多一條程式碼分支，讓測試矩陣呈倍數膨脹。請明確區分短期的**發布用 flag**（必須標註負責人與到期日，100% 上線後 1 到 2 個 sprint 內刪除）與長期的**維運／止血 flag**（例如在雙十一大促期間暫時關閉高耗能的推薦區塊）。絕不要讓死掉的分支在核心 handler 裡越積越多。

## Expand-and-Contract 資料庫遷移

不論是滾動更新、藍綠切換還是 Canary 發布，**舊 pod（`v1`）與新 pod（`v2`）都會在同一時間共用同一個資料庫**。任何一步到位的破壞性 Data Definition Language（DDL）遷移，都會當場打掛線上的舊 pod：

```sql
-- 錯誤做法：一次就改名或刪除欄位，會讓所有仍在跑的 v1 pod 立刻報錯。
ALTER TABLE customers RENAME COLUMN full_name TO display_name;
-- v1 pod 隨即失敗：ERROR: column "full_name" does not exist
```

如果直接新增沒有預設值的 `NOT NULL` 欄位，或加上 `v1` 還沒開始填寫的新約束，也會引發完全一樣的災難。

要做到真正的零停機 schema 演進，必須把遷移拆成三個獨立部署的 **expand-and-contract** 步驟：

1. **擴展（Expand，部署 1）：** 用線上不鎖表的 DDL，在保留 `full_name` 的同時新增可為空的 `display_name`。部署 `v2`，寫入時同時**雙寫** `full_name` 與 `display_name`，讀取時改用 `COALESCE(display_name, full_name)`。此時 `v1` 與 `v2` 都能正常運作。
2. **回填（Backfill，背景工作）：** 把歷史資料從 `full_name` 分批限速複製到 `display_name`（例如每個交易處理 1,000 筆），避免打爆資料庫的 Input/Output Operations Per Second（IOPS）或拉大主從複寫延遲。回填完成後，加上 `NOT VALID` 的 check 約束再線上驗證。
3. **收斂（Contract，部署 2 與 3）：** 部署只讀寫 `display_name` 的 `v3`。等到 `v1` 與 `v2` 全數下線、確定不再需要回滾回去之後，再執行最後一次遷移把 `full_name` 刪掉。

同樣的向後相容鐵律也適用於 API 契約與事件 schema——永遠不要在單一步驟裡改名或刪除欄位。傳輸層的演進規則請見[同步 RPC、REST、gRPC 與 Schema 演進](/blog/sync-rpc-rest-grpc-and-schema-evolution)。

## 維運權衡

| 做法 | 換得的好處 | 付出的代價 |
| --- | --- | --- |
| 指標閘道 Canary 發布 | 自動在 1–5% 流量階段攔截細微退化 | 低流量服務在 3 分鐘暫停視窗內可能樣本數不足、缺乏統計顯著性 |
| 流量鏡像 | 用真實正式流量驗證，且零使用者可見錯誤 | 除非把下游打樁隔離，否則會讓下游讀取負載加倍；對寫入端點極具風險 |
| Feature flags | 毫秒級止血開關與主幹暗啟動（dark launch） | 若不強制清理，會造成 flag 氾濫與測不完的開關組合 |
| Expand-and-contract 遷移 | Schema 變更全程零停機，且隨時可安全秒回滾 | 原本 1 個 PR 的欄位改名，需要拆成跨越多天的 3 次協調部署 |

## 在 CI 中驗證零停機發布

因為發布事故往往出在版本交界處，Continuous Integration（CI）必須明確測試版本錯位（version skew）與遷移安全性：

1. **遷移安全靜態檢查：** 在 CI 導入 SQL 遷移檢查工具（例如 `squawk` 或 `strong_migrations`），只要 PR 出現 `DROP COLUMN`、`RENAME COLUMN`、`ALTER COLUMN TYPE`，或是沒加 `CONCURRENTLY` 的鎖表 `CREATE INDEX`，直接讓建置失敗。
2. **N-1 相容性測試：** 把 PR 的新資料庫遷移套用到測試資料庫，然後拿**上一版正式程式碼（`v1`）的整合測試套件**對著新 schema 跑一遍。只要 `v1` 失敗，這個遷移就不能零停機上線。
3. **Feature flag 組合測試：** 在單元測試與 API 測試中，分別把每個啟用中的發布 flag 設為 `false` 與 `true` 各跑一次，確認預設關閉路徑零退化，且止血開關真的能切回基準行為。
4. **Canary 查詢語法驗證：** 在 CI 裡驗證 Prometheus Query Language（PromQL）或 Datadog 查詢語法與 Rollout manifest schema，避免指標閘道裡一個拼字錯誤在緊急時刻卡死自動回滾。

> [!PRINCIPLE] 核心原則
> 安全的持續交付，前提是永遠假設新舊程式碼會在正式環境重疊運行。透過自動化指標閘道漸進切流、用短期 feature flags 把上線與部署解耦，並以 expand-and-contract 演進每一個資料庫 schema。
