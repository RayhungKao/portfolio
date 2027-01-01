---
title: "Zero-downtime rollouts, canary releases, and feature flags"
date: 2027-01-01
summary: "How rolling updates, blue-green switches, metric-gated canaries, traffic shadowing, feature flags, and expand-and-contract schema migrations let teams ship continuously without breaking live users."
series: microservices
order: 404
part: Resilience under traffic and failure
draft: false
---

**What you'll learn:** how rolling updates, blue-green, canary, and traffic shadowing compare, how automated metric gates roll back bad canaries in seconds, why feature flags decouple deployment from release, and how expand-and-contract database migrations keep old and new pods running safely side by side.

Even with rock-solid health probes and graceful shutdown from [Service discovery, load balancing, and probes](/blog/service-discovery-load-balancing-and-probes), most production outages are not caused by hardware failures—they are caused by deployments. A new build ships a subtle memory leak, a slow query, or a breaking database migration, and within minutes the entire fleet is serving `500` errors.

Zero-downtime delivery rests on two ideas: **limit the blast radius** of every change as traffic shifts to new code, and **guarantee backward compatibility** during the window when version `N` and version `N+1` run simultaneously.

## Four deployment strategies compared

Teams choose a rollout strategy based on blast-radius tolerance, infrastructure budget, and how fast they need to roll back:

| Strategy | How traffic shifts | Rollback speed | Primary trade-off |
| --- | --- | --- | --- |
| Rolling update | Replaces pods in small batches (`maxUnavailable: 0`, `maxSurge: 25%`). | Minutes (re-deploys previous revision). | Old and new versions coexist; a bad build can still reach a large fraction of users before detection. |
| Blue-Green | Spins up a full parallel fleet (`green`), verifies it, then flips the router from `blue` to `green` in one cutover. | Seconds (flip router back to `blue`). | Temporarily doubles compute capacity; cutover is all-or-nothing. |
| Canary release | Routes a tiny slice of real traffic (1% → 5% → 25% → 100%) to the new version while comparing metrics against the baseline. | Seconds (shift weight back to 0%). | Requires L7 traffic splitting and reliable Service Level Indicator (SLI) telemetry. |
| Traffic shadowing (mirroring) | Copies live read requests asynchronously to the new version and discards its responses before returning to users. | Zero user impact (not on the live path). | Must strip or isolate side effects (never shadow `POST /payments/charge` against a live gateway). |

## Automated metric-gated canary rollbacks

A manual canary where an engineer watches a dashboard for 30 minutes rarely scales past a handful of deploys per day. Production progressive delivery controllers (such as Argo Rollouts or Flagger) automate promotion by querying live Golden Signals—error rate, P99 latency, and saturation—at every step.

```yaml
# Automated canary with strict metric gates (Argo Rollouts example).
strategy:
  canary:
    steps:
      - setWeight: 5
      - pause: { duration: 3m }
      - analysis:
          templates:
            - templateName: checkout-slo-gate
      - setWeight: 25
      - pause: { duration: 5m }
      - analysis:
          templates:
            - templateName: checkout-slo-gate
      - setWeight: 100
```

If the `checkout-slo-gate` template sees `5xx` error rate exceed `0.5%` or P99 latency climb more than `20%` above the baseline pods, the controller aborts the rollout automatically and shifts 100% of traffic back to the stable revision—often before a human even receives a page. Good canary gates depend on clean distributed telemetry, covered in [Distributed observability, OpenTelemetry, and tracing](/blog/distributed-observability-otel-and-tracing).

## Decoupling deploy from release with feature flags

Deploying code to production servers (**deploy**) and exposing a new behavior to users (**release**) are two different events. **Feature flags** separate them.

With feature flags, you can merge incomplete or high-risk changes behind a flag that defaults to `false`, deploy them continuously on the main branch, and then turn the feature on progressively:

1. **Internal staff only** (targeted by email domain or organization identifier).
2. **Beta tenants** (opt-in accounts).
3. **Percentage ramp** (1% → 10% → 50% → 100% using a deterministic hash of `tenant_id` so a user never flips back and forth between refreshes).

If the new pricing engine miscalculates discounts at 10% rollout, flipping the flag back to `false` acts as an **instant kill switch** in milliseconds—no container rebuild, no pipeline wait, and no rollback of unrelated commits bundled in the same release.

