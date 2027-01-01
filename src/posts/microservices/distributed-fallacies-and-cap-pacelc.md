---
title: "Distributed fallacies, CAP, and PACELC"
date: 2027-01-01
summary: "How the eight fallacies of distributed computing break modern Kubernetes stacks, how CAP and PACELC govern real partitions and GC pauses, and how to test CP vs. AP behavior in CI."
series: microservices
order: 103
part: Foundations and failure model
draft: false
---

**What you'll learn:** how the eight fallacies of distributed computing manifest inside modern cloud and Kubernetes stacks, how the Consistency, Availability, and Partition tolerance (CAP) theorem and the Partition, Availability, Consistency, Else, Latency, Consistency (PACELC) theorem apply to real network partitions, packet loss, Garbage Collection (GC) pauses, and node crashes, how to pick Consistency over Availability (CP) versus Availability over Consistency (AP) per service, and how to verify partition behavior in Continuous Integration (CI).

Inside a single process, a function call returns a value or throws an exception. Across a network, a third outcome dominates production incidents: **unknown**. You sent a request, the timer expired, and you cannot tell whether the remote server never received it, crashed mid-write, paused during GC, or committed just before the response packet dropped. Designing microservices means designing for that uncertainty.

## The eight fallacies in modern cloud and Kubernetes stacks

Peter Deutsch and colleagues at Sun Microsystems documented the **eight fallacies of distributed computing** in the 1990s. Managed cloud networks and Kubernetes clusters hide the hardware, which tempts engineers into believing those fallacies are solved. Every one of them still causes production outages today:

| Fallacy | What breaks in a modern Kubernetes / cloud stack |
| --- | --- |
| 1. The network is reliable | Availability Zone (AZ) brownouts, conntrack table exhaustion, and Virtual Private Cloud (VPC) packet drops silently hang Transmission Control Protocol (TCP) sockets. |
| 2. Latency is zero | Cross-AZ hops add 1–3 milliseconds; Service Mesh sidecars, Transport Layer Security (TLS) handshakes, and tail-latency amplification turn ten sequential calls into seconds. |
| 3. Bandwidth is infinite | Unbounded JSON payloads, chatty polling, and cross-AZ data-transfer charges saturate links and explode cloud bills. |
| 4. The network is secure | A compromised pod inside a cluster can reach any unprotected internal service unless mutual Transport Layer Security (mTLS) and NetworkPolicies enforce zero trust. |
| 5. Topology does not change | Autoscaling, rolling deploys, and Spot instance evictions rotate Internet Protocol (IP) addresses every minute; hard-coded hostnames or stale Domain Name System (DNS) caches fail. |
| 6. There is one administrator | Cloud providers, third-party payment gateways, and internal platform teams roll upgrades independently without coordinating maintenance windows. |
| 7. Transport cost is zero | Serialization (JSON/Protobuf), TLS encryption, and sidecar proxying consume 10–25% of Central Processing Unit (CPU) budget on chatty services. |
| 8. The network is homogeneous | Mixed Instance types, Internet Protocol version 4 (IPv4) / IPv6 dual-stack gateways, and mobile clients on lossy cellular links behave nothing alike. |

Notice why Fallacy 1 and Fallacy 2 matter most: in an asynchronous network, **a slow node is indistinguishable from a dead node**. A 4-second Java Virtual Machine (JVM) or Go GC pause, a noisy-neighbor CPU throttle in Kubernetes, or a 2% packet-loss link all trigger the exact same client timeout as a crashed server.

## CAP and PACELC under real partitions

When a network partition splits a replicated data store into two sides that cannot talk to each other, the **CAP theorem** says you cannot guarantee both **linearizable Consistency (C)** and **100% Availability (A)** for every non-failing node. You must choose per operation:

- **CP (reject writes or stale reads on the minority side).** When a leader loses quorum during a partition or a long GC pause, it refuses writes (returning `503 Service Unavailable`) rather than risk split-brain divergence.
- **AP (serve reads or accept writes on both sides).** Both sides stay up and answer users with potentially stale data, reconciling conflicts later once the partition heals.

