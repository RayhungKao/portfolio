---
title: "模組化單體與微服務"
---

**你會學到：** 什麼時候把模組化單體（modular monolith）拆成微服務（microservices）才真正划算（以及什麼時候反而拖慢速度）、Conway's Law 與 inverse Conway maneuver 如何影響架構、每多一道服務邊界會付出哪些維運成本，以及正式環境的微服務參考架構如何標出每一個分散式故障面。

大多數工程團隊問「我們該用微服務嗎？」時，常把它當成單體架構的技術升級。其實不是。微服務是一種組織與擴充上的取捨：你用同一行程內的函式呼叫和單一資料庫交易，去換取獨立部署、隔離的故障範圍，以及各自水平擴充的能力。如果你的團隊規模、流量落差或合規隔離需求還沒到那個程度，太早拆服務只是把原本很快的本機重構，換成網路延遲、局部故障與分散式除錯。

## 為什麼多數團隊太早拆服務

**單體架構（monolith）** 指的是一個單一可部署的單位，不代表程式碼一定亂成一團。**模組化單體（modular monolith）** 維持單一部署產物與單一資料庫叢集，但在內部嚴格強制模組邊界、清楚的公開介面，以及各領域獨立的 schema。**微服務（microservices）** 則再往前一步：每個領域在自己的行程裡執行、擁有自己的私有資料庫，彼此只能透過網路上的 Application Programming Interface（API）或非同步事件溝通。

| 面向 | 模組化單體 | 微服務 |
| --- | --- | --- |
| 部署單位 | 單一產物、單一 Continuous Integration / Continuous Delivery（CI/CD）流程 | 每個服務各自擁有獨立產物與發布節奏 |
| 內部溝通 | 同行程內的方法呼叫（奈秒級、編譯期檢查） | 網路 Remote Procedure Call（RPC）或訊息佇列（毫秒級、可能失敗） |
| 資料一致性 | 本機 Atomicity, Consistency, Isolation, Durability（ACID）交易 | 最終一致性、Saga 與 Transactional Outbox |
| 擴充粒度 | 整個應用程式一起擴充 | 熱點服務（例如 Inventory 或 Checkout）各自獨立擴充 |
| 維運成本 | 單一執行環境、單一日誌流、本機除錯單純 | 服務探索、分散式追蹤、合約測試、mutual Transport Layer Security（mTLS） |

拆成微服務在四種具體情境下才真正划算：

- **獨立的團隊開發速度。** 多個以業務流對齊的團隊（通常是 30 位以上工程師、4 個以上團隊）不斷在共用發布列車、合併衝突或互相綁死的資料庫 migration 上互相卡住。
- **不對稱的擴充或硬體需求。** 一個 Software as a Service（SaaS）平台的圖片處理 worker 需要 Graphics Processing Unit（GPU），尖峰時要暴增到 200 個副本；而它的 Billing 服務只需要兩個高記憶體副本與嚴格的稽核日誌。
- **爆炸半徑與合規隔離。** Payment Card Industry Data Security Standard（PCI DSS）相關負載或多租戶密鑰必須放在鎖定的網路區段裡，搭配獨立的 Identity and Access Management（IAM）角色與稽核邊界。
- **獨立的技術生命週期。** Python 的機器學習推論服務與 Go 的高流量資料接收閘道，需要不同的執行環境、記憶體特性與升級排程。

反過來說，如果一間六人新創在產品還沒找到市場契合度之前就拆出八個服務，反而會很痛。每一次領域調整都要跨三個 pull request、兩次向後相容的 schema migration，以及一場協調好的發布流程。你付出了全額的維運成本，卻還沒拿到組織規模帶來的紅利。

## Conway's Law 與 inverse Conway maneuver

1967 年，Melvin Conway 觀察到：組織設計出來的系統結構，往往會反映組織內部的溝通路徑。如果單一平台團隊管著共用資料庫，而三個功能團隊在上面開發功能，你的「微服務」很快就會退化成**分散式單體（distributed monolith）**：每次上功能還是得讓所有服務一起協調部署，因為它們共用資料表與發布關卡。

**inverse Conway maneuver** 則是反過來先設計好團隊拓撲，讓理想的系統架構自然長出來：

