---
title: "Multi-region failover, split-brain hazards, and chaos drills"
date: 2027-01-01
summary: "How to choose between Multi-AZ, Active-Passive, and Active-Active topologies using RPO and RTO, avoid DNS failover split-brain, and run bounded-blast-radius chaos Game Days."
series: microservices
order: 503
part: Operating, migrating and walkthrough
draft: false
---

**What you'll learn:** how Multi-Availability Zone (Multi-AZ), Active-Passive, and Active-Active topologies trade off Recovery Point Objective (RPO) and Recovery Time Objective (RTO), why naive Domain Name System (DNS) failover causes split-brain, and how to run steady-state chaos engineering Game Days with a bounded blast radius.

An untested disaster recovery plan is just a wish. Teams routinely pay for a second cloud region only to discover during a real outage that the standby database has stale schemas, the secondary region lacks API quotas, or promoting the replica created two active primaries that corrupted customer orders.

Resilience at regional scale starts with picking the right redundancy model for your actual data-loss and downtime budgets, then proving it works under controlled failure.

## Multi-AZ vs Multi-Region topologies

Two numbers govern every failover architecture:
- **Recovery Point Objective (RPO):** the maximum age of data you can afford to lose (for example, 0 seconds for financial ledgers vs 60 seconds for analytics events).
- **Recovery Time Objective (RTO):** the maximum time the service may stay unavailable while failing over (for example, 30 seconds vs 15 minutes).

| Topology | Typical RPO | Typical RTO | Write complexity | Relative cost |
| --- | --- | --- | --- | --- |
| **Multi-AZ** (single region) | 0 seconds (synchronous replication) | 10–60 seconds (automated failover) | Low; single primary, < 2 ms inter-AZ latency | 1.2×–1.5× |
| **Multi-Region Active-Passive** (warm standby) | 1–60 seconds (async replication lag) | 2–15 minutes (fencing + promotion + traffic shift) | Low; one writable region at a time | 1.6×–2.0× |
| **Multi-Region Active-Active** (multi-writer) | ~0 seconds | < 30 seconds (traffic drains to surviving regions) | Very high; 80–150 ms cross-region RTT, conflict resolution | 2.5×–4.0× |

**Multi-AZ** should be your default baseline. Availability Zones inside one region sit kilometers apart with independent power and cooling, yet remain close enough (< 2 ms round-trip) for synchronous database replication and zero data loss.

