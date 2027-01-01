---
title: "Saga 模式與補償動作"
---

**你會學到：** 為什麼 Two-Phase Commit（2PC）在獨立服務間難以運作、何時該選 choreography 或 orchestration 類型的 Saga、如何設計 pivot transaction、semantic lock 與冪等的補償動作、如何處理無法撤銷的副作用，以及如何在 Continuous Integration（CI）中驗證 Saga 的失敗路徑。

在單一資料庫裡，一個包含「預扣庫存、請款、確認訂單」的結帳流程，可以包在同一個 Atomicity, Consistency, Isolation, Durability（ACID）交易裡。只要刷卡失敗，`ROLLBACK` 就會把庫存預扣撤銷得一乾二淨，彷彿從沒發生過。可是一旦每個能力都擁有自己的[獨立資料庫](/blog/database-per-service-cqrs-and-composition)，這條單一資料庫交易就消失了。你面對的是三個各自獨立的儲存系統，以及隨時可能掉封包或卡頓的網路。

## 為什麼 Two-Phase Commit 在微服務裡會失靈

教科書處理分散式交易的經典答案是 **Two-Phase Commit（2PC）**，常見於 eXtended Architecture（XA）標準。協調者先要求所有參與者執行 `PREPARE`（寫入 Write-Ahead Log 並鎖住資料列），等所有人回報同意後，再發送 `COMMIT` 或 `ABORT`。

但在微服務架構裡，2PC 會因為四個現實原因而崩潰：

1. **協調者故障導致無限期阻塞。** 如果參與者回報 `PREPARED` 之後、協調者廣播 `COMMIT` 之前協調者當機，參與者就必須一直握著資料庫鎖定直到協調者恢復。一筆卡住的結帳，會把其他所有買家的庫存資料列一起鎖死。
2. **延遲與可用性雪崩。** 每次提交都要跨所有參與者跑兩趟網路往返。就算三個服務各自有 99.9% 的可用性，跨三者的同步 2PC 交易可用性就會降到 99.7%——而且只要任一個參與者變慢，就會把所有同儕的鎖定時間一起拉長。
3. **異質儲存與外部 API。** 現代系統橫跨 PostgreSQL、DynamoDB、Elasticsearch 以及 Stripe 等第三方金流閘道。外部 Representational State Transfer（REST）Application Programming Interface（API）根本不支援 XA `PREPARE`。
4. **緊密的時間耦合。** 2PC 強迫所有參與服務在同一時間點都在線上，這直接違背了團隊當初拆分微服務的核心目的之一。

## Saga 模式：本地交易加上補償動作

**Saga** 用一連串本地交易取代單一分散式 ACID 交易。每一步都立刻在自己的資料庫提交，並發布事件或回傳結果來觸發下一步。如果第 3 步失敗，Saga 無法讓資料庫做 rollback——前面的提交早就對外可見了。取而代之的是，它會依照相反順序執行**補償動作（compensating actions）**，在語意上撤銷第 2 步與第 1 步。

![Transactional Outbox and Saga compensation](diagram:microservices-saga-outbox)

注意這裡在隔離性上的根本轉變：跟 ACID 不同，Saga **沒有自動隔離性**（ACID 裡的「I」不見了）。當 Saga 還在跑的時候，其他請求看得到處於 `PENDING` 狀態的訂單，或是暫時被預扣的庫存。這正是為什麼明確的狀態建模如此關鍵。

### Choreography 與 Orchestration 的取捨

協調 Saga 步驟有兩種方式：

| 面向 | Choreography（事件驅動協作） | Orchestration（集中式編排） |
| --- | --- | --- |
| 協調方式 | 每個服務各自監聽領域事件，做完後發出下一個事件 | 由專屬的編排器（狀態機或 Temporal 這類工作流引擎）下達每一步指令 |
| 可見度 | 散落在多個服務的 repository 裡，難以一眼看清完整流程 | 完整的工作流定義與持久化執行歷史集中在同一個地方 |
| 耦合度 | 不依賴中央控制器，但容易不知不覺長出循環事件依賴 | 編排器需要認識參與者，但各參與者本身保持單純且可重用 |
| 錯誤處理與逾時 | 很難實作單一步驟的期限控管與複雜重試策略 | 原生支援計時器、指數退避重試與結構化補償迴圈 |
| 適用情境 | 2 到 3 步、責任線性清楚的簡單流程 | 包含分支、逾時與多步驟補償的商業流程（結帳、開通、退款管線） |

對於涵蓋庫存、付款、紅利點數與物流的結帳流程，orchestration 在可維護性上幾乎總是勝出。Choreography 在只有兩個服務時看起來很清爽，但到了第五個服務往往會變成「彈珠台架構」——不翻遍六個 repository，沒人說得準哪個事件會觸發哪個補償。

## 步驟分類、Pivot Transaction 與 Semantic Lock

Saga 裡的每一個步驟，都可以歸類成三種角色之一：

1. **可補償交易（Compensable transactions）：** 位於「不可回頭點」之前、可在語意上撤銷的步驟——例如 `reserveStock` 對應 `releaseStock`，或是 `authorizeCard` 對應 `voidAuthorization`。
2. **樞紐交易（Pivot transaction）：** 決定成敗的單一關鍵步驟。如果樞紐步驟失敗，就補償前面所有步驟；如果樞紐步驟成功，Saga 就**必須**一路往前推進到完成——例如 `capturePayment`。
3. **可重試交易（Retriable transactions）：** 位於樞紐步驟之後、保證透過重試最終會成功的步驟——例如 `createShipmentLabel` 或 `sendReceiptEmail`。

