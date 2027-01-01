---
title: "Transactional Outbox, CDC, and idempotency"
date: 2027-01-01
summary: "Why updating a database and publishing a message broker event in the same request handler fails silently, how the Transactional Outbox and Change Data Capture (CDC) guarantee at-least-once delivery, and how idempotent consumers eliminate duplicates."
series: microservices
order: 303
part: Distributed data and coordination
draft: false
---

**What you'll learn:** why the dual-write problem inevitably drops events or publishes phantom ones, how to implement the Transactional Outbox with either a polling relay or Change Data Capture (CDC), how to build idempotent consumers with deduplication tables and `Idempotency-Key` headers, and how to test crash recovery in Continuous Integration (CI).

Every event-driven microservice eventually needs to do two things at once: save a state change in its database and notify downstream services through a message broker such as Kafka, RabbitMQ, or Amazon Simple Queue Service (SQS). Writing those two calls back to back in an application handler looks harmless in local development, yet it is one of the most reliable sources of silent data corruption in production.

## The dual-write trap

Consider an Orders service creating a confirmed order and publishing `order.created`:

```ts
// BAD: Dual-write across two independent systems (DB + message broker)
export async function createOrderBad(input: CreateOrderInput) {
  const order = await db.query(
    `INSERT INTO orders (id, customer_id, total_cents) VALUES ($1, $2, $3) RETURNING *`,
    [input.id, input.customerId, input.totalCents]
  );

  // Crash, OOM kill, or broker timeout here leaves the order in DB with no event published!
  await broker.publish('orders.events', {
    type: 'order.created',
    orderId: order.rows[0].id,
  });

  return order.rows[0];
}
```

Switching the order of operations does not save you either:

- **Commit DB first, then publish:** If the pod crashes, hits an Out-Of-Memory (OOM) kill, or loses connectivity to the broker between the two lines, the order exists in PostgreSQL, but Inventory and Billing never hear about it. The customer paid and nothing ships.
- **Publish first, then commit DB:** If the database transaction rolls back due to a constraint violation or deadlock, downstream services process a phantom `order.created` event for an order that does not exist.
- **Wrap the publish inside the DB transaction:** Holding a database transaction open while waiting on a network call to a message broker exhausts connection pools under latency spikes—and still fails if the DB `COMMIT` itself fails after the broker already accepted the message.

Two independent systems cannot commit atomically without distributed locking—and as we saw in [Saga pattern and compensating actions](/blog/saga-pattern-and-compensating-actions), Two-Phase Commit (2PC) does not scale across microservices.

## The Transactional Outbox pattern

The **Transactional Outbox** pattern reduces two writes across two systems into **two writes inside one local database transaction**. Instead of calling the broker during the request, the service inserts both the business row and an outbox event row in the same Atomicity, Consistency, Isolation, Durability (ACID) transaction:

![Transactional Outbox and Saga compensation](diagram:microservices-saga-outbox)

```sql
CREATE TABLE outbox_events (
  id             UUID PRIMARY KEY,
  aggregate_type TEXT NOT NULL,
  aggregate_id   UUID NOT NULL,
  event_type     TEXT NOT NULL,
  payload        JSONB NOT NULL,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at   TIMESTAMPTZ
);

CREATE INDEX idx_outbox_unpublished
  ON outbox_events (created_at)
  WHERE published_at IS NULL;
```

```ts
// FIXED: Business state and outbox row commit atomically in one transaction
export async function createOrder(input: CreateOrderInput) {
  return db.transaction(async (tx) => {
    const { rows } = await tx.query(
      `INSERT INTO orders (id, customer_id, total_cents) VALUES ($1, $2, $3) RETURNING *`,
      [input.id, input.customerId, input.totalCents]
    );

    await tx.query(
      `INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload)
       VALUES ($1, 'order', $2, 'order.created', $3)`,
      [crypto.randomUUID(), rows[0].id, JSON.stringify(rows[0])]
    );

    return rows[0];
  });
}
```

If the transaction commits, the event is durably recorded. If it rolls back, neither the order nor the event exists. A separate relay process then reads `outbox_events` and publishes each row to the broker.

## Polling relay vs. Change Data Capture (CDC)

There are two standard ways to move rows from `outbox_events` to your message broker:

