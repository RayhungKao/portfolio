---
title: "Distributed observability: OpenTelemetry, tracing, and SLO alerts"
date: 2027-01-01
summary: "How to trace requests across HTTP, gRPC, and Kafka with OpenTelemetry, choose between head-based and tail-based sampling, correlate structured logs with trace IDs, and replace noisy alerts with SLO burn rates."
series: microservices
order: 501
part: Operating, migrating and walkthrough
draft: false
---

**What you'll learn:** how OpenTelemetry (OTel) propagates trace context across HTTP, gRPC, and Kafka, when to use head-based vs tail-based sampling, how to attach `trace_id` and `span_id` to structured logs, and how Rate, Errors, and Duration (RED), Utilization, Saturation, and Errors (USE), and Service Level Objective (SLO) burn-rate alerts prevent alert fatigue.

In a single-process monolith, a stack trace and one log file usually tell you why a checkout failed. In a microservices architecture, one `POST /orders` request fans out across an API gateway, an order service, an inventory service, a payment worker, and a message broker. Without correlated telemetry, an on-call engineer ends up grepping logs across twenty pods and guessing which downstream timeout caused the upstream 500.

Observability in distributed systems rests on three correlated signals—traces, logs, and metrics—tied together by a shared request identity rather than separate siloed tools.

## Distributed tracing and W3C traceparent propagation

A **trace** represents the end-to-end journey of one logical operation across services. Each unit of work inside that journey (an HTTP handler, a database query, a Kafka publish) is a **span** with a start time, duration, attributes, and a `parent_span_id` linking it to its caller.

OpenTelemetry (OTel) standardizes how services generate and export spans so you are not locked into one telemetry vendor. To keep spans connected across network hops, every service propagates the World Wide Web Consortium (W3C) Trace Context header:

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                                │                └─ trace-flags (01 = sampled)
             │  │                                └─ parent-id (16 hex chars / 64-bit span_id)
             │  └─ trace-id (32 hex chars / 128-bit trace_id)
             └─ version (00)
```

For synchronous calls over HTTP or gRPC (see [Synchronous RPC: REST, gRPC, and schema evolution](/blog/sync-rpc-rest-grpc-and-schema-evolution)), OTel auto-instrumentation injects and extracts `traceparent` via HTTP headers or gRPC metadata automatically. The most common gap happens at asynchronous boundaries like Apache Kafka (see [Asynchronous messaging: queues, streams, and DLQs](/blog/async-messaging-queues-streams-and-dlq)): if your producer does not copy the active span context into Kafka message headers, the consumer starts an orphan trace and the causal chain breaks in half.

```ts
// BAD: publishes a Kafka event with no trace context; consumer spans become disconnected traces
await producer.send({
  topic: 'orders.created',
  messages: [{ key: order.id, value: JSON.stringify(order) }],
})

// FIXED: inject active W3C traceparent into Kafka headers on produce, extract on consume
import { context, propagation, trace, SpanKind } from '@opentelemetry/api'

const headers: Record<string, string> = {}
propagation.inject(context.active(), headers)

await producer.send({
  topic: 'orders.created',
  messages: [{ key: order.id, value: JSON.stringify(order), headers }],
})

// In the Kafka consumer: extract parent context and create a CONSUMER span
const parentCtx = propagation.extract(context.active(), messageHeaders)
const tracer = trace.getTracer('inventory-service')
await tracer.startActiveSpan('orders.created process', { kind: SpanKind.CONSUMER }, parentCtx, async (span) => {
  try {
    await reserveInventory(event)
  } finally {
    span.end()
  }
})
```

For batch consumers that process fifty messages at once, attach each message's extracted context as an OTel **span link** instead of a single parent so one batch span can point back to all fifty producer traces without distorting the parent-child tree.

## Head-based vs tail-based sampling

At 5,000 requests per second across ten services, storing 100% of traces can cost more than the application compute itself. Sampling reduces volume, and the critical architectural choice is **when** you decide to keep or drop a trace.

| Dimension | Head-based sampling | Tail-based sampling |
| --- | --- | --- |
| Decision point | At the entry point (API gateway) before the request runs | At the OTel Collector after the entire trace finishes |
| Error and P99 capture | Drops 99% of rare errors if sampled at 1% | Keeps 100% of errors and slow traces while dropping healthy fast ones |
| Infrastructure overhead | Minimal; no buffering or state | Requires trace-ID-aware load balancing and collector RAM to buffer spans |
| Best suited for | High-volume baseline latency trends with tight collector budgets | Production debugging where missing a 0.1% checkout failure is unacceptable |

With head-based sampling alone, a bug affecting 0.2% of checkouts disappears under a 1% sample rate. Tail-based sampling inspects completed traces in an OTel Collector pipeline, keeping every trace that errored or crossed a latency threshold while keeping only a small random slice of healthy traffic.

```yaml
# BAD: head-only 1% sampling in the SDK drops 99% of failing traces
# OTEL_TRACES_SAMPLER=parentbased_traceidratio
# OTEL_TRACES_SAMPLER_ARG=0.01

# FIXED: OTel Collector tail_sampling keeps errors, slow traces (>500ms), and 5% baseline
processors:
  tail_sampling:
    decision_wait: 10s
    num_traces: 100000
    policies:
      - name: keep-errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: keep-slow-traces
        type: latency
        latency: { threshold_ms: 500 }
      - name: sample-healthy-baseline
        type: probabilistic
        probabilistic: { sampling_percentage: 5 }
