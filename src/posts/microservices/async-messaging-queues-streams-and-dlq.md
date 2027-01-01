---
title: "Asynchronous messaging: queues, event streams, and dead-letter queues"
date: 2027-01-01
summary: "How task queues like Amazon SQS and RabbitMQ differ from append-only event streams like Apache Kafka and Apache Pulsar, how partition keys guarantee per-entity ordering, and how dead-letter queues, backpressure, and lag alerts contain poison pills."
series: microservices
order: 202
part: Communication and traffic entry
draft: false
---

**What you'll learn:** when to choose a task queue over an append-only event stream, how competing consumers differ from consumer groups with replay, how partition keys guarantee per-entity ordering, and how to handle poison pills, Dead-Letter Queues (DLQs), backpressure, and consumer lag alerting.

Synchronous calls tie the caller's uptime and latency to every downstream dependency. When checkout emits an `OrderPlaced` event instead of calling email, analytics, and warehouse services inline, the customer gets an immediate response even if downstream pipelines are slow or down. Asynchronous messaging decouples producers from consumers in time, throughput, and deployment lifecycle.

The catch is that brokers fall into two distinct architectures—**task queues** and **append-only event streams**—and picking the wrong one, or skipping poison-pill isolation, turns decoupling into a silent backlog of stuck or lost work.

## Task queues vs append-only event streams

A **task queue** (such as Amazon Simple Queue Service (SQS) or RabbitMQ) models work items to be processed once and deleted. Once a worker acknowledges a message, the broker removes it. An **append-only event stream** (such as Apache Kafka or Apache Pulsar) models a durable, ordered commit log. Consumers track their own read position (offset), and messages stay on disk until a retention window (for example, 7 days) expires or log compaction removes superseded keys.

| Dimension | Task queue (Amazon SQS, RabbitMQ) | Append-only event stream (Apache Kafka, Apache Pulsar) |
| --- | --- | --- |
| Delivery model | Message deleted after acknowledgement | Messages retained for days or indefinitely |
| Fan-out | Requires a topic/exchange in front of separate queues | Native: multiple independent consumer groups read the same log |
| Replay | Not possible after acknowledgement | Reset consumer group offset to reprocess history |
| Scaling unit | Any number of competing worker instances | Bounded by the number of topic partitions |
| Ordering | Best-effort (or throughput-capped FIFO queues) | Strict ordering within each partition |
| Operational overhead | Low on managed SQS; moderate on RabbitMQ | Higher (partition planning, rebalancing, broker storage) |
| Best fit | Background jobs, webhooks, email sending, invoice PDFs | Domain events, audit trails, Change Data Capture (CDC), analytics |

Choose a task queue when each message represents a **command** for one team's worker pool ("generate this invoice PDF") and you want effortless horizontal scaling without managing partitions. Choose an event stream when each message represents a **fact** ("order 4821 was paid") that multiple downstream services will consume independently—including a new service you have not built yet that will need to backfill last week's events.

## Competing consumers vs consumer groups and replay

In a task queue, workers run as **competing consumers**: ten worker pods pull from the same queue, and each message is leased to one worker via a visibility timeout. If the worker crashes before acknowledging, the lease expires and another worker picks up the message.

In an event stream, each downstream service registers its own **consumer group**. Within a single consumer group, every partition is assigned to at most one consumer instance at a time, so two instances of the billing service do not double-process the same partition. Across different consumer groups (say, `billing-service` and `search-indexer`), every group maintains an independent committed offset and reads the full stream at its own pace.

```text
Topic: orders.events (3 partitions)
  Partition 0: [e1] [e4] [e7]  ──► billing-group (offset 3)  │  analytics-group (offset 1)
  Partition 1: [e2] [e5]       ──► billing-group (offset 2)  │  analytics-group (offset 2)
  Partition 2: [e3] [e6] [e8]  ──► billing-group (offset 3)  │  analytics-group (offset 0)
```

Because offsets are just pointers into an immutable log, a bug in `analytics-group` can be fixed, deployed, and recovered by rewinding `analytics-group`'s offset to yesterday morning without touching `billing-group` or asking the producer to resend anything. That replay capability also means every consumer must be idempotent—handling duplicate deliveries safely, as detailed in [transactional outbox, CDC, and idempotency](/blog/transactional-outbox-cdc-and-idempotency).

## Partition keys and per-entity ordering

Global ordering across an entire system does not scale: a single ordered queue bottlenecks on one consumer thread. Instead, distributed systems rely on **per-entity ordering**. You do not care whether Alice's order is processed before Bob's order, but you definitely care that `OrderCreated` for Alice's order arrives before `OrderCancelled` for the same order.

In Kafka or SQS First-In, First-Out (FIFO) queues, you achieve per-entity ordering by setting the **partition key** (or `MessageGroupId`) to the entity's identifier, such as `order_id` or `tenant_id`. The broker hashes that key to a fixed partition, guaranteeing that every event for that entity lands in the same partition in emission order.

