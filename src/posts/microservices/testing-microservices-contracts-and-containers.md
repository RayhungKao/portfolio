---
title: "Testing microservices: contracts, containers, and canary smoke tests"
date: 2027-01-01
summary: "Why shared-staging end-to-end test suites flake and block independent deploys, and how to replace them with Consumer-Driven Contract testing, hermetic Testcontainers suites, and thin canary smoke checks."
series: microservices
order: 502
part: Operating, migrating and walkthrough
draft: false
---

**What you'll learn:** why full-mesh shared-staging end-to-end (E2E) tests collapse as service counts grow, how Consumer-Driven Contract (CDC) tests and schema checks prevent silent breaking changes, how to run hermetic component tests against real PostgreSQL and Kafka using Testcontainers, and how thin canary smoke tests verify production wiring.

The whole point of microservices is independent deployment: the Order team should ship without asking the Inventory, Payment, and Notification teams to freeze their pipelines. Yet many organizations accidentally erase that benefit by gating every release on a shared staging environment where all twenty services must be healthy at the same time.

## Why shared-staging end-to-end suites fail at scale

Shared staging looks reassuring on a diagram, but the reliability math works against you immediately. If a checkout flow touches 15 services and each service is healthy in staging 98% of the time (between half-finished feature branches, schema migrations, and flaky third-party sandboxes), the probability that all 15 are green at the same moment is `0.98^15 ≈ 74%`. One in four CI runs fails for a reason unrelated to your pull request.

Worse, shared staging creates lockstep queues: Team A breaks a test user fixture, Team B's build turns red, and engineers start clicking "re-run failed jobs" until something passes. You end up with a distributed monolith whose deployment speed is slower than the monolith you left behind.

Instead of relying on one fragile full-mesh environment, split verification into four isolated layers:

| Layer | Scope | Dependencies | Speed | What it catches |
| --- | --- | --- | --- | --- |
| Unit tests | Pure domain logic | None | Milliseconds | Pricing math, state transitions, validation edge cases |
| Hermetic component tests | One service + its own storage | Real PostgreSQL, Redis, Kafka via Testcontainers; stubbed peer APIs | Seconds | SQL bugs, transaction isolation, migrations, outbox writes, serialization |
| Contract & schema checks | Pairwise service boundaries | Pact Broker, OpenAPI (`oasdiff`), Protobuf (`buf breaking`) | Seconds | Renamed fields, changed status codes, broken wire formats |
| Canary smoke tests | Live production slice (1–5%) | Real cloud IAM, TLS, DNS, secrets | 1–3 minutes | Misconfigured secrets, broken routing, real runtime regressions |

## Consumer-Driven Contract testing and schema verification

When you stop running live peer services in CI, you need proof that the stubs in your component tests still match what the real upstream service returns. **Consumer-Driven Contract (CDC)** testing—commonly implemented with **Pact**—closes that gap without spinning up both services together.

Here is the loop:
1. The **consumer** (say, `order-service`) runs a fast unit test against a local Pact mock server declaring the exact HTTP or message interaction it expects from `inventory-service`.
2. Pact emits a contract JSON file and uploads it to a **Pact Broker** tagged with the consumer's Git commit.
3. In `inventory-service`'s own CI pipeline, Pact replays every registered consumer's expectations against the real `inventory-service` HTTP handler (backed by test state). If `inventory-service` renamed `available_qty` to `stock_count`, its own CI fails immediately before merge.
4. Before deploying, either service runs `pact-broker can-i-deploy` to verify that its version has a green verification matrix against every version currently in production.

```ts
// BAD: a hand-written mock in Order tests that silently drifts when Inventory renames a field
vi.spyOn(inventoryClient, 'reserve').mockResolvedValue({
  reservationId: 'res_123',
  status: 'RESERVED', // Inventory actually changed this to "CONFIRMED" last week
})

// FIXED: Pact consumer contract test that records the expectation and verifies it against Inventory
import { PactV4, MatchersV3 } from '@pact-foundation/pact'

const provider = new PactV4({ consumer: 'order-service', provider: 'inventory-service' })

test('reserves stock for an order', async () => {
  await provider
    .addInteraction()
    .given('SKU-42 has 10 units in stock')
    .uponReceiving('a stock reservation request')
    .withRequest('POST', '/v1/reservations', (builder) => {
      builder.headers({ 'Content-Type': 'application/json' }).jsonBody({ sku: 'SKU-42', qty: 2 })
    })
    .willRespondWith(201, (builder) => {
      builder.jsonBody({
        reservationId: MatchersV3.string('res_123'),
        status: MatchersV3.regex('RESERVED', '^(RESERVED|BACKORDERED)$'),
      })
    })
    .executeTest(async (mockServer) => {
      const res = await reserveInventory(mockServer.url, { sku: 'SKU-42', qty: 2 })
      expect(res.status).toBe('RESERVED')
    })
})
```

