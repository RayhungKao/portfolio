---
title: "限流與濫用防護：守住算力與帳單，同時不誤傷正常使用者"
---

**你會學到：** 未受限的 API 端點如何演變成服務中斷與天價雲端帳單、如何疊加邊緣層與應用層限流、四個精準限流鍵如何擋掉濫用卻不誤傷正常使用者、Fixed Window／Sliding Window／Token Bucket 演算法比較與無競態的 Redis Lua 寫法、如何防範重試風暴，以及 Redis 斷線時如何依據 CAP 定理決定 fail open 或 fail closed。

**無限制資源消耗（Unrestricted Resource Consumption）** 名列 **OWASP API Security Top 10 第四名（API4:2023）**，也是 [SaaS 威脅地圖](/blog/where-attacks-happen) 上的威脅 #3。它的攻擊目標是**你的運算資源、第三方付費額度與服務可用性**。每一個昂貴或容易被濫用的端點——寄送登入信、驗證密碼、匯出大型 PDF、呼叫 **LLM（Large Language Model，大型語言模型）** API，或代為抓取外部網址——都必須有明確的流量上限。

少了分層限流，三種真實攻擊立刻就會找上門：

- **撞庫與 OTP 暴力破解：** 機器人對 `/auth/login` 與 `/auth/verify` 狂試數萬組外洩帳密或六位數 **OTP（One-Time Password，一次性密碼）**。
- **分散式信箱／簡訊轟炸：** 殭屍網路輪流切換 500 個 IP 呼叫 `POST /auth/magic-link` 指定同一個受害者信箱，耗光你的發信額度並害你的寄信網域被判成垃圾郵件。
- **算力與帳單耗盡：** 客戶寫錯的腳本或惡意迴圈每秒觸發 100 次 `POST /v1/projects/:id/export`，直接吃滿 worker CPU，拖垮同一叢集裡的其他租戶。

## 兩層防線：邊緣層 vs 應用層

限流必須部署在請求路徑上的兩個不同位置（見[邊緣安全層](/blog/edge-security-layer)）：

| 層級 | 執行位置 | 最擅長擋什麼 | 限制 |
| --- | --- | --- | --- |
| **邊緣限流（Edge）** | **CDN（Content Delivery Network）**／**WAF（Web Application Firewall）**／API Gateway | 在封包抵達源站前就低成本丟棄 IP 洪流、`/auth/*` 爆量與爬蟲 | 只看得到 IP 與路徑，看不到已認證的 `tenant_id` 或 JSON body 裡的目標信箱 |
| **應用限流（App）** | API 伺服器 + Redis | 依 `tenant_id`、`key_id`、目標信箱限速，以及針對高耗能任務的權重計費限流 | 請求已進到源站，已消耗 **TLS（Transport Layer Security）** 與解析成本 |

兩層務必疊加：邊緣層在外圍廉價吸收大量垃圾流量，應用層在解析身分與內容後執行符合商業邏輯的公平配額。切記絕不要直接信任用戶端送來的 `X-Forwarded-For`——只從受信任的邊緣標頭（例如 `CF-Connecting-IP`）搭配源站閘門讀取真實 IP。

## 針對「真正被濫用的對象」設計四種限流鍵

只靠一條全域 IP 限流，要嘛擋不住分散式機器人，要嘛把共用同一個企業 **NAT（Network Address Translation）** IP 的 200 人辦公室全部鎖在門外。請拆分四個獨立維度：

1. **Per IP：** 保護未認證路由（`/auth/login`、`/auth/magic-link`、公開預覽頁）。
2. **Per 目標識別碼（Email／手機號碼）：** 保護外寄訊息（例如單一信箱每小時最多 5 封登入信），就算攻擊者出動 500 個 IP 也無法轟炸同一位受害者。
3. **Per `tenant_id` 與 Per `key_id`：** 保護已認證寫入與高耗能背景任務，讓一支失控的 API 腳本被單獨降速，不連累該租戶的網頁操作介面。
4. **全域每日硬上限：** 保護按量計費的第三方服務（發信、簡訊、LLM token），並在用量達 70–80% 時觸發告警，把最壞情況的財務損失封頂。

## 演算法權衡：Fixed Window vs Sliding Window vs Token Bucket

在突發流量下，選對演算法非常關鍵：

- **Fixed Window（固定視窗，例如以 `floor(now / 60)` 計算每分鐘 100 次）：** 最簡單，但有 **2 倍邊界突波漏洞**——攻擊者在 `00:59` 打滿 100 次、緊接著在 `01:00` 再打 100 次，兩秒內灌進 200 筆請求。
- **Sliding Window（滑動視窗）：** 依經過時間比例加權上一個視窗的計數（`prev_count * (1 - elapsed_ratio) + curr_count`），只要兩個 Redis key 就能消除邊界突波，控速平滑準確。
- **Token Bucket（權杖桶）：** 以固定速率補充權杖，最高累積到 `burst` 容量。非常適合 SaaS API——既允許合法前端在開啟儀表板時瞬間發出 15 個併發請求，又能嚴格壓住長期平均吞吐量。

