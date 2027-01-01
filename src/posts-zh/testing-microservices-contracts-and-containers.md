---
title: "微服務測試：契約測試、容器化測試與 Canary 冒煙測試"
---

**你會學到：** 為什麼全網狀共用 staging 的端對端（E2E）測試會隨服務數量增加而崩潰、消費者驅動契約（CDC）測試與 Schema 檢查怎麼擋下靜默的破壞性變更、如何用 Testcontainers 對真實 PostgreSQL 與 Kafka 跑封閉式元件測試，以及精簡的 Canary 冒煙測試如何驗證正式環境接線。

微服務的核心價值在於獨立部署：訂單團隊應該能隨時上線，不需要請庫存、付款與通知團隊凍結發版管線。但許多組織不小心把這個好處毀掉了——他們要求每次發版都必須通過一套共用 staging 環境的測試，而那裡同時得讓二十個服務都保持健康。

## 為什麼共用 staging 的端對端測試在規模擴大時會失效

共用 staging 在架構圖上看起來很讓人安心，但可靠度數學馬上會反噬你。假設一次結帳流程會經過 15 個服務，而每個服務在 staging 的健康率是 98%（夾雜著做到一半的功能分支、schema migration 與不穩定的第三方沙盒），那麼 15 個服務同時全綠的機率只有 `0.98^15 ≈ 74%`。每四次 CI 就有一次會因為與你 PR 完全無關的原因失敗。

更糟的是，共用 staging 會製造鎖步排隊：A 團隊改壞了一筆測試帳號資料，B 團隊的建置跟著變紅，工程師開始反覆按「重跑失敗工作」直到僥倖通過。你最後得到的是一個分散式單體，部署速度甚至比當初離開的單體還慢。

與其依賴一個脆弱的全網狀環境，不如把驗證拆成四個彼此隔離的層級：

| 層級 | 範圍 | 依賴項目 | 速度 | 捕捉的問題 |
| --- | --- | --- | --- | --- |
| 單元測試 | 純領域邏輯 | 無 | 毫秒級 | 金額計算、狀態轉換、驗證邊界條件 |
| 封閉式元件測試 | 單一服務＋自有儲存 | 透過 Testcontainers 啟動真實 PostgreSQL、Redis、Kafka；外部同儕 API 用 stub | 秒級 | SQL 錯誤、交易隔離、migration、outbox 寫入、序列化 |
| 契約與 Schema 檢查 | 兩兩服務邊界 | Pact Broker、OpenAPI（`oasdiff`）、Protobuf（`buf breaking`） | 秒級 | 欄位改名、狀態碼變更、破壞傳輸格式 |
| Canary 冒煙測試 | 正式環境小流量切片（1–5%） | 真實雲端 IAM、TLS、DNS、密鑰 | 1–3 分鐘 | 密鑰設定錯誤、路由失效、真實執行期回歸 |

## 消費者驅動契約測試與 Schema 驗證

當你在 CI 中不再啟動真實的外部同儕服務，就需要證據確保元件測試裡的 stub 仍然符合上游服務的真實回應。**消費者驅動契約（Consumer-Driven Contract，CDC）**測試——最常見的工具是 **Pact**——能在不把兩個服務同時拉起來的情況下補上這個缺口。

它的運作循環如下：
1. **消費者**（例如 `order-service`）對著本機的 Pact mock 伺服器跑一支快速的單元測試，宣告它對 `inventory-service` 的精確 HTTP 或訊息互動預期。
2. Pact 會產出一份契約 JSON 檔，並標記消費者的 Git commit 後上傳到 **Pact Broker**。
3. 在 `inventory-service` 自己的 CI 管線裡，Pact 會把所有已註冊消費者的預期重放到真實的 `inventory-service` HTTP handler 上（搭配測試狀態）。如果 `inventory-service` 把 `available_qty` 改名成 `stock_count`，它自己的 CI 在合併前就會立刻失敗。
4. 部署之前，任一方執行 `pact-broker can-i-deploy`，確認自己的版本與目前正式環境中所有既有版本的驗證矩陣皆為綠燈。

```ts
// 錯誤做法：在 Order 測試裡手寫 mock，當 Inventory 改動欄位值時會靜默飄移
vi.spyOn(inventoryClient, 'reserve').mockResolvedValue({
  reservationId: 'res_123',
  status: 'RESERVED', // Inventory 上週其實已把這個狀態改成 "CONFIRMED"
})

// 正確做法：用 Pact 消費者契約測試記下預期，並交給 Inventory 端真實重放驗證
import { PactV4, MatchersV3 } from '@pact-foundation/pact'

const provider = new PactV4({ consumer: 'order-service', provider: 'inventory-service' })

test('reserves stock for an order', async () => {
  await provider
    .addInteraction()
    .given('SKU-42 has 10 units in stock')
    .uponReceiving('a stock reservation request')
    .withRequest('POST', '/v1/reservations', (builder) => {
      builder.headers({ 'Content-Type': 'application/json' }).jsonBody({ sku: 'SKU-42', qty: 2 })
    })
    .willRespondWith(201, (builder) => {
      builder.jsonBody({
        reservationId: MatchersV3.string('res_123'),
        status: MatchersV3.regex('RESERVED', '^(RESERVED|BACKORDERED)$'),
      })
    })
    .executeTest(async (mockServer) => {
      const res = await reserveInventory(mockServer.url, { sku: 'SKU-42', qty: 2 })
      expect(res.status).toBe('RESERVED')
    })
})
```

