---
title: "分散式鎖、Fencing Token 與時鐘"
---

**你會學到：** 為什麼天真的 Redis `SET NX PX` 鎖定在 Garbage Collection（GC）暫停與網路延遲下會失效、儲存層如何用單調遞增的 fencing token 擋下殭屍寫入、何時該用 etcd、Raft 或 PostgreSQL advisory lock 做 leader election 與排程去重、為什麼牆上時鐘（`Date.now()`）在跨主機時不可信，以及如何在 Continuous Integration（CI）中測試 fencing 機制。

當服務開始跑多個副本，團隊最先伸手去拿的協調工具往往是分散式鎖：「同一時間只能有一個 worker 對這筆訂閱扣款」或「只能有一個副本跑夜間結帳排程」。直覺做法是在 Redis 執行 `SET lock:sub-42 worker-1 NX PX 10000` 就收工。如果鎖的目的只是**效率**（避免重複做一件就算重做也安全的工作），Redis 租約完全沒問題；但如果目的是**正確性**（避免重複扣款或資料損毀），沒有 fencing 的租約就是一顆定時炸彈。

## 為什麼天真的 Redis `SET NX PX` 鎖會失靈

帶有 Time-To-Live（TTL）租約的鎖，前提是持有者一定會在租約到期前做完。但在真實分散式系統裡，一個行程完全可能沒有當機卻凍結好幾十秒：Stop-The-World Garbage Collection（GC）暫停、Virtual Machine（VM）即時遷移、Kubernetes 的 Central Processing Unit（CPU）節流，或短暫的網路分區。

追蹤一次 10 秒租約的實際經過：

1. **Client 1** 取得 `lock:sub-42`，TTL 為 10 秒（`t = 0s`）。
2. **Client 1** 就在準備寫入資料庫前一刻遇到 15 秒的 GC 暫停（`t = 1s`）。
3. Redis 租約到期失效（`t = 10s`）。
4. **Client 2** 順利取得 `lock:sub-42`（`t = 11s`），並把新的帳單狀態寫進 PostgreSQL（`t = 12s`）。
5. **Client 1** 醒了過來（`t = 16s`），深信自己仍握著鎖，於是把過時的資料覆寫回 PostgreSQL——或者對顧客扣款第二次。

就算 Client 1 在寫入前多問一次「我還握著鎖嗎？」，暫停依然可能發生在*檢查之後、寫入之前*，或者封包在網路緩衝區裡滯留了兩秒。靠背景 watchdog 續租只能降低發生機率，無法根除競爭；而在 Redis 非同步主從切換期間，新主節點甚至可能還沒複寫到這把鎖，讓兩個 client 同時拿到同一把鎖。

## Fencing Token：讓儲存層親自把關互斥性

正如 Martin Kleppmann 在討論分散式鎖的經典分析中指出的，光靠鎖服務本身無法阻止一個暫停後醒來的「殭屍」client 去寫入下游儲存系統。**儲存層本身**必須透過**單調遞增的 fencing token** 主動拒絕過期寫入。

每次鎖服務核發租約時，會同時給出一個嚴格遞增的 64 位元整數 token（`33`、`34`、`35`……）。Client 每次寫入都要把這個 token 一起送過去，儲存引擎只要看到 token 小於自己為該資源記下的最高值，就直接拒收：

```sql
-- 錯誤示範：儲存層盲目相信呼叫端仍握著外部 Redis 鎖
UPDATE subscriptions
SET status = 'charged', billed_through = $2
WHERE id = $1;

-- 正確做法：儲存層原子驗證單調遞增的 fencing token
UPDATE subscriptions
SET status = 'charged',
    billed_through = $2,
    last_fencing_token = $3
WHERE id = $1
  AND last_fencing_token < $3;
```

```ts
// 呼叫端帶入從 etcd 或資料庫序列取得的單調遞增 fencing token
export async function recordCharge(subId: string, billedThrough: Date, fencingToken: bigint) {
  const result = await db.query(
    `UPDATE subscriptions
     SET status = 'charged', billed_through = $2, last_fencing_token = $3
     WHERE id = $1 AND last_fencing_token < $3`,
    [subId, billedThrough, fencingToken.toString()]
  );

  if (result.rowCount === 0) {
    throw new Error(`Fencing token ${fencingToken} rejected: stale lock holder`);
  }
}
```

現在再走一次同樣的 GC 暫停情境：

1. Client 1 拿到 token `33` 後凍結 15 秒。
2. Client 2 拿到 token `34` 並寫入 PostgreSQL（`last_fencing_token` 更新為 `34`）。
3. Client 1 醒來並帶著 token `33` 送出寫入。PostgreSQL 判定 `34 < 33` 為假，更新筆數為零，乾淨俐落地擋下殭屍寫入。

如果下游目標是無法保存 fencing token 的外部 Application Programming Interface（API，例如金流服務商），就必須像 [Transactional Outbox、CDC 與冪等性](/blog/transactional-outbox-cdc-and-idempotency)所說的，改搭配從業務週期推導出的冪等鍵（例如 `charge:sub-42:2027-01`）。

