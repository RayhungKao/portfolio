---
title: "Migrating from a monolith, Team Topologies, and when to merge back"
date: 2027-01-01
summary: "How to extract services incrementally with the Strangler Fig pattern, Anti-Corruption Layers, and zero-downtime database decomposition, align teams with a paved-road platform, and recognize when to merge services back."
series: microservices
order: 504
part: Operating, migrating and walkthrough
draft: false
---

**What you'll learn:** how the Strangler Fig pattern and an Anti-Corruption Layer (ACL) replace risky big-bang rewrites, how to split a shared database in four zero-downtime phases, how Team Topologies and a paved-road service chassis prevent cognitive overload, and how to spot when overly fine-grained services should be merged back together.

Big-bang rewrites fail for a simple reason: while a dedicated team spends twelve months rebuilding the system from scratch, the legacy monolith keeps receiving bug fixes and new features. By launch day, the rewrite is already behind on business rules, and cutting over 100% of traffic at once becomes an all-or-nothing cliff.

Successful migrations replace the monolith slice by slice while keeping production serving traffic every day—and they reshape team boundaries alongside the code.

## The Strangler Fig pattern and Anti-Corruption Layer

The **Strangler Fig pattern** places a routing layer (typically an [API gateway](/blog/api-gateway-bff-and-service-mesh)) in front of the monolith. At first, 100% of routes go to the monolith. You then pick one high-value, well-bounded slice (see [Service boundaries and bounded contexts](/blog/service-boundaries-and-bounded-contexts))—for example, `POST /v1/invoices`—build the new service, and shift traffic for that route incrementally from 1% to 100%.

![Strangler Fig migration](diagram:microservices-strangler-fig)

As you extract the new service, it still has to talk to the monolith for data that has not migrated yet. Never let the monolith's messy legacy schema (cryptic integer status codes, overloaded god-tables, inconsistent naming) leak into your new service's domain code. Put an **Anti-Corruption Layer (ACL)** at the boundary to translate between the two models:

```ts
// BAD: legacy monolith integer flags and column names leak directly into the new Order domain
export function canCancelOrder(legacyRow: { ord_st_cd: number; flg_arch: 'Y' | 'N' }): boolean {
  return legacyRow.ord_st_cd === 2 && legacyRow.flg_arch === 'N'
}

// FIXED: Anti-Corruption Layer translates legacy shapes into a clean domain model at the boundary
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

When the monolith is eventually retired, you delete the ACL adapter without touching a single line of core domain logic.

## Incremental database decomposition without downtime

Splitting stateless compute is straightforward; splitting a shared relational database without downtime is where most migrations stall (see [Database per service, CQRS, and composition](/blog/database-per-service-cqrs-and-composition)). Follow a four-phase expand-and-contract sequence:

| Phase | What changes | Rollback safety | Exit criterion |
| --- | --- | --- | --- |
| 1. Logical isolation | Remove cross-module SQL joins; grant foreign modules read-only views or internal APIs | Instant (same database) | Zero unauthorized queries touching target tables |
| 2. Sync and backfill | Stream writes from monolith DB to new DB via Change Data Capture (CDC) and backfill history | Instant (monolith remains source of truth) | Replication lag < 1 s and row counts match |
| 3. Shadow reads | New service reads from both old and new stores in parallel, returns legacy result, logs diffs | Instant (legacy response still served) | Zero parity mismatches over 7 consecutive days |
| 4. Write cutover | New service becomes write authority; reverse-sync briefly for safety, then drop legacy tables | Fast during reverse-sync window | Zero monolith writes to legacy tables for 14 days |

> [!WARNING] Avoid naive application-level dual-writes
> Writing to the old database and new database in two separate network calls from application code will silently diverge whenever the process crashes or the second write times out. Prefer database-level **Change Data Capture (CDC)** (such as Debezium reading PostgreSQL write-ahead logs) or a [Transactional Outbox](/blog/transactional-outbox-cdc-and-idempotency) to replicate changes reliably.

During Phase 3, run shadow reads asynchronously with a strict timeout so parity verification never slows down real user traffic:

```ts
// BAD: synchronous shadow comparison blocks the user response and crashes checkout on new-DB errors
const legacy = await legacyRepo.getOrder(id)
const candidate = await newRepo.getOrder(id) // blocks response; throws 500 if new DB hiccups
if (JSON.stringify(legacy) !== JSON.stringify(candidate)) metrics.inc('parity_mismatch')
return legacy

