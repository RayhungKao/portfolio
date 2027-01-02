---
title: "Saga pattern and compensating actions"
date: 2027-01-01
summary: "Why Two-Phase Commit (2PC) breaks down across microservices, how choreography and orchestration sagas coordinate multi-service workflows, and how semantic locks, pivot transactions, and idempotent compensations handle partial failure."
series: microservices
order: 302
part: Distributed data and coordination
draft: false
---

**What you'll learn:** why Two-Phase Commit (2PC) does not scale across independent services, when to choose choreography versus orchestration sagas, how to design pivot transactions, semantic locks, and idempotent compensations, how to handle non-compensable side effects, and how to test saga failure paths in Continuous Integration (CI).

In a single database, a checkout flow that reserves stock, charges a payment method, and marks an order confirmed runs inside one Atomicity, Consistency, Isolation, Durability (ACID) transaction. If the card declines, `ROLLBACK` erases the stock reservation as if it never happened. Once each capability owns its own [database per service](/blog/database-per-service-cqrs-and-composition), that single database transaction is gone. You now have three independent stores and a network between them that can drop packets or stall at any moment.

## Why Two-Phase Commit fails across microservices

The classic textbook answer to distributed transactions is **Two-Phase Commit (2PC)**, standardized by eXtended Architecture (XA) transactions. A coordinator asks every participant to `PREPARE` (write to its Write-Ahead Log and hold row locks), waits for all votes, and then sends `COMMIT` or `ABORT`.

In a microservices architecture, 2PC breaks down for four practical reasons:

1. **Blocking on coordinator failure.** If the coordinator crashes after participants reply `PREPARED` but before it broadcasts `COMMIT`, participants must hold database locks indefinitely until the coordinator recovers. One stalled checkout locks inventory rows for every other shopper.
2. **Latency and availability collapse.** Every commit requires two round trips across every participant. If three services each offer 99.9% availability, a synchronous 2PC transaction across all three drops to 99.7%—and any slow participant holds locks across all peers.
3. **Heterogeneous storage and external APIs.** Modern systems span PostgreSQL, DynamoDB, Elasticsearch, and third-party payment gateways like Stripe. External Representational State Transfer (REST) Application Programming Interfaces (APIs) do not speak XA `PREPARE`.
4. **Tight temporal coupling.** 2PC forces every participating service to be online simultaneously, defeating one of the core reasons teams split services in the first place.

## The Saga pattern: local transactions plus compensations

A **Saga** replaces one distributed ACID transaction with a sequence of local transactions. Each step commits immediately to its own database and publishes an event or returns a result that triggers the next step. If step 3 fails, the saga does not roll back the database—those commits are already visible. Instead, it runs **compensating actions** in reverse order to semantically undo steps 2 and 1.

![Transactional Outbox and Saga compensation](diagram:microservices-saga-outbox)

Notice the fundamental shift in isolation: unlike ACID, sagas have **no automatic isolation** (the "I" in ACID is missing). Other requests can see an order in `PENDING` state or stock temporarily reserved while the saga is still running. That is why explicit state modeling matters so much.

### Choreography vs. orchestration

There are two ways to coordinate saga steps:

| Dimension | Choreography (event-driven) | Orchestration (central coordinator) |
| --- | --- | --- |
| Coordination | Each service listens to domain events and emits the next event | A dedicated orchestrator (state machine or workflow engine such as Temporal) commands each step |
| Visibility | Scattered across multiple service repositories; hard to see the full workflow at a glance | Explicit workflow definition and durable execution history in one place |
| Coupling | Services stay decoupled from a central controller, but risk hidden cyclic event dependencies | Orchestrator knows the participants, while participants stay simple and reusable |
| Error handling & timeouts | Awkward to implement step-level deadlines and complex retry policies | First-class timers, exponential backoff, and structured compensation loops |
| Best fit | Simple 2–3 step workflows with clear linear ownership | Multi-step business processes (checkout, onboarding, refund pipelines) with branching and deadlines |

For a checkout flow with inventory, payment, loyalty points, and shipping, orchestration almost always wins in maintainability. Choreography starts simple with two services and turns into a "pinball architecture" by service five, where nobody can tell which event triggers which compensation without grepping six repositories.

## Step types, pivot transactions, and semantic locks

Every step in a saga falls into one of three categories:

1. **Compensable transactions:** Steps before the point of no return that can be semantically undone—for example, `reserveStock` compensated by `releaseStock`, or `authorizeCard` compensated by `voidAuthorization`.
2. **The pivot transaction:** The single go/no-go step. If the pivot fails, compensate everything before it. If the pivot succeeds, the saga **must** roll forward to completion—for example, `capturePayment`.
3. **Retriable transactions:** Steps after the pivot that are guaranteed to eventually succeed with retries—for example, `createShipmentLabel` or `sendReceiptEmail`.

