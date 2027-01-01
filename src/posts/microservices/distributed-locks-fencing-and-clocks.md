---
title: "Distributed locks, fencing tokens, and clocks"
date: 2027-01-01
summary: "Why naive Redis SET NX PX locks fail under Garbage Collection (GC) pauses and network delays, how monotonic fencing tokens protect the storage layer, how leader election works, and why wall clocks cannot order distributed events."
series: microservices
order: 305
part: Distributed data and coordination
draft: false
---

**What you'll learn:** why a naive Redis `SET NX PX` lock cannot guarantee mutual exclusion for correctness, how monotonic fencing tokens enforced by the storage layer prevent zombie writes, when to use etcd, Raft, or PostgreSQL advisory locks for leader election and cron deduplication, why wall-clock timestamps (`Date.now()`) lie across machines, and how to test fencing in Continuous Integration (CI).

When teams run multiple replicas of a service, one of the first coordination tools they reach for is a distributed lock: "only one worker should charge this subscription" or "only one replica should run the nightly billing cron." A common instinct is to run `SET lock:sub-42 worker-1 NX PX 10000` in Redis and call it done. For **efficiency** (avoiding duplicate work that is already safe if duplicated), a lease in Redis is fine. For **correctness** (preventing double charges or corrupted state), a lease without fencing is a ticking time bomb.

## Why naive Redis `SET NX PX` locks break

A lock with a Time-To-Live (TTL) lease assumes the holder finishes before the lease expires. In a real distributed system, a process can freeze for tens of seconds without crashing: a Stop-The-World Garbage Collection (GC) pause, a Virtual Machine (VM) live migration, Central Processing Unit (CPU) throttling in Kubernetes, or a brief network partition.

Trace what happens with a 10-second lease:

1. **Client 1** acquires `lock:sub-42` with a 10-second TTL (`t = 0s`).
2. **Client 1** hits a 15-second GC pause right before writing to the database (`t = 1s`).
3. The Redis lease expires (`t = 10s`).
4. **Client 2** acquires `lock:sub-42` (`t = 11s`) and writes the new billing state to PostgreSQL (`t = 12s`).
5. **Client 1** wakes up (`t = 16s`), still believing it holds the lock, and overwrites PostgreSQL with stale data—or charges the customer a second time.

Even if Client 1 checks "do I still hold the lock?" before writing, the pause can happen *between* the check and the database write, or packets can sit in a network buffer for two seconds. Extending the lease via a background watchdog helps reduce frequency, but cannot eliminate the race; and during an asynchronous Redis primary-to-replica failover, the new primary may not have replicated the lock key at all, letting two clients acquire the same lock simultaneously.

## Fencing tokens: making the storage layer enforce exclusivity

As Martin Kleppmann demonstrated in his critique of distributed locking, the lock service alone cannot stop a paused "zombie" client from writing to a downstream store. The **storage layer itself** must reject stale writes using a **monotonic fencing token**.

Every time the lock service grants a lease, it issues a strictly increasing 64-bit integer token (`33`, `34`, `35`, …). The client passes that token along with every write, and the storage engine rejects any write whose token is lower than the highest token it has already seen for that resource:

```sql
-- BAD: Storage layer trusts that the caller still holds an external Redis lock
UPDATE subscriptions
SET status = 'charged', billed_through = $2
WHERE id = $1;

-- FIXED: Storage layer enforces monotonic fencing token atomically
UPDATE subscriptions
SET status = 'charged',
    billed_through = $2,
    last_fencing_token = $3
WHERE id = $1
  AND last_fencing_token < $3;
```