Contract tests work best for internal service-to-service boundaries where you control both sides. For public APIs or event streams with dozens of unknown consumers, pair CDC with **schema-first compatibility checks** (`buf breaking` for Protocol Buffers (Protobuf) and `oasdiff breaking` for OpenAPI, see [Synchronous RPC: REST, gRPC, and schema evolution](/blog/sync-rpc-rest-grpc-and-schema-evolution)) so providers cannot remove fields or narrow types even if a consumer has not published a pact.

## Hermetic component tests with Testcontainers

Contract tests prove your API shape matches your neighbors, but they do not prove your own service works with its database or message broker. Mocking `pg.Pool` or `redis.get` in unit tests is notoriously leaky: mocks never fail on a PostgreSQL `UNIQUE` constraint violation, a deadlocking `SELECT ... FOR UPDATE`, a malformed JSONB query, or a broken migration script.

**Testcontainers** runs real, disposable Docker containers (PostgreSQL, Redis, Kafka, LocalStack) directly from your test code, binding each container to a random ephemeral port so parallel test runs never collide. Only external peer services are stubbed—and those stubs are kept honest by your contract tests.

```ts
// BAD: mocking the database hides SQL syntax errors, transaction bugs, and constraint violations
const db = { query: vi.fn().mockResolvedValue({ rows: [{ id: 'ord_1' }] }) }
await createOrderWithOutbox(db, sampleOrder)
expect(db.query).toHaveBeenCalledTimes(2) // passes even if both queries are NOT in a transaction!

// FIXED: hermetic component test using a real PostgreSQL container via Testcontainers
import { PostgreSqlContainer } from '@testcontainers/postgresql'
import { Pool } from 'pg'

const container = await new PostgreSqlContainer('postgres:16-alpine').start()
const pool = new Pool({ connectionString: container.getConnectionUri() })
await runMigrations(pool)

test('writes order and outbox row atomically', async () => {
  await createOrderWithOutbox(pool, { id: 'ord_1', sku: 'SKU-42', totalCents: 4900 })

  const order = await pool.query('SELECT status FROM orders WHERE id = $1', ['ord_1'])
  const outbox = await pool.query('SELECT event_type FROM outbox WHERE aggregate_id = $1', ['ord_1'])

  expect(order.rows[0].status).toBe('PENDING')
  expect(outbox.rows[0].event_type).toBe('order.created')
})
```

This single test validates your real migrations, SQL syntax, foreign keys, and atomic [Transactional Outbox](/blog/transactional-outbox-cdc-and-idempotency) behavior in under three seconds—with zero shared staging database.

**Operational trade-offs:** Starting a fresh Postgres and Kafka container for every individual test case is too slow. Instead, start containers once per test suite (`beforeAll`), run migrations once, and isolate individual tests with either a rolled-back transaction or a fast `TRUNCATE ... CASCADE` in `beforeEach`. Your CI runners also need Docker-in-Docker (or rootless Docker) enabled.

## Thin production canary smoke tests

Even with 100% contract and Testcontainers coverage, some bugs only exist in production: an expired Mutual Transport Layer Security (mTLS) certificate, a missing AWS IAM permission, a misrouted Kubernetes Ingress rule, or a typo in a production secret.

Do not try to reproduce all of production in staging. Instead, ship behind a progressive **canary rollout** (see [Zero-downtime rollouts, canary releases, and feature flags](/blog/zero-downtime-rollouts-canary-and-flags)) routing 1–5% of traffic to the new release, and run a **thin synthetic smoke test**—two or three critical happy-path checks (for example, health probe + read catalog + synthetic test checkout)—against the canary while watching its [SLO burn-rate metrics](/blog/distributed-observability-otel-and-tracing).

> [!WARNING] Keep synthetic smoke traffic isolated from real business state
> Tag every smoke request with a dedicated header (such as `X-Synthetic-Check: true`) and a sandbox tenant ID so payment gateways use test mode, fulfillment skips real warehouse shipping, and revenue dashboards filter out synthetic orders automatically. Never run high-volume load tests as a production smoke check.

## Verifying contracts and containers in CI

Wire all three pre-deploy checks into each service's own CI pipeline so every repository can verify and ship independently:

```yaml
# .github/workflows/ci.yml (per-service pipeline, zero shared staging dependency)
jobs:
  component-and-contract-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - name: Run hermetic Testcontainers suite (real Postgres + Kafka)
        run: npm run test:component
      - name: Verify Pact provider contracts against real handlers
        run: npm run test:pact:verify
      - name: Check OpenAPI / Protobuf breaking changes
        run: buf breaking --against '.git#branch=main'
      - name: Gate deploy on Pact compatibility matrix
        run: npx pact-broker can-i-deploy --pacticipant order-service --version ${{ github.sha }} --to-environment production
```

> [!PRINCIPLE] Core principle
> Shared-staging E2E suites turn independent microservices back into a lockstep monolith. Replace full-mesh staging gates with hermetic Testcontainers tests for internal correctness, Consumer-Driven Contracts and schema checks for cross-service compatibility, and thin production canary smoke tests for live infrastructure wiring.