契約測試最適合雙方都由內部掌控的服務邊界。若是公開 API 或有數十個未知消費者的事件串流，請把 CDC 與 **schema-first 相容性檢查**搭配使用（Protocol Buffers（Protobuf）用 `buf breaking`，OpenAPI 用 `oasdiff breaking`，見[同步 RPC：REST、gRPC 與 Schema 演進](/blog/sync-rpc-rest-grpc-and-schema-evolution)），確保提供者即使面對未上傳 pact 的消費者，也不能隨意刪欄位或縮窄型別。

## 用 Testcontainers 打造封閉式元件測試

契約測試能證明你的 API 形狀與鄰居一致，但無法證明你的服務能正確操作自己的資料庫或訊息代理。在單元測試裡把 `pg.Pool` 或 `redis.get` mock 掉非常容易漏掉真問題：mock 不會因為 PostgreSQL 的 `UNIQUE` 約束衝突而報錯，不會觸發 `SELECT ... FOR UPDATE` 死鎖，也抓不到寫錯的 JSONB 查詢或壞掉的 migration 腳本。

**Testcontainers** 會直接從測試程式碼啟動真實、用完即丟的 Docker 容器（PostgreSQL、Redis、Kafka、LocalStack），並自動綁定隨機暫時埠，讓並行測試完全不互撞。只有外部同儕服務會被 stub——而這些 stub 的真實性已經由契約測試把關。

```ts
// 錯誤做法：mock 資料庫會掩蓋 SQL 語法錯誤、交易漏洞與約束衝突
const db = { query: vi.fn().mockResolvedValue({ rows: [{ id: 'ord_1' }] }) }
await createOrderWithOutbox(db, sampleOrder)
expect(db.query).toHaveBeenCalledTimes(2) // 就算兩條查詢根本不在同一個 transaction 裡也會通過！

// 正確做法：透過 Testcontainers 啟動真實 PostgreSQL 容器做封閉式元件測試
import { PostgreSqlContainer } from '@testcontainers/postgresql'
import { Pool } from 'pg'

const container = await new PostgreSqlContainer('postgres:16-alpine').start()
const pool = new Pool({ connectionString: container.getConnectionUri() })
await runMigrations(pool)

test('writes order and outbox row atomically', async () => {
  await createOrderWithOutbox(pool, { id: 'ord_1', sku: 'SKU-42', totalCents: 4900 })

  const order = await pool.query('SELECT status FROM orders WHERE id = $1', ['ord_1'])
  const outbox = await pool.query('SELECT event_type FROM outbox WHERE aggregate_id = $1', ['ord_1'])

  expect(order.rows[0].status).toBe('PENDING')
  expect(outbox.rows[0].event_type).toBe('order.created')
})
```

這支單一測試在三秒內就能驗證真實的 migration、SQL 語法、外鍵約束以及原子性的 [Transactional Outbox](/blog/transactional-outbox-cdc-and-idempotency) 行為——完全不需要共用 staging 資料庫。

**維運權衡：** 如果每一個測試案例都重開全新的 Postgres 和 Kafka 容器，速度會太慢。務實的做法是每個測試檔在 `beforeAll` 啟動一次容器並跑完 migration，接著在 `beforeEach` 用交易回滾或快速的 `TRUNCATE ... CASCADE` 隔離各個測試。同時 CI runner 需要啟用 Docker-in-Docker（或 rootless Docker）。

## 精簡的正式環境 Canary 冒煙測試

就算契約測試與 Testcontainers 覆蓋率達 100%，仍有些錯誤只會出現在正式環境：過期的 Mutual Transport Layer Security（mTLS）憑證、漏設的 AWS IAM 權限、寫錯的 Kubernetes Ingress 規則，或是正式環境密鑰打錯字。

不要試圖在 staging 完整複製整個正式環境。改用漸進式 **Canary 發布**（見[零停機發布、Canary 與 Feature Flag](/blog/zero-downtime-rollouts-canary-and-flags)），先導流 1–5% 流量到新版本，同時對 canary 執行一支**精簡的合成冒煙測試**——只跑兩三個關鍵的主路徑檢查（例如健康探針＋讀取商品目錄＋合成測試結帳），並盯緊 [SLO 消耗率指標](/blog/distributed-observability-otel-and-tracing)。

> [!WARNING] 讓合成冒煙流量與真實商業狀態徹底隔離
> 請在每一筆冒煙請求加上專屬標頭（例如 `X-Synthetic-Check: true`）與沙盒租戶 ID，讓金流閘道走測試模式、倉儲系統跳過真實出貨，且營收儀表板自動過濾合成訂單。絕對不要把高流量壓力測試當成正式環境的冒煙檢查。

## 在 CI 中驗證契約與容器測試

把三項部署前檢查接進每個服務各自的 CI 管線，讓每個儲存庫都能獨立驗證並上線：

```yaml
# .github/workflows/ci.yml（單一服務管線，完全不依賴共用 staging）
jobs:
  component-and-contract-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - name: Run hermetic Testcontainers suite (real Postgres + Kafka)
        run: npm run test:component
      - name: Verify Pact provider contracts against real handlers
        run: npm run test:pact:verify
      - name: Check OpenAPI / Protobuf breaking changes
        run: buf breaking --against '.git#branch=main'
      - name: Gate deploy on Pact compatibility matrix
        run: npx pact-broker can-i-deploy --pacticipant order-service --version ${{ github.sha }} --to-environment production
```

> [!PRINCIPLE] 核心原則
> 共用 staging 的全網狀 E2E 測試會把獨立微服務重新拖回鎖步單體。請改用 Testcontainers 封閉式元件測試驗證內部正確性、用消費者驅動契約與 Schema 檢查守住跨服務相容性，並用精簡的正式環境 Canary 冒煙測試確認線上基礎設施接線無誤。