// FIXED: non-blocking shadow read with bounded timeout and structured diff telemetry
const legacy = await legacyRepo.getOrder(id)
void Promise.race([newRepo.getOrder(id), timeoutAfter(150)])
  .then((candidate) => {
    const diff = diffCanonicalOrder(legacy, candidate)
    if (diff.length > 0) logger.warn({ order_id: id, diff }, 'shadow_read_parity_mismatch')
  })
  .catch((err) => logger.warn({ order_id: id, err: err.message }, 'shadow_read_failed'))
return legacy
```

## Team Topologies and the paved-road service chassis

Conway's Law states that systems mirror the communication structure of the organization that builds them. If you split a monolith into twelve microservices while keeping separate frontend, backend, database administrator (DBA), and operations silos, you do not get autonomy—you get twelve times as many cross-team handoff tickets.

**Team Topologies** (Matthew Skelton and Manuel Pais) solves this by organizing around two primary team types:

| Dimension | Functional silos (anti-pattern) | Stream-aligned + Platform teams |
| --- | --- | --- |
| Service ownership | Split across dev, QA, DBA, and ops teams | One **stream-aligned team** owns a bounded context end-to-end (build, deploy, on-call) |
| Cross-team handoffs | High; every schema or deploy waits in another team's queue | Low; teams deploy independently through self-service tooling |
| Infrastructure boilerplate | Each team invents its own logging, retries, and CI scripts | **Platform team** maintains a **paved-road service chassis** as an internal product |
| Cognitive load | Overwhelming once service count exceeds team count | Bounded by clear domain ownership and golden templates |

A **paved-road service chassis** gives every new service production defaults out of the box: OpenTelemetry (OTel) tracing, structured JSON logging, Mutual Transport Layer Security (mTLS) identity, standard health probes, graceful shutdown, Testcontainers CI templates, and SLO alert scaffolds. Stream-aligned teams can opt off the paved road when justified, but then they own the maintenance cost themselves.

## When to merge microservices back together

Microservices are not a one-way ratchet. Teams frequently over-split early—turning what should be a single domain module into three "nanoservices" separated by network hops. Watch for four clear signals that two services belong back together:

- **Lockstep deployments:** Service A and Service B almost always require coordinated pull requests and release trains for a single feature.
- **Chatty synchronous chains:** Serving one user click requires four or more sequential Remote Procedure Calls (RPCs) across tiny services, inflating P99 tail latency and failure probability.
- **Shared mutable tables or circular events:** Both services constantly read and write the same entities or ping-pong events back and forth to stay consistent.
- **More services than engineers:** A five-person team maintaining fourteen services spends all week upgrading dependencies and triaging alerts instead of shipping product value.

Consolidating tightly coupled services into a single right-sized service—or returning to a [modular monolith](/blog/modular-monolith-vs-microservices)—eliminates network hops, simplifies transactions, and restores engineering velocity.

## Verifying migrations in CI

Keep incremental migrations safe and reversible by automating guardrails in CI:

- **Boundary enforcement:** Add a static analysis or SQL lint check in the monolith's CI that fails any new pull request adding `JOIN` queries or direct imports against tables already claimed by an extracted service.
- **Parity gate:** Require automated shadow-read dashboards to report a mismatch rate below `0.001%` over a 7-day window before promoting a feature flag from shadow mode to active cutover.
- **Chassis conformance:** Run a scheduled repository linter checking that every extracted service stays within one minor version of the platform team's paved-road service chassis (tracing, health probes, and graceful shutdown hooks).

> [!PRINCIPLE] Core principle
> Migrate incrementally, not in a big bang. Use the Strangler Fig pattern and Anti-Corruption Layers to keep legacy debt out of new domains, decompose databases through CDC and shadow reads, align stream-aligned teams on a paved-road platform, and never hesitate to merge services back together when their boundaries prove artificial.
