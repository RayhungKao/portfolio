---
title: "分散式謬誤、CAP 與 PACELC"
---

**你會學到：** 分散式運算的八大謬誤在現代雲端與 Kubernetes 堆疊裡怎麼顯現、Consistency, Availability, and Partition tolerance（CAP）定理與 Partition, Availability, Consistency, Else, Latency, Consistency（PACELC）定理如何套用在真實的網路分割、封包遺失、Garbage Collection（GC）暫停與節點當機上、每個服務該怎麼在 Consistency over Availability（CP）與 Availability over Consistency（AP）之間做取捨，以及如何在 Continuous Integration（CI）裡測試分割行為。

在單一行程裡，函式呼叫不是回傳結果，就是丟出例外。跨過網路後，第三種結果會主導正式環境事故：**未知（unknown）**。請求逾時時，你無從分辨遠端伺服器是沒收到、寫到一半當機、卡在 GC 暫停，還是已寫入成功卻在半路掉包。設計微服務，就是在為這種不確定性做設計。

## 現代雲端與 Kubernetes 堆疊裡的八大謬誤

1990 年代，Peter Deutsch 與 Sun Microsystems 的同事整理出**分散式運算的八大謬誤**。託管雲端網路與 Kubernetes 叢集把底層硬體藏了起來，讓工程師誤以為這些問題早就解決了。事實上，這八條至今每一條都在製造正式環境事故：

| 謬誤 | 在現代 Kubernetes／雲端堆疊裡會出什麼事 |
| --- | --- |
| 1. 網路是可靠的 | Availability Zone（AZ）局部降級、conntrack 資料表耗盡、Virtual Private Cloud（VPC）掉包，都會讓 Transmission Control Protocol（TCP）socket 默默卡死。 |
| 2. 延遲為零 | 跨 AZ 跳點會多出 1–3 毫秒；Service Mesh sidecar、Transport Layer Security（TLS）交握與長尾延遲放大，會把十次連續呼叫拖成好幾秒。 |
| 3. 頻寬是無限的 | 無上限的 JSON payload、高頻輪詢與跨 AZ 傳輸費用，會塞滿頻寬並讓雲端帳單暴增。 |
| 4. 網路是安全的 | 叢集裡只要有一個 pod 被攻破，就能直連所有沒設防的內部服務，除非用 mutual Transport Layer Security（mTLS）與 NetworkPolicy 落實零信任。 |
| 5. 拓撲不會改變 | 自動擴充、滾動部署與 Spot 執行個體回收每分鐘都在換 Internet Protocol（IP）位址；寫死主機名稱或過期的 Domain Name System（DNS）快取一定會壞。 |
| 6. 只有一位管理員 | 雲端供應商、第三方金流閘道與內部平台團隊各自獨立升級，不會替你協調維護時段。 |
| 7. 傳輸成本為零 | 序列化（JSON／Protobuf）、TLS 加解密與 sidecar 代理，在頻繁互叫的服務上會吃掉 10–25% 的 Central Processing Unit（CPU）預算。 |
| 8. 網路是同質的 | 混用的機器規格、Internet Protocol version 4（IPv4）／IPv6 雙堆疊閘道，以及不穩定的行動網路用戶端，行為完全不同。 |

注意為什麼第 1 條與第 2 條最關鍵：在非同步網路裡，**慢的節點與死掉的節點完全無法區分**。一次 4 秒的 Java Virtual Machine（JVM）或 Go GC 暫停、Kubernetes 裡的鄰居雜訊 CPU 節流，或是 2% 掉包率的連線，在用戶端觸發的逾時現象跟伺服器直接當機一模一樣。

## 真實分割下的 CAP 與 PACELC

當網路分割把一個多副本資料儲存劈成兩邊、彼此無法通訊時，**CAP 定理**指出你不可能同時保證**線性一致性（Consistency，C）**與所有未故障節點的 **100% 可用性（Availability，A）**。你必須針對每一種操作二選一：

- **CP（在少數派那一側拒絕寫入或拒絕過期讀取）。** 當主節點在網路分割或長時間 GC 暫停期間失去多數決（quorum），它寧可拒絕寫入（回傳 `503 Service Unavailable`），也不願冒腦裂（split-brain）分歧的風險。
- **AP（兩邊都繼續提供讀取或接受寫入）。** 兩邊都保持在線，用可能過期的資料回應使用者，等分割恢復後再解決衝突。