> [!WARNING] 絕對不要誤刪別人的鎖
> 手動釋放 Redis 租約時，絕不可直接執行 `DEL lock:key`。萬一你的租約在暫停期間已經過期，`DEL` 會把 **Client 2** 正在使用的鎖刪掉。務必使用 compare-and-delete 的 Lua script，確認值仍等於自己的唯一持有者 token 才刪除。

## Leader Election 與排程去重

有時你不需要逐筆資料上鎖，而是需要十個副本裡正好只有一個擔任 leader（例如負責分區指派或執行定時結帳掃描）。挑選你已經在維運的最簡單共識機制即可：

| 機制 | 底層保證 | 單調 Fencing Token | 適用情境 |
| --- | --- | --- | --- |
| **etcd / ZooKeeper / Consul** | 3 或 5 節點的 Raft / Zab 共識 | 內建（`revision` / `zxid`） | Kubernetes controller、全服務 leader election、設定租約 |
| **PostgreSQL advisory lock**（`pg_try_advisory_lock`） | 單一主庫 ACID 資料庫 | 搭配租約表裡的 `BIGSERIAL` epoch 欄位 | 已有 PostgreSQL、想做排程去重但不想多架 etcd 的團隊 |
| **唯一資料庫工作表**（`INSERT ... ON CONFLICT DO NOTHING`） | 主鍵唯一性 | 以時間窗作為天然鍵值（`job_name, window_start`） | 每小時或每日定時任務，冪等認領比維持活鎖更乾淨 |
| **單節點 Redis `SET NX PX`** | 記憶體內、非同步複寫 | 無（不可用於正確性保證） | 非關鍵的快取預熱或指標彙整等盡力而為去重 |

對定時排程任務來說，PostgreSQL 裡的一張**唯一工作認領表**（`PRIMARY KEY (job_name, scheduled_minute)`）往往比維持活鎖更乾淨：所有副本同時嘗試 `INSERT` 這一分鐘的紀錄，保證只有一個成功，而且你還免費獲得一份完整的執行稽核日誌。

## 為什麼牆上時鐘不能用來排序分散式事件

另一個隱蔽的協調 bug，是用 `Date.now()` 或 `time.Now()` 來判斷「哪一次寫入比較晚」（Last-Write-Wins，LWW），或跨主機計算鎖定租約是否過期。

每台機器都維護著兩種截然不同的時鐘：

1. **牆上時鐘（wall clock，`Date.now()`）：** 透過 Network Time Protocol（NTP）定期校時。因為 NTP 會微調或跳步修正偏移，牆上時鐘可能**往回跳**好幾毫秒甚至好幾秒，同一個機房裡的兩台伺服器也常相差 10 到 100 毫秒。
2. **單調時鐘（monotonic clock，`performance.now()` / `process.hrtime.bigint()`）：** 在單一機器上保證絕不倒退，適合用來量測本地經過時間與租約期限——但在兩台不同主機之間比較沒有任何意義。

看看用牆上時鐘做 Last-Write-Wins 會發生什麼事：

- 伺服器 A（時鐘快了 40 毫秒）在 `12:00:00.040` 寫入 `status = 'draft'`。
- 伺服器 B（時鐘慢了 20 毫秒）在 30 毫秒後收到使用者的下一次點擊，並在 `12:00:00.010` 寫入 `status = 'published'`。
- 如果資料庫只看牆上時間戳大小來解決衝突，較舊的 `draft` 就會靜默覆寫掉較新的 `published`——使用者的操作憑空消失。

跨節點排序絕對不要依賴牆上時鐘，請改用以下做法：

- **資料庫核發的單調版本號**（`version = version + 1` 搭配樂觀並行控制），適用於單一服務內的實體。
- **邏輯時鐘**——Lamport timestamp、Vector Clock 或 Hybrid Logical Clock（HLC）——適用於沒有單一主節點的分區副本事件排序。
- **單調計時器（`process.hrtime.bigint()`）**，專門用來量測本地經過時間（例如檢查本地租約或[請求逾時](/blog/timeouts-retries-jitter-and-retry-storms)是否到期）。

## 在 CI 中驗證

協調型 bug 很難靠人工手動重現，但在 CI 裡可以決定性地模擬出來：

1. **殭屍寫入 fencing 測試。** 先取得 fencing token `1`，再取得 token `2` 並完成寫入，最後重播攜帶 token `1` 的遲到寫入；斷言儲存層拒絕 token `1` 且保留 token `2` 的狀態。
2. **Compare-and-delete 釋放鎖測試。** 以持有者 A 取得 Redis 鎖，接著由持有者 B 覆蓋（模擬過期接管），再呼叫持有者 A 的 `release()`，斷言持有者 B 的鎖依然存在。
3. **模擬時鐘偏移單元測試。** 在 CI 中為衝突解決與租約到期輔助函式注入可控時鐘，執行中途將牆上時鐘往回撥 5 秒，斷言逾時邏輯只依賴單調時鐘，而寫入順序只依賴實體版本號而非 `Date.now()`。

> [!PRINCIPLE] 核心原則
> 正確性永遠不要寄託在沒有 fencing 的鎖或遠端牆上時鐘。在儲存層強制驗證單調遞增的 fencing token，用共識租約或唯一資料庫工作表處理 leader election，並以單調計時器與邏輯版本號取代 `Date.now()`。
