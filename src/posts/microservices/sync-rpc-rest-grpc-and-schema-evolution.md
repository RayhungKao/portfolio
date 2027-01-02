---
title: "Synchronous RPC, REST vs gRPC, and schema evolution"
date: 2027-01-01
summary: "How synchronous service-to-service calls trade off coupling for simplicity, when to choose REST over HTTP and JSON versus gRPC over HTTP/2 and Protocol Buffers, and how expand-and-contract schema evolution with CI breaking-change gates prevents deployment lockstep."
series: microservices
order: 201
part: Communication and traffic entry
draft: false
---

**What you'll learn:** when synchronous Remote Procedure Call (RPC) fits between microservices, how Representational State Transfer (REST) over HTTP and JavaScript Object Notation (JSON) compares with gRPC over HTTP/2 and Protocol Buffers (Protobuf), how expand-and-contract evolves schemas safely, and how Continuous Integration (CI) gates block breaking changes.

When a microservice needs an immediate answer—checking inventory before charging a card, or verifying a tenant's plan limit before creating a workspace—it makes a synchronous Remote Procedure Call (RPC). The caller waits until the callee replies or the request times out.

Synchronous calls look like local function calls, but they couple the caller's latency and availability to the callee. As [distributed fallacies and CAP/PACELC](/blog/distributed-fallacies-and-cap-pacelc) explains, any network hop can stall or fail partially. Choosing the right wire protocol and enforcing schema compatibility keep synchronous edges from turning independent services into a distributed monolith.

## REST/HTTP+JSON vs gRPC/Protobuf/HTTP/2

Most production microservices standardize on one of two synchronous transports: Representational State Transfer (REST) with JSON payloads over HTTP/1.1 or HTTP/2, or gRPC with binary Protocol Buffers (Protobuf) payloads over HTTP/2.

| Dimension | REST (HTTP + JSON) | gRPC (HTTP/2 + Protobuf) |
| --- | --- | --- |
| Contract definition | Optional; usually documented with OpenAPI | Mandatory `.proto` Interface Definition Language (IDL) file |
| Wire encoding | Human-readable UTF-8 text (JSON) | Compact binary tag-length-value format |
| Streaming | Limited (Server-Sent Events or chunked responses) | Native unary, server, client, and bidirectional streaming |
| Browser support | Native in every browser and `curl` | Requires gRPC-Web or a transcoding proxy |
| Code generation | Optional (OpenAPI generators) | Built-in strongly typed client and server stubs |
| Debugging & inspection | Plain text in logs and proxy captures | Needs `grpcurl`, Postman, or server reflection |
| Typical fit | Public APIs, partner webhooks, browser-facing edges | High-throughput internal east-west calls, polyglot fleets |

Neither protocol is universally faster or safer. REST excels at the outer edge where third-party developers, browsers, and webhook receivers need universal tooling and readable payloads. gRPC excels on internal east-west paths where teams maintain services in Go, TypeScript, Java, and Python and want generated typed clients, built-in deadline propagation, and smaller payloads over multiplexed HTTP/2 connections.

### Serialization cost and HTTP/2 streaming

JSON encodes every field name on every message. Sending 500 line items in an order summary repeats `"unit_price_cents"` and `"quantity"` 500 times and forces both sides to parse UTF-8 text into numbers and strings. Protobuf replaces field names with compact numeric field tags (often a single byte) and encodes integers with variable-length varints, cutting payload sizes by 50–80% and reducing garbage-collection pressure on high-throughput services.

HTTP/2 also unlocks four RPC patterns in gRPC:

- **Unary:** one request, one response (equivalent to a standard HTTP call).
- **Server streaming:** one request, a stream of responses (for example, streaming paginated search hits or real-time price ticks without polling).
- **Client streaming:** a stream of requests, one final response (for example, uploading chunked telemetry batches or large media metadata).
- **Bidirectional streaming:** independent streams in both directions over one long-lived connection.

> [!WARNING] HTTP/2 connection pinning breaks L4 load balancing
> Because gRPC multiplexes many RPCs onto a single persistent Transmission Control Protocol (TCP) connection, a Layer 4 (L4) load balancer routes every request from a client to the same backend pod even after you scale out. Internal gRPC traffic requires Layer 7 (L7) load balancing—through a client-side load balancer or a proxy—as covered in [service discovery, load balancing, and probes](/blog/service-discovery-load-balancing-and-probes).

## Why naive schema changes cause outages

In a monolith, renaming a field or changing its type is a single pull request; the compiler updates every caller and callee in the same binary. In microservices, callers and callees deploy on independent schedules, and during a rolling deployment two versions of the same service run simultaneously.

Consider a billing service that changes its Protobuf response in place:

```protobuf
// Bad: reuses field number 3 with an incompatible type and renames meaning
message Invoice {
  string invoice_id = 1;
  string currency = 2;
  // Previously: int64 amount_cents = 3;
  string amount_decimal = 3; // Breaks every caller still decoding tag 3 as varint
}
```