```ts
// Caller passes the monotonic fencing token acquired from etcd / DB sequence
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

Now trace the same GC pause:

1. Client 1 acquires token `33` and freezes for 15 seconds.
2. Client 2 acquires token `34` and writes to PostgreSQL (`last_fencing_token` becomes `34`).
3. Client 1 wakes up and sends its write with token `33`. PostgreSQL sees `34 < 33` is false, updates zero rows, and rejects the zombie write cleanly.

If the downstream target is an external Application Programming Interface (API) that cannot store a fencing token (like a payment processor), pair the workflow with an idempotency key derived from the business cycle (such as `charge:sub-42:2027-01`) as covered in [Transactional Outbox, CDC, and idempotency](/blog/transactional-outbox-cdc-and-idempotency).

> [!WARNING] Never release another client's lock
> When releasing a Redis lease manually, never run a plain `DEL lock:key`. If your lease expired while you paused, `DEL` deletes **Client 2's** active lock. Always use a compare-and-delete Lua script that deletes the key only if its value still matches your unique owner token.

## Leader election and cron deduplication

Sometimes you do not need per-row locking—you need exactly one replica among ten to act as leader (for example, running a partition assignor or a scheduled billing sweep). Choose the simplest consensus mechanism you already operate:

| Mechanism | Backing guarantee | Monotonic fencing token | Best fit |
| --- | --- | --- | --- |
| **etcd / ZooKeeper / Consul** | Raft / Zab consensus across 3 or 5 nodes | Built-in (`revision` / `zxid`) | Kubernetes controllers, service-wide leader election, configuration leases |
| **PostgreSQL advisory locks** (`pg_try_advisory_lock`) | Single primary ACID database | Pair with a `BIGSERIAL` epoch column in a lease table | Teams already running PostgreSQL who want cron deduplication without adding etcd |
| **Unique DB job table** (`INSERT ... ON CONFLICT DO NOTHING`) | Primary key uniqueness | Natural per-window key (`job_name, window_start`) | Periodic cron jobs (hourly/daily sweeps) where idempotent claim beats holding a live lock |
| **Single-node Redis `SET NX PX`** | In-memory, asynchronous replication | None (must not be relied on for correctness) | Best-effort deduplication of non-critical cache warm-ups or metrics |

For scheduled cron jobs, a **unique job-claim table** in PostgreSQL (`PRIMARY KEY (job_name, scheduled_minute)`) is often cleaner than a live lock: every replica attempts to `INSERT` the current minute's row, exactly one succeeds, and you automatically get an audit log of every run.

## Why wall-clock timestamps cannot order distributed events

Another subtle coordination bug is using `Date.now()` or `time.Now()` to decide "which write happened last" (Last-Write-Wins, LWW) or to measure lock lease expiration across machines.

Every machine maintains two very different clocks:

1. **Time-of-day (wall) clock (`Date.now()`):** Synchronized periodically via Network Time Protocol (NTP). Because NTP slews or steps the clock to correct drift, a wall clock can **jump backward** by milliseconds—or even seconds—and two servers in the same data center routinely disagree by 10–100 ms.
2. **Monotonic clock (`performance.now()` / `process.hrtime.bigint()`):** Guaranteed never to move backward on a single machine, making it safe for measuring elapsed timeouts and lease durations locally—but meaningless when compared across two different hosts.

Consider what happens with wall-clock Last-Write-Wins:

- Server A (whose clock is 40 ms ahead) writes `status = 'draft'` at `12:00:00.040`.
- Server B (whose clock is 20 ms behind) receives the user's follow-up click 30 ms later and writes `status = 'published'` at `12:00:00.010`.
- If the database resolves conflicts by picking the larger wall-clock timestamp, the older `draft` silently overwrites `published`—losing the user's update.

Never rely on wall clocks for causal ordering across nodes. Use one of these instead:

- **Database-assigned monotonic versions** (`version = version + 1` with optimistic concurrency control) for single-service entities.
- **Logical clocks**—Lamport timestamps, Vector Clocks, or Hybrid Logical Clocks (HLC)—when ordering events across partitioned replicas without a single primary.
- **Monotonic timers (`process.hrtime.bigint()`)** for measuring local elapsed time (such as checking whether a local lease or [request timeout](/blog/timeouts-retries-jitter-and-retry-storms) has expired).

## Verifying in CI

Coordination bugs are notoriously hard to reproduce manually, but straightforward to simulate deterministically in CI:

1. **Zombie-writer fencing test.** Acquire fencing token `1`, then acquire token `2` and commit a write with token `2`, and finally replay the delayed write carrying token `1`; assert the storage layer rejects token `1` and leaves token `2`'s state intact.
2. **Compare-and-delete lock release test.** Acquire a Redis lock as Owner A, overwrite it with Owner B (simulating expiry + takeover), invoke Owner A's `release()`, and assert that Owner B's lock is still held.
3. **Simulated clock-skew unit test.** Inject a controllable clock into your conflict-resolution and lease-expiry helpers in CI, step the wall clock backward by 5 seconds mid-flight, and assert that timeout logic relies on the monotonic clock while write ordering relies on entity versions rather than `Date.now()`.

> [!PRINCIPLE] Core principle
> Never trust an unfenced lock or a remote wall clock for correctness. Enforce monotonic fencing tokens at the storage layer, use consensus-backed leases or unique database claim tables for leader election, and rely on monotonic timers and logical versions rather than `Date.now()`.