```

> [!WARNING] Tail sampling requires trace-ID-aware routing
> Behind a round-robin load balancer, spans from one trace hit different collectors and every policy sees an incomplete trace. Deploy a stateless gateway tier using the `loadbalancing` exporter routed by `traceID`, feeding a stateful tail-sampling tier sized with enough RAM for `decision_wait` during traffic spikes.

## Correlating structured logs with trace_id and span_id

Traces show *where* time was spent and *which* hop failed; structured logs explain *why* (validation details, retry attempt numbers, lock contention). If logs are plain text without trace identifiers, engineers still have to match timestamps by hand across services whose clocks can drift (see [Distributed locks, fencing tokens, and clocks](/blog/distributed-locks-fencing-and-clocks)).

Emit machine-readable JSON logs and inject the active `trace_id` and `span_id` automatically in a shared logger wrapper so individual handlers never have to pass IDs manually:

```ts
// BAD: unstructured log with no trace correlation and high-cardinality interpolation
console.log(`Payment failed for order ${orderId} at ${Date.now()}: timeout`)

// FIXED: structured JSON logger automatically enriched with active OTel trace context
import { trace } from '@opentelemetry/api'
import pino from 'pino'

export const logger = pino({
  mixin() {
    const span = trace.getActiveSpan()
    if (!span) return {}
    const { traceId, spanId } = span.spanContext()
    return { trace_id: traceId, span_id: spanId }
  },
})

// Handler code stays clean; every log line links directly to the trace waterfall
logger.error({ order_id: orderId, provider: 'stripe', err_code: 'UPSTREAM_TIMEOUT' }, 'payment authorization failed')
```

Keep sensitive fields (card numbers, authorization tokens, personal email addresses) out of both span attributes and log payloads by applying a redaction allowlist at the logger and collector layers.

## RED and USE metrics with SLO burn-rate alerts

Traces and logs are for diagnosing a problem; **metrics** tell you a problem exists before customers open support tickets. Two complementary metric frameworks cover the stack:

| Framework | Scope | Metrics tracked | Primary question answered |
| --- | --- | --- | --- |
| **RED** | Request-driven services (API gateway, Order, Payment) | **R**ate (req/s), **E**rrors (failed req/s), **D**uration (P50/P95/P99 latency) | Are users experiencing failures or slowness right now? |
| **USE** | Infrastructure resources (CPU, memory, DB pool, Kafka partitions) | **U**tilization (% busy), **S**aturation (queue depth/wait time), **E**rrors (hardware/IO faults) | Which underlying resource is running out of headroom? |

A classic operational mistake is paging engineers on raw USE thresholds—like "CPU > 80% for 5 minutes"—even when user-facing latency and error rates are completely healthy. Page on user-facing symptoms using **Service Level Indicators (SLIs)** (the measured ratio of good requests, such as non-5xx responses under 400 ms) and **Service Level Objectives (SLOs)** (the target, such as 99.9% over 30 days).

A 99.9% monthly SLO gives you a 0.1% **error budget** (about 43.2 minutes of full downtime per 30 days). Instead of alerting on every brief error blip, **multi-window SLO burn-rate alerts** fire only when the current error rate is consuming your monthly budget fast enough to exhaust it soon, and both a short window and a long window confirm the burn is still active:

```yaml
# BAD: noisy cause-based alert that pages at 3 AM during harmless batch spikes
- alert: HighOrderServiceCPU
  expr: avg(rate(container_cpu_usage_seconds_total{service="order"}[5m])) > 0.80
  for: 5m
  labels: { severity: page }

# FIXED: multi-window SLO burn-rate alert (pages when burning 2% of 30d budget in 1h)
- alert: OrderCheckoutErrorBudgetFastBurn
  expr: |
    (
      job:http_requests:error_ratio_1h{service="order"} > (14.4 * 0.001)
      and
      job:http_requests:error_ratio_5m{service="order"} > (14.4 * 0.001)
    )
  labels:
    severity: page
  annotations:
    summary: "Order service is burning 30-day error budget at 14.4x normal rate"
```

Use a fast-burn rule (14.4× burn over 1 hour and 5 minutes) for immediate paging, and a slow-burn rule (3× burn over 6 hours and 30 minutes) for a daytime ticket. Tie Prometheus metric exemplars to `trace_id` so clicking a latency spike on a dashboard opens a representative slow trace immediately.

## Verifying observability in CI

Broken trace propagation and invalid alert expressions usually go unnoticed until an actual outage. Catch them in CI before merge:

- **Context propagation test:** Run a hermetic integration test (see [Testing microservices: contracts and containers](/blog/testing-microservices-contracts-and-containers)) with an `InMemorySpanExporter` (or ephemeral OTel Collector container). Send a request with a known `traceparent`, trigger a Kafka publish and consume, and assert that both HTTP and consumer spans share the exact same `traceId` and valid parent linkage.
- **Log schema check:** Capture structured log output during the test run and assert that every request-scoped log line is valid JSON containing non-empty `trace_id` and `span_id` fields and zero leaked secrets.
- **Alert rule validation:** Run `promtool check rules alerts/*.yml` and `promtool test rules alerts/tests.yml` in CI to verify syntax and simulate a 2% error spike against your burn-rate rules.

> [!PRINCIPLE] Core principle
> Telemetry only shortens an outage when metrics, traces, and logs share the same identity. Propagate W3C `traceparent` across every sync and async hop, sample at the tail so rare failures survive, inject `trace_id` into every structured log, and page on SLO burn rates rather than noisy resource thresholds.