When the billing service rolls out, any older checkout pod still expects tag `3` to be a varint integer. On the wire, Protobuf does not transmit field names—only field numbers and wire types. The older client either throws a wire-type decode error (HTTP 500 on every checkout) or, if the wire types happen to match (for example, changing `int64 amount_cents` to `int64 amount_micros` on the same tag), silently charges customers 10,000x the wrong amount.

The exact same failure happens in REST/JSON when a server renames `amount_cents` to `amount` or changes `status` from `"paid"` to `2` without keeping the old field alive while callers migrate.

## Expand-and-contract schema evolution

Safe schema evolution requires **backward compatibility** (new servers can read requests from old clients) and **forward compatibility** (old clients can safely ignore unknown fields returned by new servers). Both properties are achieved through the **expand-and-contract** pattern across three separate deployments:

```text
Phase 1 (Expand)    Add new field alongside old field; server populates both, accepts either
Phase 2 (Migrate)   Deploy all callers to read/write the new field; verify zero old-field traffic
Phase 3 (Contract)  Stop writing old field; mark field number/name reserved so it is never reused
```

Here is the safe Protobuf evolution for the billing change above:

```protobuf
// Fixed: additive field + reserved legacy tag after migration
message Invoice {
  string invoice_id = 1;
  string currency = 2;

  // Phase 1: keep tag 3 populated while callers migrate to tag 4
  int64 amount_cents = 3 [deprecated = true];
  Money amount = 4;
}

message Money {
  int64 units = 1;
  int32 nanos = 2;
  string currency_code = 3;
}
```

Once metrics confirm that zero callers read `amount_cents`—and after your rollback window has passed—you remove field `3` and lock it forever with `reserved`:

```protobuf
message Invoice {
  reserved 3;
  reserved "amount_cents";

  string invoice_id = 1;
  string currency = 2;
  Money amount = 4;
}
```

The `reserved` statement tells the Protobuf compiler to reject any future pull request that accidentally reassigns tag `3` or the name `"amount_cents"`.

### Rules for safe additive changes in OpenAPI and Protobuf

| Change | Safe in Protobuf? | Safe in OpenAPI (REST/JSON)? |
| --- | --- | --- |
| Add a new optional request or response field | Yes (new unused tag number) | Yes (must not be `required` on requests) |
| Add a new enum value | Only if callers handle unknown enum values | Only if callers treat unknown strings safely |
| Rename a field | Safe on binary wire, breaks JSON mapping & generated code | Breaking for all JSON callers |
| Change a field's type (`int64` → `string`) | Breaking | Breaking |
| Reuse a deleted field number | Breaking (corrupts wire decoding) | N/A (JSON uses names; never reuse a name with new semantics) |
| Make an optional request field required | Breaking for older callers | Breaking for older callers |

Two subtle rules catch teams off guard in both protocols:

1. **Tolerant readers.** Every JSON client should ignore unknown properties rather than failing strict deserialization (`additionalProperties: false` on client validators turns every additive server field into an outage).
2. **Explicit unknown enum handling.** In Protobuf, always define `<ENUM>_UNSPECIFIED = 0` as the zero value, and ensure switch statements in callers have a safe default branch for future enum values they have not been compiled against yet.

## Operational trade-offs of synchronous chains

Even with spotless schemas, synchronous RPC chains compound tail latency and failure rates. If Service A calls Service B, which calls Service C, and each meets a 99.9% availability target, the combined chain drops to $0.999^3 \approx 99.7\%$—tripling error budget burn—while p99 latency adds up across every hop.

Reserve synchronous RPC for real-time decisions needed before responding to the user (authentication, authorization, inventory reservation, payment authorization). Move non-blocking side effects—receipts, analytics projections, search indexing—onto asynchronous channels ([asynchronous messaging, queues, streams, and DLQs](/blog/async-messaging-queues-streams-and-dlq)), and bound every synchronous hop with deadlines and retry budgets ([timeouts, retries, jitter, and retry storms](/blog/timeouts-retries-jitter-and-retry-storms)).

## Enforcing schema compatibility in CI

Code review alone misses subtle wire-breaking changes like a renumbered Protobuf tag or an OpenAPI field flipped from optional to required. Enforce compatibility automatically in Continuous Integration (CI) on every pull request against `main`.

For Protobuf, use `buf breaking`:

```yaml
# buf.yaml
version: v2
breaking:
  use: [FILE]
```

```bash
buf lint
buf breaking --against "https://github.com/acme/contracts.git#branch=main"
```

For REST APIs using OpenAPI, run `oasdiff`:

```bash
git show origin/main:api/openapi.yaml > /tmp/openapi-main.yaml
oasdiff breaking /tmp/openapi-main.yaml api/openapi.yaml --fail-on ERR
```

Pair static checks with consumer-driven contract tests ([testing microservices with contracts and containers](/blog/testing-microservices-contracts-and-containers)) to catch semantic changes—such as altering a price rounding rule without changing its type—before deployment.

> [!PRINCIPLE] Core principle
> Treat every synchronous RPC schema as a long-lived public contract. Pick REST for universal external edges and gRPC for high-throughput internal paths, evolve schemas strictly through expand-and-contract, and let automated CI breaking-change gates block incompatible changes before they reach production.
