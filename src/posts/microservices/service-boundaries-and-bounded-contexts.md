---
title: "Service boundaries and bounded contexts"
date: 2027-01-01
summary: "How Domain-Driven Design bounded contexts prevent distributed monoliths, why entity-based CRUD slicing triggers chatty N+1 RPC chains, and how to measure and enforce coupling in CI."
series: microservices
order: 102
part: Foundations and failure model
draft: false
---

**What you'll learn:** how Domain-Driven Design (DDD) bounded contexts and ubiquitous language define clean service seams, why slicing services by database tables creates a distributed monolith with chatty N+1 Remote Procedure Call (RPC) chains, how to refactor an Order/Inventory/Billing boundary, and how to guard coupling metrics in Continuous Integration (CI).

The single most expensive mistake in microservices architecture is drawing service boundaries in the wrong place. A bad network boundary is far harder to undo than a bad class hierarchy: once two teams deploy around a leaky contract, every feature change forces lockstep releases and cascading timeouts. Good service boundaries follow **business capabilities and data ownership**, not database nouns.

## Bounded contexts and ubiquitous language

In **Domain-Driven Design (DDD)**, a **bounded context** is an explicit boundary within which a domain model and its vocabulary—its **ubiquitous language**—have one unambiguous meaning. The word "Product" does not mean the same thing everywhere in a Software as a Service (SaaS) commerce platform:

| Bounded context | What "Product" means here | Core fields owned | Change cadence |
| --- | --- | --- | --- |
| Catalog | Marketing listing shown to shoppers | `sku`, `title`, `description`, `media_urls`, `category_tags` | High (merchandising edits daily) |
| Inventory | Physical or allocated stock units | `sku`, `warehouse_id`, `available_qty`, `reserved_qty` | Real-time (every checkout & restock) |
| Billing / Pricing | Taxable line item and revenue rule | `sku`, `unit_price_cents`, `currency`, `tax_code` | Controlled (finance & quarterly promos) |

Trying to build one canonical `Product` microservice that owns all three sets of fields forces Catalog editors, Warehouse operators, and Finance engineers to share one schema, one deployment pipeline, and one availability profile. Instead, each bounded context stores only the attributes it owns and references the shared identifier (`sku`).

### Data ownership as the hard line

A bounded context is real only when its **data ownership boundary** is exclusive:

- **One writer per fact.** Only Inventory mutates `available_qty`. Only Billing calculates and records invoice totals.
- **No cross-service database reads.** Other services never connect to Inventory's PostgreSQL instance, not even through a read-only replica. If Orders needs a product's price at checkout, it either receives a signed price snapshot from the API call or reads a local projection fed by asynchronous events.
- **Context mapping at the edge.** When two contexts interact, translate models explicitly through an **Anti-Corruption Layer (ACL)** so upstream schema changes do not leak into downstream domain logic.

For how services query across boundaries without sharing databases, see [Database per service, CQRS, and composition](/blog/database-per-service-cqrs-and-composition).

## Why entity-based CRUD slicing fails

Teams new to microservices often look at their existing Entity-Relationship Diagram (ERD) and turn every major table into a service: `UsersService`, `ProductsService`, `OrdersService`, `OrderItemsService`, `AddressesService`. This **entity-based Create, Read, Update, and Delete (CRUD) slicing** produces a **distributed monolith**.

Consider what happens when a customer loads their order confirmation or places an order in an entity-sliced system:

1. **Chatty N+1 RPC chains.** `OrdersService` fetches 20 `order_items` from `OrderItemsService`, then loops over each item to call `ProductsService` for the title and `PricingService` for the price, then calls `UsersService` and `AddressesService`. One user request fans out into 43 synchronous network hops.
2. **Compound tail latency.** Even if each internal RPC has a 99th-percentile (p99) latency of 30 milliseconds, fanning out across dozens of sequential or parallel calls drives the end-to-end p99 past a full second—and if any single entity service has a 99.9% availability Service Level Objective (SLO), chaining five of them drops composite availability to 99.5%.
3. **Lockstep deployments.** Adding a new discount field requires updating `PricingService`, `OrderItemsService`, `OrdersService`, and the gateway in a coordinated release because the business rule is smeared across four entity wrappers.

An entity service is just a remote database table wrapped in Hypertext Transfer Protocol (HTTP) overhead. Services should own **behaviors and invariants**, not thin CRUD getters and setters.

## Bad vs. fixed: refactoring an Order, Inventory, and Billing boundary

Suppose a commerce platform needs to confirm an order, reserve stock, and capture payment.

**Bad (anemic CRUD services + chatty orchestration):** `CheckoutService` reaches into three entity services with fine-grained reads and writes, executing business invariants outside the services that own the data.

```ts
// Bad: entity-based CRUD calls leak business invariants across network hops
export async function confirmCheckout(orderId: string) {
  const order = await httpGet(`/orders-crud/orders/${orderId}`);
  const items = await httpGet(`/order-items-crud/items?orderId=${orderId}`);

  // N+1 RPC loop: checks and mutates inventory one row at a time over HTTP
  for (const item of items) {
    const stock = await httpGet(`/inventory-crud/skus/${item.sku}`);
    if (stock.available < item.qty) {
      throw new Error(`Out of stock: ${item.sku}`);
    }
    // Race condition: another checkout can read the same stock before this PUT lands
    await httpPut(`/inventory-crud/skus/${item.sku}`, {
      available: stock.available - item.qty,
    });
  }

  // Billing logic duplicated in caller instead of owned by Billing
  const totalCents = items.reduce((sum, i) => sum + i.unitPriceCents * i.qty, 0);
  await httpPost('/billing-crud/charges', { orderId, amountCents: totalCents });
  await httpPatch(`/orders-crud/orders/${orderId}`, { status: 'CONFIRMED' });
}
```

