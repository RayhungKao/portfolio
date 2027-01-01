---
title: "從單體遷移、Team Topologies 與何時該重新合併"
---

**你會學到：** 絞殺者無花果模式（Strangler Fig）與防腐層（ACL）如何取代高風險的大爆炸重寫、怎麼分四階段零停機拆分共用資料庫、Team Topologies 與鋪好道路的服務底盤怎麼降低認知負荷，以及如何辨識切得過細的服務並把它們重新合併。

大爆炸式重寫幾乎總是失敗，原因很簡單：當一支專案團隊花十二個月從零重寫新系統時，舊的單體系統仍持續修 bug、加新功能。等到上線那天，新系統在商業規則上已經落後，而把 100% 流量一口氣切換過去，就像一場孤注一擲的跳崖。

成功的遷移會一邊讓正式環境每天照常服務，一邊把單體一小塊一小塊替換掉——同時隨著程式碼邊界一起調整團隊結構。

## 絞殺者無花果模式與防腐層

**絞殺者無花果模式（Strangler Fig pattern）**會在單體前面放一層路由層（通常是 [API gateway](/blog/api-gateway-bff-and-service-mesh)）。一開始 100% 的路由都走單體；接著挑選一個價值高、邊界清楚的切片（見[服務邊界與限界上下文](/blog/service-boundaries-and-bounded-contexts)）——例如 `POST /v1/invoices`——建好新服務後，再把該路由的流量從 1% 漸進切到 100%。

![Strangler Fig migration](diagram:microservices-strangler-fig)

在拆出新服務的過渡期，它仍得呼叫單體取得還沒遷移的資料。絕對不要讓單體雜亂的舊 schema（難懂的數字狀態碼、包山包海的巨型資料表、不統一的欄位命名）滲透進新服務的領域程式碼。請在邊界放一層**防腐層（Anti-Corruption Layer，ACL）**負責雙向轉譯：

```ts
// 錯誤做法：舊單體的數字旗標與縮寫欄位直接滲透進新 Order 領域邏輯
export function canCancelOrder(legacyRow: { ord_st_cd: number; flg_arch: 'Y' | 'N' }): boolean {
  return legacyRow.ord_st_cd === 2 && legacyRow.flg_arch === 'N'
}

// 正確做法：在邊界用防腐層把舊結構轉譯成乾淨的領域模型
export type OrderStatus = 'PENDING' | 'PAID' | 'SHIPPED' | 'CANCELLED'

export interface Order {
  id: string
  status: OrderStatus
  archived: boolean
}

const LEGACY_STATUS_MAP: Record<number, OrderStatus> = {
  1: 'PENDING',
  2: 'PAID',
  3: 'SHIPPED',
  9: 'CANCELLED',
}

export function fromLegacyOrder(row: { ord_id: string; ord_st_cd: number; flg_arch: 'Y' | 'N' }): Order {
  const status = LEGACY_STATUS_MAP[row.ord_st_cd]
  if (!status) throw new Error(`Unknown legacy order status: ${row.ord_st_cd}`)
  return { id: row.ord_id, status, archived: row.flg_arch === 'Y' }
}
```

等到單體最終退場時，只要把 ACL 轉接層整塊刪掉，核心領域邏輯一行都不必改。

## 零停機漸進式資料庫拆分

拆無狀態運算相對單純，真正讓多數遷移卡關的是在不中斷服務的前提下拆開共用的關聯式資料庫（見[單一服務專屬資料庫、CQRS 與資料組合](/blog/database-per-service-cqrs-and-composition)）。請照著四階段的擴展與收斂（expand-and-contract）順序推進：

| 階段 | 變更內容 | 回滾安全性 | 退場條件 |
| --- | --- | --- | --- |
| 1. 邏輯隔離 | 移除跨模組 SQL join；外部模組改透過唯讀 view 或內部 API 讀取 | 立即（仍在同一資料庫） | 零筆未授權查詢直接存取目標資料表 |
| 2. 同步與回填 | 用 Change Data Capture（CDC）把單體資料庫寫入串流至新庫並回填歷史資料 | 立即（單體仍是唯一事實來源） | 複寫延遲 < 1 秒且總筆數一致 |
| 3. 影子讀取 | 新服務同時讀取舊庫與新庫，回傳舊結果並記錄所有差異 | 立即（仍回傳舊資料） | 連續 7 天一致性差異為零 |
| 4. 寫入切換 | 新服務接手寫入主控權；短暫反向同步以保回滾，最後移除舊表 | 反向同步視窗內可快速回滾 | 連續 14 天單體對舊表寫入為零 |

> [!WARNING] 避免天真的應用程式層雙寫
> 在應用程式裡發兩次獨立的網路請求分別寫入舊庫與新庫，只要行程當機或第二次寫入逾時，兩邊資料就會靜默分歧。請優先採用資料庫層的 **Change Data Capture（CDC）**（例如用 Debezium 讀取 PostgreSQL 的 write-ahead log）或 [Transactional Outbox](/blog/transactional-outbox-cdc-and-idempotency) 來可靠同步變更。