> [!WARNING] Treat release flags as short-lived debt
> Every flag adds a code branch that multiplies your test matrix. Distinguish short-lived **release flags** (must carry an owner and an expiration date, and be deleted within 1–2 sprints after 100% rollout) from long-lived **ops/kill-switch flags** (like disabling an expensive recommendation widget during Black Friday). Never leave dead branches accumulating in core handlers.

## Expand-and-contract database migrations

During any rolling update, blue-green switch, or canary release, **old pods (`v1`) and new pods (`v2`) share the same database simultaneously**. A destructive Data Definition Language (DDL) migration breaks the live fleet instantly:

```sql
-- Bad: renaming or dropping a column in one step breaks every running v1 pod.
ALTER TABLE customers RENAME COLUMN full_name TO display_name;
-- v1 pods immediately fail with: ERROR: column "full_name" does not exist
```

The same failure happens if you add a `NOT NULL` column without a default, or tighten a constraint that `v1` does not populate yet.

To achieve true zero-downtime schema changes, use the **expand-and-contract** pattern across three separate deployments:

1. **Expand (Deploy 1):** Add the new nullable column (`display_name`) alongside `full_name` using an online, non-blocking DDL operation. Deploy `v2`, which **dual-writes** both `full_name` and `display_name` and reads `COALESCE(display_name, full_name)`. Both `v1` and `v2` work cleanly.
2. **Backfill (Background job):** Copy historical rows from `full_name` into `display_name` in small throttled batches (for example, 1,000 rows per transaction) so you do not saturate database Input/Output Operations Per Second (IOPS) or replication lag. Once backfill finishes, add a `NOT VALID` check constraint and validate it online.
3. **Contract (Deploy 2 & 3):** Deploy `v3`, which reads and writes only `display_name`. Only after `v1` and `v2` are completely terminated and no rollback to them is needed, run a final migration to drop `full_name`.

The exact same backward-compatibility rule applies to API contracts and event schemas—never rename or remove a field in one step. See [Synchronous RPC, REST, gRPC, and schema evolution](/blog/sync-rpc-rest-grpc-and-schema-evolution) for wire-level evolution rules.

## Operational trade-offs

| Practice | What you gain | What you pay |
| --- | --- | --- |
| Metric-gated canary releases | Catches subtle regressions on 1–5% of traffic automatically | Low-traffic services may lack statistical significance within a 3-minute pause window |
| Traffic shadowing | Tests real production payloads with zero user-facing errors | Doubles downstream read load unless dependencies are stubbed; dangerous for mutating endpoints |
| Feature flags | Sub-second kill switch and trunk-based dark launches | Flag sprawl and untested flag combinations if cleanup is not enforced |
| Expand-and-contract migrations | Zero downtime and safe instant rollback during schema changes | Turns a 1-PR rename into 3 coordinated deploys over several days |

## Verifying zero-downtime rollouts in CI

Because deployment failures happen at the boundary between versions, Continuous Integration (CI) must explicitly test version skew and migration safety:

1. **Migration safety linter:** Run a static SQL migration checker (such as `squawk` or `strong_migrations`) in CI to fail any pull request containing `DROP COLUMN`, `RENAME COLUMN`, `ALTER COLUMN TYPE`, or lock-heavy `CREATE INDEX` without `CONCURRENTLY`.
2. **N-1 compatibility test:** Apply the pull request's new database migrations to a test database, then run the **previous release's (`v1`) integration test suite** against the newly migrated schema. If `v1` fails, the migration is not safe for zero-downtime rollout.
3. **Feature-flag matrix tests:** Run unit and API tests with each active release flag toggled both `false` and `true` to confirm the default-off path has zero regressions and the kill switch actually restores baseline behavior.
4. **Canary analysis query validation:** Validate Prometheus Query Language (PromQL) or Datadog query syntax and rollout manifest schemas in CI so a typo in a metric gate never blocks an urgent rollback.

> [!PRINCIPLE] Core principle
> Safe continuous delivery assumes old and new code will always overlap in production. Shift traffic gradually behind automated metric gates, decouple release from deploy with short-lived feature flags, and evolve every schema via expand-and-contract.