| Dimension | Polling relay (`SELECT ... FOR UPDATE SKIP LOCKED`) | Change Data Capture (CDC, e.g., Debezium on PostgreSQL WAL) |
| --- | --- | --- |
| How it works | A worker queries unpublished rows every 50–500 ms, publishes to the broker, and sets `published_at` | A CDC connector tails the database's Write-Ahead Log (WAL) replication slot and streams inserts directly to Kafka |
| Delivery latency | Bounded by polling interval (typically 100–500 ms) | Sub-50 ms near real-time streaming |
| Database load | Adds periodic `SELECT`/`UPDATE` queries and index churn; manageable at low-to-medium throughput | Minimal query load on tables; reads sequential WAL stream instead |
| Operational complexity | Low—runs as a standard background worker in your existing stack | Higher—requires Kafka Connect / Debezium, logical replication slots, and WAL disk-retention monitoring |
| Strict ordering | Needs careful partitioning (`aggregate_id`) and single-partition consumers | Naturally preserves commit order per WAL stream |

A polling relay using PostgreSQL's `FOR UPDATE SKIP LOCKED` is often the right starting point for teams under a few thousand events per second: it requires zero extra infrastructure and can be scaled horizontally across multiple worker replicas. Move to **Change Data Capture (CDC)** with Debezium when polling load becomes measurable, sub-100 ms latency matters, or many services need a unified streaming pipeline into Kafka.

> [!WARNING] Watch PostgreSQL WAL disk growth with CDC
> A stalled Debezium replication slot prevents PostgreSQL from recycling old Write-Ahead Log (WAL) segments. Always configure `max_slot_wal_keep_size` and alert on replication slot lag so a broken connector never fills the primary database disk.

## At-least-once delivery and idempotent consumers

Both a polling relay and a CDC connector provide **at-least-once delivery**, never true end-to-end exactly-once delivery. Suppose the relay publishes event `E-99` to Kafka, and the worker crashes right before updating `published_at = now()` (or committing its CDC offset). On restart, the relay publishes `E-99` a second time.

Therefore, every consumer in an [asynchronous messaging system](/blog/async-messaging-queues-streams-and-dlq) must be **idempotent**: processing the same `event_id` twice must produce the exact same final state as processing it once.

The cleanest way to guarantee idempotency in a relational service is a `processed_events` deduplication table updated inside the **same local database transaction** as the consumer's business write:

```sql
CREATE TABLE processed_events (
  event_id     UUID PRIMARY KEY,
  processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```ts
// Idempotent consumer: deduplication and business mutation share one transaction
export async function handleOrderCreated(event: OrderCreatedEvent) {
  await db.transaction(async (tx) => {
    const inserted = await tx.query(
      `INSERT INTO processed_events (event_id) VALUES ($1) ON CONFLICT (event_id) DO NOTHING`,
      [event.id]
    );

    if (inserted.rowCount === 0) {
      // Duplicate delivery: acknowledge safely without re-applying side effects
      return;
    }

    await tx.query(
      `INSERT INTO invoices (id, order_id, amount_cents) VALUES ($1, $2, $3)`,
      [crypto.randomUUID(), event.orderId, event.totalCents]
    );
  });
}
```

### Protecting HTTP write endpoints with `Idempotency-Key`

The same principle applies to synchronous client retries over Hypertext Transfer Protocol (HTTP). When a mobile client or [API Gateway](/blog/api-gateway-bff-and-service-mesh) retries `POST /v1/payments` after a gateway timeout, it sends a client-generated `Idempotency-Key` header (typically a Universally Unique Identifier, UUID). The server stores `(idempotency_key, request_hash, response_status, response_body)` in the same transaction as the payment write. If the same key arrives again with the same payload hash, the server replays the saved response; if the same key arrives with a different payload, it returns `422 Unprocessable Entity` to surface the client bug.

### Pruning outbox and deduplication tables

Unbounded `outbox_events` and `processed_events` tables eventually bloat disk and slow down indexes. Partition both tables by day or week (for example, PostgreSQL declarative range partitioning on `created_at` / `processed_at`) and drop expired partitions after your retention window (commonly 7–30 days, safely longer than any broker retention or replay window).

## Verifying in CI

Outbox and idempotency guarantees fail in subtle edge cases—especially around crashes and duplicate deliveries. Test them directly in CI:

1. **Simulated crash between publish and ack.** Run an integration test with a relay stub that throws an error immediately after publishing to the broker, then restarts the relay and delivers the duplicate to the consumer; assert the business table contains exactly one row.
2. **Concurrent duplicate delivery test.** Fire two identical events with the same `event_id` in parallel (`Promise.all`) against the consumer and assert that the `processed_events` primary key constraint prevents double execution without throwing unhandled errors.
3. **Outbox retention and index plan check.** Run `EXPLAIN` on the relay's polling query against a seeded table in CI to confirm it uses the partial index (`WHERE published_at IS NULL`) rather than a sequential scan.

> [!PRINCIPLE] Core principle
> Never dual-write to a database and a message broker. Commit business state and an outbox event in one local ACID transaction, stream the outbox with a polling relay or CDC for at-least-once delivery, and pair every consumer with a transactional deduplication check.
