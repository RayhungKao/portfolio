---
title: "Database per service, CQRS, and API composition"
date: 2027-01-01
summary: "Why a shared database quietly turns microservices into a distributed monolith, how API composition and Command Query Responsibility Segregation (CQRS) replace cross-database joins, and how to handle eventual consistency in the user interface."
series: microservices
order: 301
part: Distributed data and coordination
draft: false
---

**What you'll learn:** why sharing a database breaks independent deployments and schema evolution, how to answer cross-service queries with API composition or Command Query Responsibility Segregation (CQRS) materialized projections, how to handle eventual consistency in the User Interface (UI), and how to enforce database isolation in Continuous Integration (CI).

Splitting an application into separate deployable services while pointing all of them at the same PostgreSQL instance is one of the most common early mistakes in distributed systems. On paper, you have microservices. In production, you have a distributed monolith: every team still coordinates schema migrations, a slow reporting query in one service starves the connection pool of another, and no service can change a column type without auditing every other repository.

The **database per service** pattern fixes that coupling by making each service's data store private. No other service reads its tables, joins against its views, or connects with its credentials. Every cross-service interaction crosses a versioned Application Programming Interface (API) or an event stream. Once you adopt that boundary, however, a new question immediately appears: how do you render a screen that needs data from three services at once?

## Why shared databases kill autonomy

When two services share a table, the table becomes an undocumented, unversioned contract. Imagine an Orders service and a Billing service both querying `public.customers`:

```sql
-- BAD: Billing service reaches directly into Orders/Customers tables
SELECT o.id, o.total_cents, c.email, c.billing_tier
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.status = 'confirmed'
  AND c.billing_tier = 'enterprise';
```

Three failure modes follow almost immediately:

1. **Broken independent deployments.** The Customers team wants to normalize `billing_tier` into a separate `subscriptions` table with effective dates. They cannot deploy that migration safely until they find and update every hidden `JOIN` across the company.
2. **Contended compute and locks.** A heavy analytics query or an unindexed `ALTER TABLE` lock in Billing blocks checkout writes in Orders because both share the same primary database engine, Input/Output Operations Per Second (IOPS), and lock manager.
3. **One-size-fits-all storage.** Every team is forced onto the same relational engine and upgrade schedule, even when Search needs an inverted index or Activity Feed needs append-only wide-column storage.

Giving each service its own database—or at minimum its own isolated schema with a dedicated database role that holds zero privileges on other schemas—restores autonomy. Other services cannot break on internal refactors because they never see internal tables:

```sql
-- FIXED: Dedicated role and schema per service (least-privilege isolation)
CREATE ROLE orders_svc LOGIN PASSWORD '...';
CREATE SCHEMA orders_data AUTHORIZATION orders_svc;
REVOKE ALL ON SCHEMA public FROM orders_svc;
ALTER ROLE orders_svc SET search_path = orders_data;
```

In production, separate database instances (or separate serverless clusters) also isolate CPU, memory, backup windows, and failover blast radius. Logical schemas on one cluster are a pragmatic stepping stone during a [migration from a monolith](/blog/migrating-from-monolith-and-team-topology), provided role permissions strictly forbid cross-schema reads.

> [!WARNING] Shared read replicas are still shared schemas
> Pointing Service B at a read replica of Service A's database avoids write-lock contention, but it does **not** remove schema coupling. Renaming a column in Service A still breaks Service B on the next deploy.

## Answering cross-service queries without joins

Once cross-database `JOIN` statements are gone, you have two primary patterns for serving composite reads: **API composition** and **Command Query Responsibility Segregation (CQRS)** with materialized projections.

| Dimension | API composition | CQRS materialized projection |
| --- | --- | --- |
| How it works | A composer (often an [API Gateway or BFF](/blog/api-gateway-bff-and-service-mesh)) calls each owning service at read time and merges JSON in memory | Downstream services subscribe to domain events and maintain a local, denormalized read table tailored to the query |
| Consistency | Near real-time (fresh as of the request) | Eventually consistent (typically tens to hundreds of milliseconds lag) |
| Latency & availability | Bounded by the slowest upstream call; one outage degrades the composite view | Single local read; survives upstream service outages |
| Filtering, sorting, pagination | Hard across services—cannot efficiently `ORDER BY` or paginate across two remote datasets | Native SQL/search pagination, filtering, and full-text search |
| Operational overhead | Low—no extra storage or event consumer to operate | Higher—requires event pipelines, lag monitoring, and projection rebuild tooling |

### Pattern 1: API composition

API composition works well for detail views fetched by a known identifier—such as an order detail page that needs the order line items, the customer's display name, and the current shipment status. The composer fans out requests in parallel with strict per-call timeouts and degrades gracefully if a non-critical service is slow:

