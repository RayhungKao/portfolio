---
title: "分散式快取、快取雪崩與熱點 Key"
---

**你會學到：** cache-aside、write-through 與 write-behind 在故障模式上的差異、如何用 singleflight 請求合併、Time-To-Live（TTL）抖動與機率性提早過期擋下快取雪崩、如何用 Level-1（L1）行程內快取與 key 分片撐住熱點 key、如何安全處理快取失效，以及如何在 Continuous Integration（CI）中驗證快取行為。

在 PostgreSQL 前面加一層 Redis 看起來像免費的效能紅利——直到某個熱門 key 在尖峰時段到期，2,000 個請求在同一個 50 毫秒內同時 miss，資料庫的 CPU 瞬間從 18% 飆到 100%。分散式快取不只是加速層，它是狀態的第二份副本，帶著自己獨有的故障模式、延遲尖峰與一致性異常。

## Cache-aside、Write-through 與 Write-behind 的取捨

在調整 key 設計之前，先挑選符合你的持久性與一致性需求的寫入策略：

| 策略 | 讀取路徑 | 寫入路徑 | 優點 | 故障與一致性風險 |
| --- | --- | --- | --- | --- |
| Cache-aside（延遲載入） | 先讀快取；miss 時查資料庫並回填快取 | 先寫資料庫，再刪除（失效）快取 key | 簡單；只快取真正被讀到的資料；對快取故障容忍度高 | 冷啟動延遲；過期時容易觸發雪崩；同時 miss 與寫入可能競爭 |
| Write-through（穿透寫入） | 讀快取（幾乎總是熱的） | 同步寫入快取與資料庫後才回應 | 寫入後快取立即一致；讀取 miss 較少 | 寫入延遲較高；會快取永遠不會被讀到的冷資料 |
| Write-behind（非同步回寫） | 讀快取 | 立即寫入快取，由背景批次非同步刷回資料庫 | 寫入延遲極低；能吸收寫入突波（計數器、遙測） | 快取節點在刷回前當機會掉資料；排序與重試邏輯複雜 |

對大多數 Software-as-a-Service（SaaS）微服務——使用者個人檔案、方案權限、商品目錄、系統設定——**cache-aside** 搭配寫入後明確刪除 key 是最穩妥的預設值。Write-behind 則留給高流量的計數器或短期分析資料，也就是節點當機丟失幾秒寫入也能接受的場景。

## 擋下快取雪崩（Thundering Herd）

**快取雪崩（cache stampede，又稱 thundering herd）** 發生在一個高流量 key 過期或被驅逐的瞬間：數百個同時進來的請求一起碰到 cache miss，於是把同一條昂貴查詢同時砸向底層資料庫。

```ts
// 錯誤示範：天真的 cache-aside —— 500 個同時 miss 瞬間把 PostgreSQL 打穿
export async function getPricingBad(planId: string) {
  const key = `plan:${planId}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const row = await db.query('SELECT * FROM plans WHERE id = $1', [planId]);
  // 固定 300 秒 TTL 也會在批次預熱後造成集體同時過期
  await redis.set(key, JSON.stringify(row.rows[0]), 'EX', 300);
  return row.rows[0];
}
```

三道互補防線可以在不犧牲新鮮度的前提下消除雪崩：

1. **行程內請求合併（singleflight）。** 當同一個服務副本裡有 100 個請求同時在 Redis miss 了 `plan:pro`，只有**一個** promise 或執行單元真的去查資料庫，其餘 99 個請求共用並等待同一個進行中的 promise。
2. **Time-To-Live（TTL）隨機抖動（jitter）。** 永遠不要在部署或預熱時把所有 key 設成完全一樣的固定 TTL（例如 `300` 秒）。加上隨機抖動——例如 `300 + random(0..60)` 秒——讓過期時間平滑分散，而不是排成整齊的一波同時失效。
3. **機率性提早過期（XFetch）或 stale-while-revalidate。** 在快取內容裡存一個較短的邏輯過期時間，同時給 Redis 一個較長的硬 TTL。當 key 接近邏輯過期點時，一小部分讀取請求會在背景非同步刷新快取，同時立刻回傳稍微舊一點的值——流量永遠不會卡在冷 miss 上。

```ts
// 正確做法：singleflight 請求合併 + TTL 抖動 + 不存在 ID 的負快取
const inflight = new Map<string, Promise<Plan | null>>();