### 壞例子 vs 正確寫法：避免 Redis 併發競態

常見錯誤是分兩次網路往返先 `GET` 再 `INCR`。在 50 個併發請求同時抵達時，全部都會讀到 `count = 9` 才各自寫入 `10`，讓 50 筆全部穿過上限為 10 的限流：

```ts
// 壞例子：非原子性的 GET + INCR，在高併發下會被大量穿透
const current = Number((await redis.get(key)) ?? 0);
if (current >= limit) return { allowed: false };
await redis.incr(key);
```

把檢查與遞增包進單一 **Redis Lua 腳本**裡原子執行（Redis 會單執行緒依序跑完每段 Lua 腳本，不會交錯）：

```ts
// 正確寫法：單次 Redis 往返完成原子計數與過期時間設定
const LUA_RATE_LIMIT = `
  local current = redis.call('INCR', KEYS[1])
  if current == 1 then
    redis.call('PEXPIRE', KEYS[1], ARGV[1])
  end
  local ttl = redis.call('PTTL', KEYS[1])
  return { current, ttl }
`;

export async function checkRateLimit(key: string, limit: number, windowMs: number) {
  const [count, ttlMs] = (await redis.eval(
    LUA_RATE_LIMIT,
    1,
    key,
    String(windowMs),
  )) as [number, number];
  const retryAfterSec = Math.max(1, Math.ceil(ttlMs / 1000));
  return { allowed: count <= limit, remaining: Math.max(0, limit - count), retryAfterSec };
}
```

## HTTP `429`、`Retry-After` 與防範重試風暴

超過上限時，務必回傳 **`429 Too Many Requests`** 並附上秒數型 `Retry-After` 標頭（可再補上 IETF `RateLimit-*` 標頭）：

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 42
Content-Type: application/json

{"error": "rate_limit_exceeded", "retry_after_seconds": 42}
```

如果回傳 `500` 或省略 `Retry-After`，就會引爆**重試風暴（Retry Storm）**：善意的 SDK 與背景任務會以為是短暫故障而在迴圈裡立刻重試，把流量放大 10 倍，把小波動變成自我造成的當機。搭配自家 SDK 內建的**指數退避加隨機抖動（Exponential Backoff with Jitter）**，就能讓被限流的用戶端自然錯開重試時間。

## 維運權衡：CAP 定理下的 Fail Open vs Fail Closed

依據 **CAP 定理（Consistency 一致性、Availability 可用性、Partition tolerance 分區容錯）**，當網路分區或故障切換讓 API 暫時連不上 Redis 時，限流檢查無法同時保有全域一致性與 100% 可用性，必須依端點風險明確取捨：

- **Fail open（優先可用性——多數一般 API 的預設選擇）：** 當 Redis 逾時（務必設短逾時如 50–100 ms 避免拖死請求），放行請求、累加異常指標並發出高優先告警。短暫的 Redis 重啟絕不該讓整個 SaaS 對付費客戶停擺——何況邊緣層限流仍在門口把關。
- **Fail closed（優先一致性——僅限高風險關卡）：** 回傳 `503 Service Unavailable` 拒絕處理，只用在「放行可能造成不可逆損失」的端點，例如 OTP／密碼暴力破解關卡、嚴格的第三方費用上限（LLM／簡訊）與憑證撤銷檢查。

## 把一次性計數器與永久計費額度分開

限流計數器放在 Redis 並加上短 **TTL（Time to Live，存活時間）**，重啟遺失也無傷大雅。**計費紀錄與每月方案額度**則必須寫成 PostgreSQL 的持久化資料列，確保快取清空絕不會抹掉客戶的用量歷史或影響請款。

## 在 CI 裡驗證限流與斷線降級行為

在 CI 加入兩項端對端測試：

1. **上限與標頭斷言：** 對套用測試限額的端點（`POST /v1/projects`）連續送出 `N + 1` 筆請求，斷言前 `N` 筆成功、第 `N + 1` 筆回傳 `429` 且帶有正整數 `Retry-After` 標頭。
2. **Redis 故障注入測試：** 讓測試 worker 指向無法連線的 Redis 埠，斷言一般讀取路由 **fail open**（回 `200 OK` 並輸出告警日誌），而 OTP 驗證路由 **fail closed**（回 `503 Service Unavailable`）。

> [!PRINCIPLE] 核心原則
> 在邊緣層廉價擋掉洪流、在應用層用原子 Redis 計數器依 IP／目標對象／`tenant_id` 公平限速、用 `429` 與 `Retry-After` 避免重試風暴，並依 CAP 定理為每個端點明確決定 fail open 或 fail closed。