Partitions are real, but they are not happening every second. Daniel Abadi's **PACELC theorem** extends CAP to normal operation: **if** there is a **Partition (P)**, trade off **Availability (A)** vs. **Consistency (C)**; **Else (E)**—when the network is healthy—trade off **Latency (L)** vs. **Consistency (C)**. Waiting for synchronous quorum replication across three Availability Zones guarantees strong consistency at the cost of extra write latency on every single request.

| Service / capability | Partition choice (P) | Normal-operation choice (E) | Why this trade-off fits |
| --- | --- | --- | --- |
| **Inventory reservation** | **CP** (fail closed without quorum) | **EC** (strong consistency on primary) | Overselling stock causes refunds and broken trust; rejecting checkout for 10 seconds during failover is preferable. |
| **Payments ledger** | **CP** (quorum + idempotency key) | **EC** (Atomicity, Consistency, Isolation, Durability (ACID) append-only ledger) | Double-charging or losing a settlement violates financial invariants; correctness outranks availability. |
| **Product catalog feed** | **AP** (serve cached / replica data) | **EL** (low latency via local cache + async replication) | A 30-second-old description costs almost nothing, whereas taking down product pages halts browsing revenue. |
| **Shopping cart preview** | **AP** (mergeable state, re-validated at checkout) | **EL** (fast edge or regional reads) | Users keep adding items during minor glitches; final price and stock are validated by CP services at checkout. |

A Software as a Service (SaaS) platform is rarely purely CP or purely AP. Mature architectures make **per-capability CAP/PACELC decisions**—applying CP where money or scarce invariants live, and AP/EL elsewhere to protect tail latency and uptime. For how distributed locks and clocks behave when GC pauses trigger split-brain, see [Distributed locks, fencing tokens, and clocks](/blog/distributed-locks-fencing-and-clocks).

## Bad vs. fixed: handling partition ambiguity in service code

When a client calls a CP service and hits a timeout, the caller does **not** know whether the write succeeded.

**Bad (blind fallback + non-idempotent retry):** the checkout handler catches a timeout from `Inventory`, assumes the call failed, retries without an idempotency key, and falls back to a stale cache if Inventory is unreachable—producing both double-deducted stock and oversold orders.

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

**Fixed (explicit CP/AP split with idempotency and fail-closed semantics):** the `Inventory` reservation path stays strictly CP—it sends a deterministic `Idempotency-Key`, uses a bounded deadline with jittered retry only for transport-safe attempts, and **fails closed** (`503` with `Retry-After`) when quorum is lost. Meanwhile, the read-only `Catalog` feed uses an explicit AP fallback (`stale-if-error`) that serves cached metadata with a staleness header.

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

The operational trade-off is crystal clear: during an Inventory partition, browsers still load product pages (`AP/EL`), while checkout returns a clear, retryable "try again in a moment" response (`CP/EC`) instead of corrupting stock balances.

## Testing partition behavior in CI

Never wait for an Availability Zone outage to discover whether your CP and AP paths behave as designed. Inject real TCP latency, packet loss, and blackhole partitions inside CI using a programmable proxy such as **Toxiproxy** alongside Testcontainers.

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

Running these deterministic fault-injection tests on every pull request catches silent AP fallbacks on CP paths, missing idempotency keys, and unbounded timeouts before code ever reaches staging. For larger-scale production drills, see [Testing microservices, contracts, and Testcontainers](/blog/testing-microservices-contracts-and-containers) and [Multi-region failover and chaos drills](/blog/multi-region-failover-and-chaos-drills).

> [!WARNING] Timeout ambiguity warning
> A client timeout never proves that the server failed to write. Any retry on a state-mutating endpoint without a server-enforced `Idempotency-Key` turns routine packet loss or GC pauses into duplicate charges and corrupted inventory.

> [!PRINCIPLE] Core principle
> Assume every network hop can drop packets, stall, or partition without warning; choose CP or AP explicitly per business capability, enforce idempotency on every retryable write, and prove partition behavior automatically in CI.