export async function getPricing(planId: string): Promise<Plan | null> {
  const key = `plan:${planId}`;
  const cached = await redis.get(key);
  if (cached !== null) return cached === '__NULL__' ? null : JSON.parse(cached);

  const existing = inflight.get(key);
  if (existing) return existing;

  const loader = (async () => {
    try {
      const { rows } = await db.query('SELECT * FROM plans WHERE id = $1', [planId]);
      const plan = rows[0] ?? null;
      const baseTtl = plan ? 300 : 30; // 短效負快取可防止假 ID 穿透打爆資料庫
      const jitter = Math.floor(Math.random() * Math.max(5, Math.floor(baseTtl * 0.2)));
      await redis.set(key, plan ? JSON.stringify(plan) : '__NULL__', 'EX', baseTtl + jitter);
      return plan;
    } finally {
      inflight.delete(key);
    }
  })();

  inflight.set(key, loader);
  return loader;
}
```

留意那段 30 秒的負快取（`'__NULL__'`）：如果少了它，爬蟲或惡意流量只要不斷查詢不存在的 ID，就會每一次都繞過快取（快取穿透攻擊）直接把請求全打進 PostgreSQL。

## 撐過熱點 Key（Hot Keys）

就算快取命中率高達 100%，單一個**熱點 key（hot key）**——像是爆紅的限時特賣商品、全域 feature flag 設定包或名人個人頁——依然能把單一 Redis 分片打滿。因為 Redis Cluster 會把 key 雜湊到 16,384 個 hash slot，而每個 slot 只屬於一個主分片，所以指向 `config:global` 的每秒 200,000 次 Requests Per Second（RPS）會全部壓在單一 Central Processing Unit（CPU）核心與單張網卡上。

兩種架構模式能打破單一分片瓶頸：

- **在 Redis（L2）前加上 Level-1（L1）行程內快取。** 在每個應用程式副本裡維護一個有上限、短 TTL 的記憶體內 Least Recently Used（LRU）快取（例如 5 到 15 秒、上限 10,000 筆）。熱點 key 直接從本地 RAM 在微秒內回應，幫 Redis 省下 95% 以上的 RPS。如果業務無法接受幾秒內的舊資料，可以搭配 Redis Pub/Sub 失效頻道主動通知各副本清除 L1。
- **熱點 key 分片（key salting）。** 當單一 key 熱到連 L1 預熱都吃不消，或需要比 L1 更強的新鮮度時，可以把同一份值複製到 `N` 個加鹽 key（`product:42#0` 到 `product:42#7`）。讀取時隨機挑一個分片 `0..N-1`，把讀取流量分散到 `N` 台 Redis 叢集節點；寫入時則同步更新或刪除這 `N` 份副本。

> [!WARNING] 別讓快取故障連鎖拖垮資料庫
> 一旦 Redis 無法連線，如果把 100% 的流量天真地全部回退到 PostgreSQL，資料庫幾秒內就會跟著倒下。務必將快取回退與[斷路器及負載卸載](/blog/circuit-breakers-bulkheads-and-load-shedding)搭配使用，只放行底層資料庫真正承受得住的並行量。

## 快取失效與 Read-Your-Own-Writes 一致性

當使用者更新個人資料時，應該**更新**快取還是**刪除**快取 key？幾乎永遠是**在資料庫提交後刪除（失效）**。

直接覆寫快取會引發經典的寫入競爭：請求 A 把 `v1` 寫進 PostgreSQL，請求 B 把 `v2` 寫進 PostgreSQL 並把 `v2` 寫進 Redis，接著稍微延遲的請求 A 才把舊的 `v1` 蓋回 Redis，直到 TTL 過期前所有人都讀到舊資料。改成資料庫提交後直接刪除 key，就能避開這種寫入順序顛倒的問題。

不過，讀寫之間的微小競爭依然存在：讀取者 R 在快取 miss 後從 replica 讀到舊的 `v1`，寫入者 W 提交了 `v2` 並刪除 key，最後讀取者 R 才把舊的 `v1` 寫進 Redis。三個務實護欄能把影響鎖在可控範圍：

1. **永遠設定有上限的 TTL**（例如 5 到 15 分鐘）作為安全網，確保任何舊資料都不會永久殘留。
2. **為不可變快照使用帶版本號的 key。** 當呼叫端已經知道目前版本時，把實體的單調遞增 `version` 放進 key（例如 `plan:pro:v14`），徹底消除原地覆寫的競爭。
3. **Read-your-own-writes 繞過機制。** 使用者修改自己的資料後，回傳一個短效 cookie 或標頭權杖（或在 2 到 5 秒內把該使用者的讀取導向主資料庫），讓操作者立刻看到自己的變更——這也是我們在 [CQRS 投影](/blog/database-per-service-cqrs-and-composition)裡同樣會採用的手法。

## 在 CI 中驗證

快取 bug 很少在功能單元測試裡現形，它們都藏在同時存取與過期邊界裡。請在 CI 中自動化驗證：

1. **Singleflight 並行測試。** 在 CI 裡對冷啟動的 Redis 容器同時發出 50 個 `getPricing('pro')` 請求，斷言底層資料庫查詢只被呼叫過正好一次。
2. **TTL 抖動分佈測試。** 在測試環境寫入 100 個 key，斷言它們在 Redis 裡的 `TTL` 值呈現分散區間而不是同一個整數——並且不存在的 ID 確實拿到短效負快取 TTL。
3. **Redis 斷線降級測試。** 停止或封鎖測試用 Redis 容器，斷言服務能在設定的逾時內（例如 50 毫秒內）完成降級，不會拋出未處理的連線例外或把請求迴圈卡死。

> [!PRINCIPLE] 核心原則
> 把分散式快取當成會隨時消失的加速器，永遠不要當成唯一資料來源。用 singleflight 請求合併、TTL 抖動與 L1 快取保護底層資料庫免於雪崩與熱點衝擊，並優先採用資料庫提交後刪除 key 加上有上限 TTL 的失效策略。