Only move to **Multi-Region** when a whole-region outage (regional control-plane failure, fiber cut, or regulatory requirement) breaks your business SLA. Between the two multi-region models, **Active-Passive warm standby**—where the secondary region runs scaled-down stateless pods and a continuously replicating read replica ready to scale up—is far safer for most SaaS workloads than **Active-Active**. True Active-Active forces you straight into cross-ocean latency and conflicting concurrent writes (see [Distributed fallacies, CAP, and PACELC](/blog/distributed-fallacies-and-cap-pacelc)). If you truly need local writes on two continents, prefer **regional cell sharding** (homing each tenant's data in one region) over multi-primary writes on the same row.

## DNS failover and split-brain hazards

Domain Name System (DNS) failover—updating an `A` or `CNAME` record to point to the standby region when health checks fail—has two notorious traps.

First, **DNS Time to Live (TTL) is a hint, not a guarantee**. Even with a 30-second TTL, corporate recursive resolvers and JVM/Node HTTP keep-alive pools often keep sending traffic to the old IP for minutes. Where latency and fast cutover matter, front your regions with a global **Border Gateway Protocol (BGP) Anycast** edge proxy (such as Cloudflare, AWS Global Accelerator, or Cloud Load Balancing) so traffic shifts in seconds without waiting for client DNS caches to expire.

Second, **uncoordinated failover causes split-brain**. Imagine a network partition where external health checkers cannot reach Region A, so automation promotes Region B's database to primary—yet Region A is still healthy and accepting writes from mobile clients whose DNS has not refreshed. Now both regions accept conflicting writes to the same customer balance or inventory row, and reconciling them afterward requires painful manual forensics.

```yaml
# BAD: blind automated DNS failover on a single health check with no primary fencing
failover_policy:
  trigger: region_a_http_5xx_for_30s
  actions:
    - promote_db: region-b-replica        # Region A may still be accepting writes!
    - update_dns: { target: region-b, ttl: 300 }

# FIXED: fenced failover runbook with lease revocation and edge traffic shift
failover_policy:
  trigger: quorum_health_check_failed_3_of_5_probes_for_120s
  approval: break_glass_oncall_confirm    # Avoids flapping on transient network blips
  actions:
    - fence_primary: revoke_region_a_db_writer_role_and_sg_egress
    - verify_replication_drain: max_lag_seconds=5
    - promote_db: region-b-replica
    - shift_anycast_weights: { region_a: 0, region_b: 100 }
    - scale_standby_asg: { service: order, min_replicas: 12 }
```

> [!WARNING] Never auto-promote a cross-region database on a single probe failure
> A transient ISP route flap can look identical to a regional outage from one vantage point. Require multi-region quorum health probes, explicitly fence the old primary (revoke write credentials or security-group egress) before promoting the standby, and use monotonic [fencing tokens](/blog/distributed-locks-fencing-and-clocks) so stale leaders cannot commit late writes.

## Steady-state chaos engineering and bounded Game Days

Chaos engineering is often misunderstood as randomly killing production pods on a Friday afternoon. In practice, disciplined chaos engineering is a controlled experiment with four steps:

1. **Define the steady state** using user-facing Service Level Indicators (SLIs), such as checkout success rate ≥ 99.9% and P99 latency < 400 ms (see [Distributed observability: OpenTelemetry, tracing, and SLO alerts](/blog/distributed-observability-otel-and-tracing)).
2. **State a falsifiable hypothesis:** "If `payment-service` in `az-1b` slows by 800 ms, `order-service` trips its circuit breaker within 10 seconds, sheds excess load, and keeps overall checkout error rate under 0.5%."
3. **Inject the fault with a bounded blast radius**—for example, only in one Availability Zone or only on requests carrying a synthetic test header—and attach an **automatic abort condition** that stops the experiment immediately if real error budgets burn faster than expected.
4. **Fix what broke and automate the regression check.** Most first-time Game Days uncover mundane surprises: missing timeouts, retry storms amplifying traffic 5× (see [Timeouts, retries, jitter, and retry storms](/blog/timeouts-retries-jitter-and-retry-storms)), or standby auto-scalers hitting cloud vCPU quotas.

```yaml
# BAD: unbounded chaos targeting every production pod with no time limit or safety stop
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: kill-all-payments
spec:
  action: pod-kill
  mode: all
  selector:
    namespaces: [production]
    labelSelectors: { app: payment-service }

# FIXED: bounded single-AZ latency drill targeting one canary replica for 2 minutes
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: payment-az1b-latency-drill
spec:
  action: delay
  mode: fixed
  value: "1"                              # Affect only 1 pod in one AZ
  selector:
    namespaces: [production]
    labelSelectors: { app: payment-service, track: canary, topology.kubernetes.io/zone: us-east-1b }
  delay:
    latency: "800ms"
    jitter: "100ms"
  duration: "2m"                          # Hard ceiling; aborted earlier by SLO watcher if error > 0.5%
```

Run scheduled **Game Days** quarterly during business hours with the whole on-call team watching dashboards, practicing both fault injection and a real traffic drain out of one AZ (and, for multi-region systems, a full regional evacuation).

## Verifying failover and resilience in CI

You cannot run a full AWS regional outage on every pull request, but you can prevent the most common failover regressions automatically in CI:

- **Infrastructure parity check:** Validate Terraform plans in CI so every resource change in the primary region (IAM roles, secrets references, database parameter groups, autoscaling limits) is mirrored in the warm-standby region.
- **Fault-injection tests:** Run Toxiproxy in your Testcontainers suite (see [Testing microservices: contracts, containers, and canary smoke tests](/blog/testing-microservices-contracts-and-containers)) to inject TCP blackholes and 2-second latency spikes between services, asserting that [circuit breakers and bulkheads](/blog/circuit-breakers-bulkheads-and-load-shedding) trip within SLA without leaking connections.
- **Drill scorecard:** Record actual measured RTO and RPO from each quarterly Game Day alongside your SLO review; if measured RTO drifts above target, treat it as a P1 engineering bug.

> [!PRINCIPLE] Core principle
> Redundancy that has never been exercised will fail when you need it most. Pick Multi-AZ or Active-Passive based on real RPO and RTO budgets, fence the old primary before promoting a standby to prevent split-brain, and prove resilience through bounded, hypothesis-driven chaos Game Days.