```ts
// API composition in a Backend for Frontend (BFF) with parallel fan-out
export async function getOrderDetail(orderId: string, signal: AbortSignal) {
  const order = await ordersClient.getOrder(orderId, { signal });

  const [customerResult, shipmentResult] = await Promise.allSettled([
    customersClient.getSummary(order.customerId, { signal }),
    shippingClient.getStatus(order.id, { signal }),
  ]);

  return {
    ...order,
    customer: customerResult.status === 'fulfilled'
      ? customerResult.value
      : { id: order.customerId, name: 'Unavailable' },
    shipment: shipmentResult.status === 'fulfilled'
      ? shipmentResult.value
      : { status: 'pending_lookup' },
  };
}
```

API composition breaks down quickly on list views. If an admin dashboard asks for "all enterprise orders over \$500 shipped late in the last 30 days, sorted by customer name, page 4," the composer cannot push that filter down to any single service. Pulling thousands of rows over the network to join and paginate in memory turns every page load into a memory spike and a latency cliff.

### Pattern 2: CQRS and materialized read models

**Command Query Responsibility Segregation (CQRS)** separates the write model (normalized tables owned by each service to enforce business invariants) from one or more read models (denormalized views optimized for specific queries).

When Orders creates an order, Customers updates a tier, or Shipping marks a parcel delayed, each service publishes an immutable domain event via the [Transactional Outbox](/blog/transactional-outbox-cdc-and-idempotency). An Order Search service consumes those events and updates a flat projection table:

```sql
-- Denormalized read model owned by the Order Search service
CREATE TABLE order_search_view (
  order_id        UUID PRIMARY KEY,
  customer_id     UUID NOT NULL,
  customer_name   TEXT NOT NULL,
  billing_tier    TEXT NOT NULL,
  total_cents     BIGINT NOT NULL,
  shipment_status TEXT NOT NULL,
  created_at      TIMESTAMPTZ NOT NULL,
  last_event_seq  BIGINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_order_search_filter
  ON order_search_view (billing_tier, shipment_status, created_at DESC);
```

Because `order_search_view` belongs exclusively to the query service, you can index it aggressively, store it in Elasticsearch or PostgreSQL, and serve complex paginated queries in single-digit milliseconds—even while the Shipping service is undergoing maintenance.

Two operational rules make CQRS sustainable:

1. **Make projections idempotent and out-of-order safe.** Track a monotonic version or sequence per entity (`last_event_seq`) so replayed or delayed events never overwrite newer state.
2. **Keep projections rebuildable.** Treat the read model as disposable cache-like state that can be rebuilt from an event log or a snapshot backfill endpoint whenever you add a new column or fix a projection bug.

## Handling eventual consistency in the UI

With CQRS, a user who clicks **Update Billing Tier** writes to the Customers service, gets HTTP `200 OK`, and immediately reloads the Orders dashboard—only to see the old tier for 150 milliseconds while the event propagates. Ignoring that window creates confusing "my save didn't work" support tickets.

Three practical techniques smooth over replication lag without sacrificing decoupling:

- **Return the authoritative state from the command response.** After a `POST` or `PATCH`, update the client's local state directly from the write response instead of immediately refetching the lagging read model.
- **Version tokens (read-your-own-writes hints).** Return a monotonic `version` or `etag` from the write endpoint. When the client queries the read model, it passes `?minVersion=42`. If the projection has not reached version `42` yet, the read endpoint either waits briefly (e.g., up to 200 ms) or falls back to the write service for that single record.
- **Explicit asynchronous states in the UI.** For multi-step workflows like checkout or invoice generation, display a clear intermediate state (`Processing payment…`, `Updating report…`) and update via Server-Sent Events (SSE) or short-lived polling until the projection catches up.

As covered in [consistency in practice](/blog/consistency-in-practice) and [distributed fallacies and CAP/PACELC](/blog/distributed-fallacies-and-cap-pacelc), eventual consistency is not a bug to hide—it is an explicit product and UX trade-off.

## Verifying in CI

Database boundaries erode quietly unless automated checks guard them on every pull request:

1. **Credential and connection-string linting.** Assert in CI that each service's deployment manifest references only its own database secret (`ORDERS_DATABASE_URL`) and never mounts another service's credentials.
2. **SQL static analysis.** Run a migration and query check verifying that no SQL file or ORM model references another service's schema prefix (for example, rejecting `customers.` inside the `orders-service` repository).
3. **Projection contract and rebuild tests.** Spin up an ephemeral database container in CI, feed recorded domain events—including duplicates and out-of-order deliveries—into the CQRS projector, and assert that the resulting read model matches the expected snapshot.

> [!PRINCIPLE] Core principle
> A service owns its data exclusively: no other service may read or write its tables. Use API composition for simple by-ID lookups, use CQRS materialized projections for cross-service filtering and high-availability reads, and design the UI to absorb brief replication lag explicitly.