網路分割確實會發生，但不是每秒都在發生。Daniel Abadi 提出的 **PACELC 定理**把 CAP 延伸到平時的正常運作：**如果（If）**發生**分割（P）**，在**可用性（A）**與**一致性（C）**之間取捨；**否則（Else，E）**——當網路健康時——在**延遲（L）**與**一致性（C）**之間取捨。跨三個 Availability Zone 等待同步多數決寫入可以保證強一致性，代價是每一筆正常請求都要付出額外的寫入延遲。

| 服務／能力 | 分割時的選擇（P） | 正常運作的選擇（E） | 為什麼這個取捨合理 |
| --- | --- | --- | --- |
| **Inventory 庫存保留** | **CP**（失去多數決就安全關閉） | **EC**（主庫強一致性） | 超賣庫存會導致退款與信任破裂；故障切換時拒絕結帳 10 秒是更好的代價。 |
| **Payments 帳務總帳** | **CP**（多數決＋冪等鍵） | **EC**（Atomicity, Consistency, Isolation, Durability（ACID）只追加總帳） | 重複扣款或遺失結算會破壞財務不變量；正確性高於可用性。 |
| **Product Catalog 商品目錄** | **AP**（提供快取或副本資料） | **EL**（靠本機快取＋非同步複寫壓低延遲） | 顯示 30 秒前的描述幾乎沒有損失，但商品頁掛掉會讓瀏覽營收歸零。 |
| **購物車預覽** | **AP**（可合併狀態，結帳時再驗證） | **EL**（快速的邊緣或區域讀取） | 小故障期間使用者仍能繼續加購物車；最終價格與庫存在結帳時再由 CP 服務驗證。 |

一個 Software as a Service（SaaS）平台很少全系統都走純 CP 或純 AP。成熟的架構會**針對每項能力分別做 CAP／PACELC 決策**——在金流或稀缺不變量的地方走 CP，其餘地方走 AP／EL 來守住長尾延遲與在線率。至於 GC 暫停引發腦裂時分散式鎖與時鐘會怎麼出錯，請見[分散式鎖、Fencing Token 與時鐘](/blog/distributed-locks-fencing-and-clocks)。

## 錯誤示範與修正：在服務程式碼裡處理分割不確定性

當用戶端呼叫一個 CP 服務卻遇到逾時，呼叫端**並不知道**那筆寫入到底有沒有成功。

**錯誤示範（盲目降級加上非冪等重試）：** 結帳處理函式抓到 `Inventory` 逾時就當成呼叫失敗，不帶冪等鍵直接重試，連不上時還退回讀取過期快取——結果同時造出重複扣庫存與超賣訂單。

```ts
// Bad: retries without idempotency key and silently falls back to stale cache on CP path
export async function reserveForCheckout(orderId: string, sku: string, qty: number) {
  for (let attempt = 1; attempt <= 3; attempt++) {
    try {
      return await httpPost('/inventory/reserve', { sku, qty }, { timeoutMs: 500 });
    } catch (err) {
      if (attempt === 3) {
        // Dangerous AP fallback on a CP invariant: accepts order using stale Redis stock
        const cached = await redis.get(`catalog:stock:${sku}`);
        if (Number(cached) >= qty) {
          return { reservationId: `optimistic-${orderId}`, degraded: true };
        }
        throw err;
      }
    }
  }
}
```

**修正寫法（明確切分 CP／AP，搭配冪等鍵與安全關閉語意）：** `Inventory` 保留路徑維持嚴格 CP——帶上具決定性的 `Idempotency-Key`、只對傳輸層安全可重試的狀態做有上限且帶 jitter 的重試，並在失去多數決時**安全關閉（fail closed）**（回傳 `503` 與 `Retry-After`）。同時，唯讀的 `Catalog` 清單則走明確的 AP 降級（`stale-if-error`），提供有時效上限的快取中繼資料並標記過期狀態。