### 補足缺少的隔離性：Semantic Lock

因為本地交易會立刻提交，兩個同時發生的請求可能會在執行中的狀態上互撞。假設訂單剛以 `PENDING` 狀態建立，Saga 正在預扣庫存並刷卡；如果沒有防護，使用者在中途按下「取消」或修改收件地址，就會與請款步驟發生競爭條件。

**Semantic lock（語意鎖）** 是由第一個本地交易寫入的應用程式層狀態旗標（如 `PENDING_APPROVAL`、`RESERVING`、`CANCELLING`），用來告訴其他操作「這筆資料正由某個 Saga 掌控中」。其他端點會檢查這個狀態，遇到衝突的修改就回傳 HTTP `409 Conflict`，或排入佇列等 Saga 進入終態（`CONFIRMED` 或 `CANCELLED`）再處理。

```sql
-- 錯誤示範：Saga 還在執行中就直接覆寫訂單資料
UPDATE orders
SET shipping_address = $2
WHERE id = $1;

-- 正確做法：透過狀態檢查與樂觀鎖版本號落實 semantic lock
UPDATE orders
SET shipping_address = $2,
    version = version + 1
WHERE id = $1
  AND status = 'CONFIRMED'
  AND version = $3;
```

如果更新筆數為零，呼叫端就知道訂單仍被進行中的 Saga 鎖住（或已被修改），能乾淨地拒絕這次變更。

## 撰寫具備冪等性的補償動作

網路會遺失回應封包。編排器送出 `releaseStock(reservationId)` 後可能等到逾時，但 Inventory 服務其實已經把庫存釋放完了。當編排器重試時，補償動作**必須**具備冪等性，而且就算正向步驟還沒抵達也必須安全運作（這類「補償比正向先到」的競爭又稱為空補償 empty compensation）。

```ts
// 錯誤示範：不具冪等性的補償，重試時會把庫存加回兩次
export async function releaseStockBad(sku: string, qty: number) {
  await db.query('UPDATE inventory SET available = available + $1 WHERE sku = $2', [qty, sku]);
}

// 正確做法：以 reservationId 確保冪等，同時處理空補償
export async function releaseStock(reservationId: string) {
  return db.transaction(async (tx) => {
    const res = await tx.query(
      `SELECT sku, qty, status FROM stock_reservations WHERE id = $1 FOR UPDATE`,
      [reservationId]
    );

    if (res.rowCount === 0) {
      // 正向請求尚未到達：先寫入 tombstone，讓遲到的預扣請求被直接拒絕
      await tx.query(
        `INSERT INTO stock_reservations (id, sku, qty, status)
         VALUES ($1, 'TOMBSTONE', 0, 'CANCELLED') ON CONFLICT (id) DO NOTHING`,
        [reservationId]
      );
      return { status: 'compensated_empty' };
    }

    const row = res.rows[0];
    if (row.status === 'RELEASED' || row.status === 'CANCELLED') {
      return { status: 'already_compensated' };
    }

    await tx.query(`UPDATE inventory SET available = available + $1 WHERE sku = $2`, [row.qty, row.sku]);
    await tx.query(`UPDATE stock_reservations SET status = 'RELEASED' WHERE id = $1`, [reservationId]);
    return { status: 'released' };
  });
}
```

當補償先於遲到的正向請求抵達時先寫入 tombstone，能避免資源懸掛：就算過時兩秒的 `reserveStock(reservationId)` 封包稍後才到，`stock_reservations(id)` 的主鍵唯一限制也會立刻擋下它。

## 處理無法補償的副作用

現實世界有些動作無法撤銷：你沒辦法收回已經寄出的信、沒辦法把已經寄出的實體包裹變回來，也沒辦法撤回已經送出的客戶 webhook。務必把不可補償的動作放在**樞紐交易之後**當成可重試步驟，絕不要放在樞紐之前。

如果某個副作用必須提早發生——例如先圈存客戶的信用卡額度——就把它拆成可撤銷的第一步（`authorize`，補償為 `void`）以及不可逆的樞紐步驟（`capture`）。若外部系統在晚期失敗後真的無法撤銷，就改設計業務層級的正向補救（例如開立退款折讓單或補寄取消通知），並將預期外的終端失敗導向 [Dead Letter Queue（DLQ）](/blog/async-messaging-queues-streams-and-dlq) 搭配維運告警。

## 在 CI 中驗證

Saga 的 bug 很少出現在順利路徑上，而是躲在第 3 步失敗、重試與逾時之間。CI 管線應該自動驗證這些路徑：

1. **決定性狀態機測試。** 如果你使用編排器（或 Temporal 工作流），在 CI 中跑決定性重播測試，依序在第 `1..N` 步注入失敗，斷言補償動作嚴格依照反序執行。
2. **補償端點的故障與重複注入。** 強制每個補償端點連續回傳兩次 `503 Service Unavailable`，或把同一筆請求重複送三次，驗證庫存數量與帳本餘額依然分毫不差。
3. **空補償競爭測試。** 在整合測試中刻意先呼叫 `releaseStock(id)` 再呼叫 `reserveStock(id)`，斷言遲到的預扣會被拒絕而不會洩漏庫存。

> [!PRINCIPLE] 核心原則
> 用本地交易加上反向補償的 Saga 取代分散式 2PC 鎖定。把不可逆的副作用放在樞紐交易之後，用 semantic lock 保護執行中的資料，並確保每一個正向與補償步驟都具備冪等性。