```ts
// Bad: no partition key (round-robin) lets OrderCancelled overtake OrderCreated
await producer.send({
  topic: "orders.events",
  messages: [{ value: JSON.stringify(event) }],
});

// Fixed: partition by aggregate ID so every event for one order stays ordered
await producer.send({
  topic: "orders.events",
  messages: [
    {
      key: event.orderId,
      value: JSON.stringify(event),
      headers: { "event-type": event.type, "schema-version": "1" },
    },
  ],
});
```

> [!WARNING] Beware hot partition keys
> Partitioning by `tenant_id` works well when traffic is spread across thousands of small tenants, but if one enterprise tenant generates 60% of your events, its single partition becomes a permanent bottleneck while every other partition sits idle. Partition by a finer-grained entity key (`order_id`, `account_id`) whenever strict cross-entity tenant ordering is not required.

Also remember that adding partitions to an existing Kafka topic changes the `hash(key) % numPartitions` mapping for existing keys, temporarily breaking ordering for in-flight entities. Over-provision partition counts conservatively at topic creation (for example, 12 or 24 partitions for a core domain topic) rather than starting with 1.

## Poison pills, dead-letter queues, and backpressure

A **poison pill** is a message that crashes or fails validation every time a consumer tries to process it—a malformed JavaScript Object Notation (JSON) payload, a missing foreign key, or an unexpected enum value from an upstream bug. Without isolation, a single poison pill blocks an entire Kafka partition forever or burns CPU in an infinite SQS retry loop.

Compare a naive consumer loop with a bounded retry and Dead-Letter Queue (DLQ) handler:

```ts
// Bad: unhandled poison pill crashes the worker and stalls the partition forever
await consumer.run({
  eachMessage: async ({ message }) => {
    const payload = JSON.parse(message.value!.toString());
    await applyOrderEvent(payload); // Throws on malformed payload; offset never advances
  },
});
```

```ts
// Fixed: route non-retryable or exhausted poison pills to a DLQ with diagnostics
const MAX_ATTEMPTS = 3;

await consumer.run({
  eachMessage: async ({ topic, partition, message }) => {
    for (let attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
      try {
        await applyOrderEvent(parseOrderEvent(message.value));
        return;
      } catch (err) {
        if (!isTransientError(err) || attempt === MAX_ATTEMPTS) {
          await dlqProducer.send({
            topic: `${topic}.dlq`,
            messages: [{
              key: message.key,
              value: message.value,
              headers: {
                ...message.headers,
                "x-dlq-reason": String(err instanceof Error ? err.message : err),
                "x-dlq-origin": `${topic}:${partition}:${message.offset}`,
              },
            }],
          });
          return; // Advance offset only after DLQ write succeeds
        }
        await sleep(200 * 2 ** (attempt - 1));
      }
    }
  },
});
```

A DLQ is an incident inbox, not a trash can. Every DLQ needs three safeguards:

1. **Preserve diagnostic metadata.** Attach the origin topic, partition, offset, and failure reason in headers so engineers can diagnose the root cause.
2. **Alert on non-zero depth.** Page the owning team as soon as messages land in the DLQ; unmonitored DLQs silently drop customer data for months.
3. **Provide rate-limited redrive.** After fixing the consumer bug, replay DLQ messages back into the main topic with rate limits so a 50,000-message redrive does not overwhelm the database.

### Backpressure and consumer lag alerting

Queues and streams absorb spikes, but producers outpacing consumers for hours can exhaust worker memory. Cap in-flight concurrency (`maxInFlight` / `prefetchCount`) to match your database connection pool and memory budget, applying natural **backpressure** to the broker.

Alert on **time-based consumer lag** (oldest unprocessed message older than your Service Level Agreement (SLA), e.g., 5 minutes, or SQS `ApproximateAgeOfOldestMessage`) rather than raw message count alone: 10,000 messages clear in 2 seconds on a fast worker or take 2 hours on a PDF renderer. Pair lag alerts with [circuit breakers, bulkheads, and load shedding](/blog/circuit-breakers-bulkheads-and-load-shedding) when downstream dependencies degrade.

## Verifying messaging contracts and DLQ paths in CI

Asynchronous bugs often surface only under retries, out-of-order delivery, or corrupt payloads. Add three checks to Continuous Integration (CI):

1. **Schema compatibility checks.** Validate event schemas (Protobuf, Avro, or JSON Schema) with backward-compatibility gates on every pull request, mirroring [synchronous RPC, REST vs gRPC, and schema evolution](/blog/sync-rpc-rest-grpc-and-schema-evolution).
2. **Poison-pill integration tests.** Run a real broker container in CI (Redpanda/Kafka or LocalStack SQS), publish one malformed message followed by a valid message on the same partition key, and assert that the corrupt message lands in `<topic>.dlq` while the valid message succeeds.
3. **Infrastructure-as-code policy checks.** Fail CI if any queue or consumer lacks a DLQ target, retention window, or lag alarm.

```bash
# Example CI check verifying every Terraform SQS queue defines a redrive_policy (DLQ)
conftest test infra/messaging/*.tf --policy policy/sqs_dlq.rego
```

> [!PRINCIPLE] Core principle
> Use task queues for single-owner background jobs and append-only streams for multi-consumer domain facts. Partition by entity ID for ordering without global bottlenecks, isolate poison pills into monitored and replayable DLQs, and alert on message age before silent lag becomes a data-loss incident.