```ts
// Fixed: CP reservation fails closed with Idempotency-Key; AP catalog serves bounded stale data
export async function reserveForCheckout(orderId: string, sku: string, qty: number) {
  return retryWithJitter(
    () =>
      httpPost(
        '/inventory/reserve',
        { orderId, sku, qty },
        {
          timeoutMs: 800,
          headers: { 'Idempotency-Key': `reserve:${orderId}` },
        }
      ),
    { maxAttempts: 2, retryableStatuses: [502, 503, 504] }
  );
  // No silent cache fallback: if Inventory has lost quorum, return 503 to the caller
}

export async function getCatalogSummary(sku: string) {
  try {
    return await httpGet(`/catalog/skus/${sku}`, { timeoutMs: 300 });
  } catch {
    // Explicit AP behavior for non-financial read path, bounded by cache TTL
    const cached = await catalogCache.getStale(sku, { maxStaleSeconds: 300 });
    if (cached) return { ...cached, stale: true };
    throw new Error(`Catalog unavailable for ${sku}`);
  }
}
```

維運上的取捨一目了然：在 Inventory 發生網路分割期間，瀏覽器依然能順暢打開商品頁（`AP/EL`），而結帳則會回傳清楚、可重試的「請稍後再試」（`CP/EC`），絕不破壞庫存帳目。

## 在 CI 中測試分割行為

千萬不要等到 Availability Zone 真的斷線，才發現你的 CP 與 AP 路徑沒有照預期運作。在 CI 裡搭配 Testcontainers 與像 **Toxiproxy** 這樣的可程式化代理，直接注入真實的 TCP 延遲、掉包與黑洞分割。

```ts
// tests/partition-behavior.test.ts (Vitest + Toxiproxy)
import { describe, it, expect } from 'vitest';

describe('CAP partition behavior', () => {
  it('fails closed on CP inventory reservation during a network blackhole', async () => {
    await toxiproxy.disable('inventory-upstream'); // simulate hard partition
    try {
      const res = await checkoutApi.post('/v1/checkout', { orderId: 'ord-901', sku: 'SKU-1', qty: 1 });
      expect(res.status).toBe(503);
      expect(res.headers['retry-after']).toBeDefined();
    } finally {
      await toxiproxy.enable('inventory-upstream');
    }
  });

  it('prevents double deduction when response packet drops after server commit', async () => {
    // Inject timeout toxic on downstream response only; server commits, client times out
    await toxiproxy.addToxic('inventory-upstream', {
      type: 'timeout',
      stream: 'downstream',
      attributes: { timeout: 2000 },
    });
    await checkoutApi.post('/v1/checkout', { orderId: 'ord-902', sku: 'SKU-1', qty: 2 }).catch(() => {});

    // Heal partition and replay with the same orderId / Idempotency-Key
    await toxiproxy.removeAllToxics('inventory-upstream');
    const replay = await checkoutApi.post('/v1/checkout', { orderId: 'ord-902', sku: 'SKU-1', qty: 2 });
    expect(replay.status).toBe(200);

    const stock = await inventoryDb.getStock('SKU-1');
    expect(stock.reservedQty).toBe(2); // deducted once, never twice
  });
});
```

在每個 pull request 上跑這類具決定性的故障注入測試，就能在程式碼進到測試環境之前，先抓出 CP 路徑上偷偷降級成 AP、漏傳冪等鍵與無上限逾時等問題。更大規模的正式環境演練，請見[微服務測試、合約與 Testcontainers](/blog/testing-microservices-contracts-and-containers)與[多區域故障轉移與混沌演練](/blog/multi-region-failover-and-chaos-drills)。

> [!WARNING] 逾時不確定性警語
> 用戶端逾時永遠無法證明伺服器沒有寫入成功。對任何會改變狀態的端點，只要在沒有伺服器端強制檢查 `Idempotency-Key` 的情況下重試，日常的掉包或 GC 暫停就會立刻變成重複扣款與庫存錯亂。

> [!PRINCIPLE] 核心原則
> 假設每一個網路跳點都可能毫無預警地掉包、停頓或分割；針對每一項商業能力明確選擇 CP 或 AP，對所有可重試的寫入強制加上冪等性，並在 CI 裡自動化驗證分割行為。