### Dealing with missing isolation: semantic locks

Because local transactions commit immediately, two concurrent requests can collide on in-flight state. Suppose an order is created in `PENDING` state while the saga reserves stock and charges the card. Without a guard, a user could click **Cancel** or modify shipping items mid-flight, racing with the payment capture.

A **semantic lock** is an application-level status flag written by the first local transaction (`PENDING_APPROVAL`, `RESERVING`, `CANCELLING`) that signals to other operations that a saga owns the record. Other endpoints inspect that status and either reject conflicting mutations with HTTP `409 Conflict` or queue them until the saga reaches a terminal state (`CONFIRMED` or `CANCELLED`).

```sql
-- BAD: Blindly updating an order while a saga is in flight
UPDATE orders
SET shipping_address = $2
WHERE id = $1;

-- FIXED: Enforce semantic lock via state guard and optimistic version
UPDATE orders
SET shipping_address = $2,
    version = version + 1
WHERE id = $1
  AND status = 'CONFIRMED'
  AND version = $3;
```

If zero rows are updated, the caller knows the order is still locked by an active saga (or already modified) and refuses the change cleanly.

## Writing idempotent compensating actions

Networks drop acknowledgements. An orchestrator may send `releaseStock(reservationId)` and time out waiting for the HTTP `200 OK`, even though Inventory already released the stock. When the orchestrator retries, the compensating action **must** be idempotent and safe to execute even if the forward step never finished (a "compensation before forward" race, sometimes called an empty compensation).

```ts
// BAD: Non-idempotent compensation that double-restores inventory on retry
export async function releaseStockBad(sku: string, qty: number) {
  await db.query('UPDATE inventory SET available = available + $1 WHERE sku = $2', [qty, sku]);
}

// FIXED: Idempotent compensation keyed by reservationId, handling empty compensations
export async function releaseStock(reservationId: string) {
  return db.transaction(async (tx) => {
    const res = await tx.query(
      `SELECT sku, qty, status FROM stock_reservations WHERE id = $1 FOR UPDATE`,
      [reservationId]
    );

    if (res.rowCount === 0) {
      // Forward step hasn't arrived yet: record a tombstone so a late reserve call is rejected
      await tx.query(
        `INSERT INTO stock_reservations (id, sku, qty, status)
         VALUES ($1, 'TOMBSTONE', 0, 'CANCELLED') ON CONFLICT (id) DO NOTHING`,
        [reservationId]
      );
      return { status: 'compensated_empty' };
    }

    const row = res.rows[0];
    if (row.status === 'RELEASED' || row.status === 'CANCELLED') {
      return { status: 'already_compensated' };
    }

    await tx.query(`UPDATE inventory SET available = available + $1 WHERE sku = $2`, [row.qty, row.sku]);
    await tx.query(`UPDATE stock_reservations SET status = 'RELEASED' WHERE id = $1`, [reservationId]);
    return { status: 'released' };
  });
}
```

Recording a tombstone when a compensation arrives before a delayed forward request prevents "hanging" resources: if the stale `reserveStock(reservationId)` packet arrives two seconds later, the unique primary key on `stock_reservations(id)` rejects it immediately.

## Handling non-compensable side effects

Some actions in the real world cannot be undone: you cannot un-send an email, un-ship a physical parcel, or un-trigger a customer webhook. Always place non-compensable actions **after the pivot transaction** as retriable steps, never before it.

When a side effect must happen earlier—for example, placing a hold on a customer's card—split it into a reversible first step (`authorize`, compensated by `void`) and an irreversible pivot (`capture`). If an external system truly cannot undo an action after a late failure, design a business-level forward compensation instead (such as issuing a refund credit memo or sending a follow-up cancellation notice) and route unexpected terminal failures to a [Dead Letter Queue (DLQ)](/blog/async-messaging-queues-streams-and-dlq) with operator alerting.

## Verifying in CI

Saga bugs rarely appear on the happy path; they hide in step-3 failures, retries, and timeouts. Your CI pipeline should exercise those paths automatically:

1. **Deterministic state-machine tests.** If you use an orchestrator (or Temporal workflows), run deterministic replay tests in CI that inject failures at every step index `1..N` and assert that compensations execute in strict reverse order.
2. **Chaos fault injection on compensations.** Force every compensating endpoint to fail twice with `503 Service Unavailable` or duplicate the request three times, verifying that inventory counts and ledger balances remain exact.
3. **Empty-compensation race test.** Invoke `releaseStock(id)` before `reserveStock(id)` in an integration test and assert that the late reservation is rejected rather than leaking stock.

> [!PRINCIPLE] Core principle
> Replace distributed 2PC locks with sagas of local transactions and reverse compensating actions. Put irreversible side effects after the pivot transaction, guard in-flight records with semantic locks, and make every forward and compensating step idempotent.