1. **每個以業務流對齊的團隊負責一個有邊界的領域。** Orders 團隊負責 Orders 服務、它的私有資料庫、它的 Service Level Objective（SLO），以及它的 on-call 輪值。
2. **消除共用資料庫的所有權。** 沒有團隊可以直接對其他團隊的資料表下 `SELECT` 或 `JOIN`；跨領域資料只能透過有版本控管的 API 或發布的事件流動。
3. **投資一層精簡的平台基礎。** 在服務數量倍增之前，先把日誌、指標、CI 範本與部署流程標準化，功能團隊才不會為每個服務重造一次基礎設施。

沒有團隊獨立性，微服務只會給你兩邊最糟的結果：網路呼叫的延遲，加上單體式的發布協調。關於團隊邊界與遷移順序如何搭配，請見[從單體遷移與團隊拓撲](/blog/migrating-from-monolith-and-team-topology)。

## 微服務參考架構與故障面地圖

一旦決定拆服務，架構圖上兩個方塊之間的每一個箭頭，都會變成不可靠的網路跳點。下圖呈現本系列貫穿全篇的五層參考架構——從用戶端入口、邊緣路由、東西向服務呼叫、私有資料庫，到非同步事件匯流排——並標出分散式系統真正會出事的位置。

![Microservices reference architecture](diagram:microservices-reference-architecture)

從左到右看這張圖，會發現每一層都帶來不同的故障面：

1. **南北向入口（Edge、API Gateway、Backend for Frontend）。** 突發流量或 Distributed Denial of Service（DDoS）攻擊會先打在這一層。如果沒有 rate limiting、驗證卸載與 load shedding，流量尖峰會瞬間灌爆所有下游服務。詳見[API Gateway、BFF 與 Service Mesh](/blog/api-gateway-bff-and-service-mesh)。
2. **領域服務（東西向 mTLS）。** Orders、Inventory 與 Payments 之間透過加密且驗證身分的連線溝通。當 Inventory 在高負載下變慢時，Orders 端如果做單純的同步重試，會把流量放大好幾倍，引發**連鎖故障（cascading failure）**與重試風暴。詳見[逾時、重試、Jitter 與重試風暴](/blog/timeouts-retries-jitter-and-retry-storms)與[熔斷器、隔艙與負載卸載](/blog/circuit-breakers-bulkheads-and-load-shedding)。
3. **每個服務獨立資料庫（Database-per-Service）。** 每個服務各自擁有私有資料儲存——Orders 與 Payments 用 PostgreSQL，Inventory 用 Redis 搭配主資料庫。零共用資料庫代表跨服務流程無法使用單一 ACID 交易，必須仰賴 Transactional Outbox 與 Saga。詳見[每個服務獨立資料庫、CQRS 與資料組合](/blog/database-per-service-cqrs-and-composition)與[Saga 模式與補償動作](/blog/saga-pattern-and-compensating-actions)。
4. **非同步匯流排與可觀測性。** 像 Apache Kafka 或 Amazon Simple Queue Service（SQS）這類訊息代理可以把服務解耦並吸收流量尖峰，但也帶來重複投遞、讓消費者不斷當機的毒丸訊息（poison pill），以及跨非同步跳點遺失追蹤上下文的問題。詳見[非同步訊息、佇列、串流與 DLQ](/blog/async-messaging-queues-streams-and-dlq)與[分散式可觀測性、OpenTelemetry 與追蹤](/blog/distributed-observability-otel-and-tracing)。

正式環境裡幾乎所有微服務事故，追根究柢都落在四種根本故障模式之一：**流量尖峰**（無上限佇列耗盡執行緒或連線）、**網路分割**（伺服器其實已經寫入成功，請求卻逾時）、**節點當機**（進行中的狀態在流程半途遺失），以及**分散式資料偏移**（兩個服務對一筆訂單是否已付款或已保留庫存看法不一致）。

## 錯誤示範與修正：在拆服務前先強制模組邊界

走向微服務最安全的路徑，是先從內部接縫已經夠乾淨的模組化單體出發。如果你的單體允許任意跨模組匯入，或是直接跨表 SQL JOIN，日後要把其中一個服務抽出來時，就會變成高風險的重寫。