在第三階段跑影子讀取（shadow reads）時，務必用非同步加上嚴格逾時，避免比對邏輯拖慢真實使用者的回應：

```ts
// 錯誤做法：同步影子比對會卡住使用者回應，新資料庫一抖動就害結帳噴 500
const legacy = await legacyRepo.getOrder(id)
const candidate = await newRepo.getOrder(id) // 阻塞回應；新庫出錯會直接拋例外
if (JSON.stringify(legacy) !== JSON.stringify(candidate)) metrics.inc('parity_mismatch')
return legacy

// 正確做法：非阻塞影子讀取搭配逾時上限與結構化差異遙測
const legacy = await legacyRepo.getOrder(id)
void Promise.race([newRepo.getOrder(id), timeoutAfter(150)])
  .then((candidate) => {
    const diff = diffCanonicalOrder(legacy, candidate)
    if (diff.length > 0) logger.warn({ order_id: id, diff }, 'shadow_read_parity_mismatch')
  })
  .catch((err) => logger.warn({ order_id: id, err: err.message }, 'shadow_read_failed'))
return legacy
```

## Team Topologies 與鋪好道路的服務底盤

康威定律（Conway's Law）指出，系統架構終究會映照出打造它的組織溝通結構。如果你把單體拆成十二個微服務，卻依然維持各自獨立的前端團隊、後端團隊、資料庫管理員（DBA）與維運穀倉，你得到的不會是自主權，而是十二倍的跨團隊交接工單。

**Team Topologies**（Matthew Skelton 與 Manuel Pais）透過兩種主要團隊形態化解這個問題：

| 比較面向 | 職能穀倉（反模式） | 價值流對齊團隊＋平台團隊 |
| --- | --- | --- |
| 服務擁有權 | 拆散在開發、QA、DBA 與維運團隊之間 | 單一**價值流對齊團隊（stream-aligned team）**端到端負責一個限界上下文（開發、部署、值班） |
| 跨團隊交接 | 高；每次改 schema 或部署都要進別隊的佇列排隊 | 低；團隊透過自助工具獨立部署 |
| 基礎設施樣板 | 每個團隊各自發明紀錄、重試與 CI 腳本 | **平台團隊（platform team）**把**鋪好道路的服務底盤（paved-road service chassis）**當成內部產品維護 |
| 認知負荷 | 服務數超過人數後迅速失控 | 靠清楚的領域邊界與標準範本維持在可控範圍 |

一套**鋪好道路的服務底盤**會讓每個新服務開箱就具備正式環境預設值：OpenTelemetry（OTel）追蹤、結構化 JSON 紀錄、Mutual Transport Layer Security（mTLS）身分認證、標準健康探針、優雅關機、Testcontainers CI 範本與 SLO 告警骨架。價值流對齊團隊在有充分理由時仍可偏離這條鋪好的路，但就得自己承擔後續維護成本。

## 什麼時候該把微服務重新合併

微服務不是只能拆不能合的單行道。團隊很常在早期切得過細，把原本該是單一領域模組的功能拆成三個隔著網路互叫的「奈米服務」。只要出現以下四個明確訊號，就代表兩個服務應該合併回去：

- **鎖步部署：** 每次做一個功能，服務 A 和服務 B 幾乎都得協調開 PR 並綁在一起上線。
- **囉唆的同步呼叫鏈：** 使用者點一次按鈕，後端要在幾個小服務之間串四次以上的遠端程序呼叫（RPC），拉高 P99 尾端延遲與失敗機率。
- **共用可變資料表或循環事件：** 兩個服務不斷讀寫同一批實體，或彼此來回丟事件才能維持一致。
- **服務數量多過工程師人數：** 五個人的團隊維護十四個服務，整週都在升級套件與處理告警，沒時間交付產品價值。

把高度耦合的服務整併回單一尺寸合宜的服務——甚至退回[模組化單體](/blog/modular-monolith-vs-microservices)——能省下網路跳點、簡化交易並找回開發速度，這是架構走向成熟的表現，而不是失敗。

## 在 CI 中驗證遷移過程

把防護欄寫進 CI，讓漸進式遷移全程安全且可回滾：

- **邊界強制檢查：** 在單體的 CI 加入靜態分析或 SQL lint 規則，只要有新 PR 對已劃歸新服務的資料表新增 `JOIN` 或直接匯入，就立刻擋下。
- **一致性門檻：** 規定影子讀取儀表板必須連續 7 天維持差異率低於 `0.001%`，才允許把 feature flag 從影子模式推進到正式寫入切換。
- **底盤合規檢查：** 定期執行跨儲存庫檢查器，確保每個拆出的服務與平台團隊的服務底盤版本落差不超過一個次版本（包含追蹤、健康探針與優雅關機掛鉤）。

> [!PRINCIPLE] 核心原則
> 遷移要靠漸進替換，不要靠大爆炸重寫。用絞殺者無花果模式與防腐層把舊債擋在新領域之外，用 CDC 與影子讀取零停機拆資料庫，讓價值流對齊團隊站在鋪好道路的平台上運作，並在邊界證明為人為過度切分時果斷把服務重新合併。