This fails in three ways under production load: it suffers from a classic check-then-act race condition on `available`, triggers an N+1 RPC storm for large carts, and leaves stock permanently deducted if the billing call times out.

**Fixed (capability-based bounded contexts with coarse-grained commands):** `Orders` owns the order aggregate (including its line items and price snapshot), `Inventory` owns atomic batch reservations with an expiration Time-to-Live (TTL), and `Billing` owns tax calculation and idempotent payment capture.

```ts
// Fixed: coarse-grained capability calls; each service enforces its own invariants
export async function confirmOrder(orderId: string, ctx: { traceId: string }) {
  // Orders owns both the order header and its line items in one local aggregate
  const order = await ordersRepo.loadAggregate(orderId);

  // Single atomic, idempotent command to Inventory (no N+1 loop, no read-modify-write race)
  const reservation = await inventoryClient.reserveBatch({
    idempotencyKey: `reserve:${order.id}`,
    orderId: order.id,
    ttlSeconds: 900,
    lines: order.lines.map((l) => ({ sku: l.sku, qty: l.qty })),
  });

  // Billing owns tax/total verification and idempotent charge creation
  const payment = await billingClient.authorizePayment({
    idempotencyKey: `pay:${order.id}`,
    orderId: order.id,
    currency: order.currency,
    quotedLines: order.lines,
  });

  // Persist local state transition and emit OrderConfirmed via Transactional Outbox
  await ordersRepo.markConfirmedWithOutbox(order.id, {
    reservationId: reservation.id,
    paymentId: payment.id,
  });
}
```

Inside `Inventory`, the batch reservation runs inside a single local database transaction using atomic conditional updates (`UPDATE stock SET available_qty = available_qty - $1, reserved_qty = reserved_qty + $1 WHERE sku = $2 AND available_qty >= $1`), eliminating the race condition. If `billingClient.authorizePayment` fails, a compensating action releases the reservation—a pattern covered in detail in [Saga pattern and compensating actions](/blog/saga-pattern-and-compensating-actions) and [Transactional Outbox, CDC, and idempotency](/blog/transactional-outbox-cdc-and-idempotency).

## Coupling metrics and operational trade-offs

How do you know when a boundary is healthy versus silently rotting? Track four measurable signals alongside your service catalog:

| Metric | Healthy signal | Warning sign |
| --- | --- | --- |
| **Temporal coupling (change co-occurrence)** | A feature changes 1 service most of the time | >30% of pull requests require coordinated deploys across the same 2–3 services |
| **Synchronous call depth** | 1–2 hops on the critical user path | Chains of 4+ synchronous RPCs where one slow leaf stalls the whole request |
| **Fan-out per request** | Bounded batch calls (1 call per capability) | Unbounded loops (N+1 RPCs) proportional to cart or list size |
| **Contract churn** | Additive, backward-compatible schema changes | Frequent breaking field renames that force simultaneous client/server upgrades |

Operational trade-offs cut both ways: **coarser services** reduce network hops, simplify transactions, and lower operational overhead, at the cost of larger deployment units and slightly broader blast radius. **Finer services** isolate scaling and compliance tightly, but multiply network latency, contract maintenance, and distributed failure paths. Whenever two services always change together and share the same scaling profile, merging them back into one bounded context is an engineering win, not a retreat.

## Verifying service boundaries in CI

Enforce boundary discipline automatically in CI so drift is caught before merge:

1. **Contract and schema compatibility checks.** Run `buf breaking --against '.git#branch=main'` for Protocol Buffers (Protobuf) or `oasdiff breaking` for OpenAPI specs so no service breaks downstream consumers silently. See [Sync RPC, REST, gRPC, and schema evolution](/blog/sync-rpc-rest-grpc-and-schema-evolution).
2. **Service-dependency manifest check.** Maintain a machine-readable `service-catalog.yaml` declaring allowed upstream-to-downstream edges and fail CI if a service introduces a forbidden synchronous call or a cycle (A → B → A).
3. **N+1 RPC detection in integration tests.** Assert a strict upper bound on outgoing HTTP/gRPC call counts inside component or contract tests—for example, confirming an order with 25 line items must make at most 1 call to `Inventory` and 1 call to `Billing`.

```yaml
# .github/workflows/boundary-checks.yml (excerpt)
jobs:
  boundary-guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Check backward-compatible API contracts
        run: buf breaking proto --against '.git#branch=main'
      - name: Reject cyclic service dependencies
        run: node scripts/check-service-graph.mjs --max-sync-depth 3
      - name: Verify bounded RPC fan-out on checkout
        run: npm test -- tests/checkout-fanout.test.ts
```

Catching an N+1 RPC loop or a cyclic dependency in a 20-second CI job is infinitely cheaper than discovering it during a flash sale.

> [!WARNING] Shared-entity trap
> If two services cannot deploy independently because every schema change touches both, you do not have microservices—you have a distributed monolith paying network latency for zero autonomy. Merge them or redraw the boundary around behavior and data ownership.

> [!PRINCIPLE] Core principle
> Slice microservices along Domain-Driven Design bounded contexts and exclusive data ownership, never along database tables; expose coarse-grained business capabilities so every service enforces its own invariants locally.