**錯誤示範：** `orders` 模組直接匯入 `inventory` 的內部資料庫 repository 與資料表，造成隱形耦合，只要其中一個模組搬到獨立行程就會壞掉。

```ts
// Bad: orders reaches directly into inventory's internal repository and tables
import { inventoryDb } from '../inventory/internal/db.ts';
import { deductStockRow } from '../inventory/internal/stockRepo.ts';

export async function placeOrder(orderId: string, sku: string, qty: number) {
  // Cross-domain SQL transaction coupled to another module's private schema
  return inventoryDb.transaction(async (tx) => {
    await deductStockRow(tx, sku, qty);
    await tx.query(
      'INSERT INTO orders (id, sku, qty, status) VALUES ($1, $2, $3, $4)',
      [orderId, sku, qty, 'CONFIRMED']
    );
  });
}
```

**修正寫法：** 每個模組只對外暴露精簡、有版本的公開介面（`index.ts`），搭配明確的請求／回應 Data Transfer Object（DTO）與冪等鍵（idempotency key）。在內部，`orders` 只寫入自己的 schema，並透過介面呼叫 `inventory`；未來只要把這個介面的同行程實作換成 HTTP 或 gRPC client，完全不用重寫商業邏輯。

```ts
// Fixed: orders depends only on InventoryPort, never on inventory's database
export interface InventoryPort {
  reserveStock(input: {
    idempotencyKey: string;
    sku: string;
    qty: number;
  }): Promise<{ reservationId: string }>;
}

export async function placeOrder(
  deps: { ordersRepo: OrdersRepo; inventory: InventoryPort },
  cmd: { orderId: string; sku: string; qty: number }
) {
  const { reservationId } = await deps.inventory.reserveStock({
    idempotencyKey: `order:${cmd.orderId}`,
    sku: cmd.sku,
    qty: cmd.qty,
  });

  return deps.ordersRepo.createConfirmedOrder({
    orderId: cmd.orderId,
    sku: cmd.sku,
    qty: cmd.qty,
    reservationId,
  });
}
```

看看這次重構做到了什麼：即使兩個模組現在還部署在同一個執行檔裡，它們之間的接縫已經遵守資料所有權、明確合約與冪等性。等團隊規模或擴充需求真的需要抽離時，只要把同行程的 `InventoryPort` 換成網路 client 並接上 Saga 流程即可。

## 在 CI 中驗證架構邊界

只寫在 wiki 上的架構規則，通常過一個 sprint 就會失效。請在 Continuous Integration（CI）中用依賴檢查工具自動把關，例如 TypeScript/JavaScript 的 `dependency-cruiser` 或 Java/Kotlin 的 ArchUnit，讓任何 pull request 都無法偷偷重新引入跨模組的內部匯入。

```json
{
  "forbidden": [
    {
      "name": "no-cross-module-internals",
      "severity": "error",
      "comment": "Modules may only import another module's public index.ts contract.",
      "from": { "path": "^src/modules/([^/]+)/" },
      "to": {
        "path": "^src/modules/(?!$1/)[^/]+/internal/",
        "pathNot": "^src/modules/[^/]+/index\\.ts$"
      }
    },
    {
      "name": "no-circular-module-deps",
      "severity": "error",
      "from": { "path": "^src/modules/" },
      "to": { "circular": true }
    }
  ]
}
```

把 `npx depcruise src/modules --config .dependency-cruiser.cjs` 設成必過的 pull request 檢查，再搭配 schema 所有權檢查，確認每個模組的 migration 只會改動自己的資料庫 schema。如果一個團隊在模組化單體裡都守不住邊界，拆成微服務只會把編譯期耦合變成執行期事故。

> [!WARNING] 維運成本警語
> 千萬不要單純為了「程式碼乾淨」而抽出微服務。乾淨的程式碼來自強制執行的模組邊界與自動化 CI 檢查；微服務會增加網路跳點、分散式故障模式與維運負擔，只有在需要獨立部署、獨立擴充或故障隔離時才值得付出。

> [!PRINCIPLE] 核心原則
> 先從在 CI 裡嚴格強制領域邊界與私有資料所有權的模組化單體開始；唯有當團隊自主性、不對稱擴充或爆炸半徑隔離足以抵銷分散式維運成本時，才把微服務抽出來。
