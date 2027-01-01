---
title: "Modular monolith vs. microservices"
date: 2027-01-01
summary: "When splitting a modular monolith into microservices actually pays off, how Conway's Law shapes service boundaries, and the full reference architecture with its distributed failure surfaces."
series: microservices
order: 101
part: Foundations and failure model
draft: false
---

**What you'll learn:** when splitting a modular monolith into microservices actually pays off (and when it slows you down), how Conway's Law and the inverse Conway maneuver drive architecture, what operational tax you take on with every service boundary, and how a production microservices reference architecture maps every distributed failure surface.

Most engineering teams ask "Should we use microservices?" as if it were a technical upgrade from a monolith. It is not. Microservices are an organizational and scaling trade-off: you exchange in-process function calls and single-database transactions for independent deployments, isolated failure domains, and independent horizontal scaling. If you do not yet have the team size, traffic asymmetry, or compliance isolation that requires those properties, splitting early trades fast local refactors for network latency, partial outages, and distributed debugging.

## Why most teams split too early

A **monolith** is a single deployable unit, not necessarily a ball of mud. A **modular monolith** keeps one deployment artifact and one database cluster while enforcing strict internal module boundaries, clear public interfaces, and isolated schemas per domain. **Microservices** take the next step: each domain runs in its own process, owns its own private database, and communicates exclusively over the network via Application Programming Interfaces (APIs) or asynchronous events.

| Dimension | Modular monolith | Microservices |
| --- | --- | --- |
| Deployment unit | One artifact, one Continuous Integration / Continuous Delivery (CI/CD) pipeline | Independent artifact and release cadence per service |
| Internal communication | In-process method calls (nanoseconds, compile-time checked) | Network Remote Procedure Calls (RPCs) or message brokers (milliseconds, can fail) |
| Data consistency | Local Atomicity, Consistency, Isolation, Durability (ACID) transactions | Eventual consistency, Sagas, and Transactional Outbox |
| Scaling granularity | Scale the whole application together | Scale hot services (such as Inventory or Checkout) independently |
| Operational tax | One runtime, one log stream, simple local debugging | Service discovery, distributed tracing, contract tests, mutual Transport Layer Security (mTLS) |

Splitting pays off in four concrete situations:

- **Independent team velocity.** Multiple stream-aligned teams (typically 30+ engineers across 4+ teams) keep blocking each other on shared release trains, merge conflicts, or coupled database migrations.
- **Asymmetric scaling or hardware needs.** A Software as a Service (SaaS) platform's image-processing worker needs Graphics Processing Units (GPUs) and bursts to 200 replicas during peak hours, while its Billing service needs two high-memory replicas with strict audit logging.
- **Blast-radius and compliance isolation.** Payment Card Industry Data Security Standard (PCI DSS) workloads or multi-tenant secrets must live in a locked-down network segment with separate Identity and Access Management (IAM) roles and audit boundaries.
- **Independent technology lifecycles.** A Python machine-learning inference service and a Go high-throughput ingestion gateway need different runtimes, memory profiles, and upgrade schedules.

Splitting hurts when a six-person startup extracts eight services before product-market fit. Every domain change now spans three pull requests, two backward-compatible schema migrations, and a coordinated rollout. You pay the full operational tax without collecting the organizational dividend.

## Conway's Law and the inverse Conway maneuver

In 1967, Melvin Conway observed that organizations design systems whose structure mirrors their communication paths. If a single platform team owns a shared database while three feature teams build features on top of it, your "microservices" will quietly collapse into a **distributed monolith**: every feature still requires coordinated deploys across all services because they share tables and release gates.

The **inverse Conway maneuver** deliberately designs team topology first so the desired architecture emerges naturally:

1. **Assign one bounded domain per stream-aligned team.** The Orders team owns the Orders service, its private database, its Service Level Objectives (SLOs), and its on-call rotation.
2. **Eliminate shared-database ownership.** No team can run `SELECT` or `JOIN` against another team's tables; cross-domain data moves only through versioned APIs or published events.
3. **Invest in a thin platform layer.** Before multiplying services, standardize logging, metrics, CI templates, and deployment pipelines so feature teams do not reinvent infrastructure per service.

Without team independence, microservices give you the worst of both worlds: network-call latency paired with monolith-style release coordination. For a deeper look at how team boundaries and migration sequencing work together, see [Migrating from a monolith and team topology](/blog/migrating-from-monolith-and-team-topology).

## The microservices reference architecture and failure-surface map

Once you decide to split, every arrow between boxes becomes an unreliable network hop. The diagram below shows the five-layer reference architecture used throughout this series—from client entry through edge routing, east-west service calls, private databases, and the asynchronous event bus—along with the exact points where distributed systems fail.

![Microservices reference architecture](diagram:microservices-reference-architecture)

Walk the diagram from left to right and notice how each layer introduces a distinct failure surface:

1. **North-South Entry (Edge, API Gateway, Backend for Frontend).** Burst traffic or Distributed Denial of Service (DDoS) attacks hit this layer first. Without rate limiting, authentication offloading, and load shedding, a traffic spike floods every downstream service. See [API Gateway, BFF, and service mesh](/blog/api-gateway-bff-and-service-mesh).
2. **Domain Services (East-West mTLS).** Orders, Inventory, and Payments communicate over encrypted, identity-verified links. When Inventory slows down under load, naive synchronous retries from Orders multiply traffic and trigger a **cascading failure** and retry storm. See [Timeouts, retries, jitter, and retry storms](/blog/timeouts-retries-jitter-and-retry-storms) and [Circuit breakers, bulkheads, and load shedding](/blog/circuit-breakers-bulkheads-and-load-shedding).
3. **Database-per-Service.** Each service owns a private data store—PostgreSQL for Orders and Payments, Redis plus a primary database for Inventory. Zero shared databases means cross-service workflows cannot use a single ACID transaction; they rely on the Transactional Outbox and Sagas. See [Database per service, CQRS, and composition](/blog/database-per-service-cqrs-and-composition) and [Saga pattern and compensating actions](/blog/saga-pattern-and-compensating-actions).
4. **Async Bus and Observability.** A message broker such as Apache Kafka or Amazon Simple Queue Service (SQS) decouples services and absorbs spikes, but introduces duplicate deliveries, poison-pill messages that crash consumers in a loop, and broken trace context across async hops. See [Async messaging, queues, streams, and DLQ](/blog/async-messaging-queues-streams-and-dlq) and [Distributed observability, OpenTelemetry, and tracing](/blog/distributed-observability-otel-and-tracing).

Every production outage in a microservices system traces back to one of four root failure modes: **traffic spikes** (unbounded queues exhausting threads or connections), **network partitions** (requests timing out after the server already committed), **node crashes** (in-flight state lost mid-workflow), and **distributed data drift** (two services disagreeing on whether an order was paid or reserved).

## Bad vs. fixed: enforcing module boundaries before you split

The safest path to microservices is starting with a modular monolith whose internal seams are already clean enough to extract. If your monolith allows arbitrary cross-module imports and direct cross-table SQL joins, extracting a service later requires a risky rewrite.

**Bad:** the `orders` module imports internal database repositories from `inventory` and `payments`, creating invisible coupling that breaks the moment any module moves to its own process.

```ts
// Bad: orders reaches directly into inventory's internal repository and tables
import { inventoryDb } from '../inventory/internal/db.ts';
import { deductStockRow } from '../inventory/internal/stockRepo.ts';

export async function placeOrder(orderId: string, sku: string, qty: number) {
  // Cross-domain SQL transaction coupled to another module's private schema
  return inventoryDb.transaction(async (tx) => {
    await deductStockRow(tx, sku, qty);
    await tx.query(
      'INSERT INTO orders (id, sku, qty, status) VALUES ($1, $2, $3, $4)',
      [orderId, sku, qty, 'CONFIRMED']
    );
  });
}
```

**Fixed:** each module exposes a narrow, versioned facade (`index.ts`) with explicit request/response Data Transfer Objects (DTOs) and an idempotency key. Internally, `orders` writes only to its own schema and calls `inventory` through an interface that can later be swapped from an in-process adapter to an HTTP or gRPC client without rewriting business logic.

```ts
// Fixed: orders depends only on InventoryPort, never on inventory's database
export interface InventoryPort {
  reserveStock(input: {
    idempotencyKey: string;
    sku: string;
    qty: number;
  }): Promise<{ reservationId: string }>;
}

export async function placeOrder(
  deps: { ordersRepo: OrdersRepo; inventory: InventoryPort },
  cmd: { orderId: string; sku: string; qty: number }
) {
  const { reservationId } = await deps.inventory.reserveStock({
    idempotencyKey: `order:${cmd.orderId}`,
    sku: cmd.sku,
    qty: cmd.qty,
  });

  return deps.ordersRepo.createConfirmedOrder({
    orderId: cmd.orderId,
    sku: cmd.sku,
    qty: cmd.qty,
    reservationId,
  });
}
```

Notice what this refactor achieves: even while both modules still deploy inside one binary, the seam already respects data ownership, explicit contracts, and idempotency. When team size or scaling demands extraction, you replace the in-process `InventoryPort` implementation with a network client and a Saga workflow.

## Verifying architecture boundaries in CI

Architectural rules that live only in wiki pages decay within a sprint. Enforce module boundaries automatically in Continuous Integration (CI) using a dependency linter such as `dependency-cruiser` (for TypeScript/JavaScript) or ArchUnit (for Java/Kotlin) so no pull request can reintroduce cross-module internal imports.

```json
{
  "forbidden": [
    {
      "name": "no-cross-module-internals",
      "severity": "error",
      "comment": "Modules may only import another module's public index.ts contract.",
      "from": { "path": "^src/modules/([^/]+)/" },
      "to": {
        "path": "^src/modules/(?!$1/)[^/]+/internal/",
        "pathNot": "^src/modules/[^/]+/index\\.ts$"
      }
    },
    {
      "name": "no-circular-module-deps",
      "severity": "error",
      "from": { "path": "^src/modules/" },
      "to": { "circular": true }
    }
  ]
}
```

Run `npx depcruise src/modules --config .dependency-cruiser.cjs` as a required pull-request check alongside a schema-ownership check verifying that each module's migrations touch only its own database schema. If a team cannot keep boundaries clean inside a modular monolith, splitting into microservices will only turn compile-time coupling into runtime outages.

> [!WARNING] Operational tax warning
> Never extract a microservice solely to achieve "clean code." Clean code comes from enforced module boundaries and automated CI checks; microservices add network hops, distributed failure modes, and operational overhead that only pay off when you need independent deployment, scaling, or isolation.

> [!PRINCIPLE] Core principle
> Start with a modular monolith that enforces strict domain boundaries and private data ownership in CI; extract a microservice only when team autonomy, asymmetric scaling, or blast-radius isolation justifies the distributed operational tax.
