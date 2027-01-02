---
title: "API Gateway, Backend-for-Frontend, and Service Mesh"
date: 2027-01-01
summary: "How north-south traffic entry through an API Gateway and per-client Backends-for-Frontend differs from east-west traffic managed by a Service Mesh, what belongs inside the gateway versus domain services, and how Envoy sidecars compare with ambient mesh in latency and operational cost."
series: microservices
order: 203
part: Communication and traffic entry
draft: false
---

**What you'll learn:** the boundary between north-south and east-west traffic, how an Application Programming Interface (API) Gateway compares with a Backend-for-Frontend (BFF), what belongs in a gateway versus domain services, how a Service Mesh splits data plane and control plane (Envoy sidecar vs ambient mesh), and when the latency and operational overhead of a mesh is worth paying.

Once a system grows past a handful of services, clients should not have to know internal hostnames, ports, or how ten backend services split up a single screen. At the same time, internal services talking to each other need uniform routing, encryption, retries, and telemetry without every team re-implementing the same networking stack in four languages.

Those are two separate traffic planes: **north-south traffic** enters the platform from external clients (browsers, mobile apps, third-party webhooks), while **east-west traffic** moves internally between microservices. Confusing the two—or piling business logic into the edge proxy—creates a fragile bottleneck that slows down every team.

```text
Internet ──► [API Gateway] ──► [Web BFF / Mobile BFF] ──► Service Mesh (East-West)
             (North-South:     (Client aggregation &      (mTLS, L7 load balancing,
              TLS, authN,       payload shaping)           telemetry, retries)
              rate limits)
```

## North-south entry: API Gateway vs BFF

An **API Gateway** (such as Envoy Gateway, Kong, NGINX, or AWS API Gateway) is the shared front door for all external traffic. It terminates Transport Layer Security (TLS), enforces edge rate limits, validates JSON Web Tokens (JWTs) or API keys, integrates with a Web Application Firewall (WAF), and routes requests by host and path to internal upstreams.

A **Backend-for-Frontend (BFF)** sits immediately behind the API Gateway and serves a single client family—for example, `web-bff` for the browser app, `mobile-bff` for iOS/Android, and `partner-api` for external integrations. A mobile dashboard needs one compact payload aggregated from three services (`profile`, `orders`, `notifications`) over a high-latency cellular link, whereas the web admin console needs full tables, CSV exports, and cookie-based sessions.

| Concern | API Gateway | Backend-for-Frontend (BFF) | Domain microservice |
| --- | --- | --- | --- |
| Scope | All external traffic across the platform | One client experience (Web, Mobile, Partner) | One bounded context (Billing, Inventory, Orders) |
| Primary job | TLS, routing, rate limiting, token verification | Fan-out aggregation, payload shaping, client auth | Business rules, invariants, persistent state |
| Ownership | Platform / infrastructure team | Frontend / client product team | Domain backend team |
| Typical tech | Envoy, Kong, NGINX, managed cloud gateway | Node.js/TypeScript, Go, GraphQL federation | Language chosen by domain team |
| Release cadence | Infrequent, high-rigor config changes | Ships alongside the client app | Independent domain release schedule |

Splitting the API Gateway from the BFF prevents a classic organizational failure: the platform team becoming a ticket queue for every mobile screen change, while the frontend team avoids fighting over shared REST endpoints with third-party API consumers.

## What belongs in the gateway—and what does not

The fastest way to build a distributed monolith is to turn the API Gateway into an Enterprise Service Bus (ESB) full of custom plugins, pricing rules, and database lookups. Every line of domain logic in the gateway runs on the critical path of *all* traffic, is hard to unit test, and requires a shared gateway deployment whenever one product team changes a rule.

Compare a gateway bloated with domain logic against a thin gateway delegating aggregation to a BFF and rules to domain services:

```yaml
# Bad: gateway plugin inspects database state and calculates discount tiers inline
routes:
  - path: /v1/checkout
    plugins:
      - custom-lua-vip-discount-lookup   # Queries Postgres from the edge proxy!
      - custom-lua-inventory-merge       # Orchestrates 3 upstream services inside NGINX
    upstream: orders-service
```

```yaml
# Fixed: gateway handles cross-cutting edge concerns only; BFF/domain services own logic
routes:
  - match:
      path: /v1/mobile/*
    filters:
      - jwt_verify: { jwks_uri: "https://auth.example.com/.well-known/jwks.json" }
      - rate_limit: { requests_per_minute: 300, key: "jwt.sub" }
      - header_strip: ["x-internal-role", "x-tenant-override"]
    upstream: mobile-bff
```

A useful rule of thumb: if a rule changes when a product manager updates a feature specification, it belongs in a domain service (or a BFF for pure UI shaping), never in the API Gateway. Notice also `header_strip` in the fixed example: the gateway must strip untrusted internal headers from external requests so callers cannot spoof identity or routing metadata.

## East-west traffic: Service Mesh architecture

Once a request is inside the cluster, services call each other constantly. Without a mesh, every service must embed language-specific libraries for mutual TLS (mTLS), Layer 7 (L7) load balancing for gRPC, retries, timeouts, and distributed tracing. In a polyglot organization running Go, TypeScript, Java, and Python, keeping four networking SDKs consistent is a full-time job.

A **Service Mesh** (such as Istio or Linkerd) moves those cross-cutting networking concerns out of application code into transparent infrastructure proxies, split into two planes:

- **Control plane** (for example, `istiod`): watches service discovery, issues short-lived X.509 identity certificates, and pushes routing, authorization, and telemetry configuration to the proxies.
- **Data plane**: intercepts every inbound and outbound packet, enforces mTLS and L7 policies, balances gRPC requests across pods, and emits metrics and OpenTelemetry traces.

### Envoy sidecar vs ambient mesh

Historically, service meshes injected a dedicated proxy container (most commonly Envoy) into every application pod—the **sidecar model**. Newer architectures such as Istio **ambient mesh** split the data plane into two layers: a shared node-level Layer 4 (L4) proxy (`ztunnel`) that handles mTLS and basic L4 authorization for every pod on the node, plus optional namespace-scoped L7 **waypoint proxies** deployed only for services that need HTTP/gRPC routing, retries, or header-based authorization.

| Dimension | Envoy sidecar per pod | Ambient mesh (`ztunnel` + waypoint) | No mesh (app libraries + gateway) |
| --- | --- | --- | --- |
| Memory & CPU overhead | ~50–100 MB RAM and 0.1–0.5 vCPU per pod | Shared per-node L4 proxy; L7 proxy only where needed | Lowest (no proxy hop) |
| Extra hop latency | 2 proxy hops per RPC (~1–3 ms p99) | ~0.5–1 ms L4 only; +1–2 ms when L7 waypoint is enabled | 0 proxy hops |
| Upgrade blast radius | Restart every application pod to upgrade Envoy | Upgrade node/waypoint proxies without restarting apps | Upgrade SDK per service repo |
| Polyglot uniformity | High (transparent to app code) | High (transparent to app code) | Low (must maintain per-language SDKs) |
| Operational complexity | High (init containers, iptables, pod startup races) | Medium-high (newer operational model) | Low |

> [!WARNING] Do not adopt a Service Mesh on day one
> For a platform with 5–15 services in one or two languages, a Service Mesh often costs more in debugging time, memory, and upgrade toil than it saves. Start with an API Gateway, BFFs if you have distinct client types, and a small shared HTTP/gRPC client wrapper. Introduce a mesh when polyglot fleets, strict compliance-driven mTLS (covered in [east-west zero trust, mTLS, and identity](/blog/east-west-zero-trust-mtls-and-identity)), or L7 traffic shifting justify running a dedicated platform team to own it.

## Failure scenarios and operational trade-offs

Two real-world failure modes show why clear boundaries matter:

1. **Double retries across gateway, BFF, and mesh.** If the API Gateway retries 3 times, the BFF retries 3 times, and the Service Mesh sidecar retries 3 times, a single failing downstream call multiplies into $3 \times 3 \times 3 = 27$ requests—triggering an instant retry storm. Define retries at **one** layer only and disable automatic mesh retries on non-idempotent `POST` routes (see [timeouts, retries, jitter, and retry storms](/blog/timeouts-retries-jitter-and-retry-storms)).
2. **Sidecar startup races and OOM kills.** In sidecar meshes, an application container can start sending database queries before the Envoy sidecar finishes initializing its `iptables` rules and fetching certificates, causing crash-loops on deploy. Configure native Kubernetes sidecar containers (`restartPolicy: Always` on init containers) and set realistic proxy memory limits so a traffic spike does not Out-Of-Memory (OOM) kill the sidecar and drop all pod traffic.

## Verifying gateway and mesh policies in CI

Routing rules and mesh policies are production code—a single typo in a path prefix or retry policy can blackhole traffic across the cluster. Validate them automatically in Continuous Integration (CI) before merge:

```bash
# 1. Validate Kubernetes Gateway API / Istio manifests statically
istioctl analyze --use-kube=false infra/mesh/

# 2. Enforce guardrails: block non-idempotent retries and require header stripping at edge
conftest test infra/gateway/*.yaml infra/mesh/*.yaml --policy policy/traffic/
```

Pair static manifest validation with an automated smoke test against an ephemeral gateway container that sends a spoofed `x-internal-role: admin` header from outside and asserts that the upstream receives no such header.

> [!PRINCIPLE] Core principle
> Keep the API Gateway thin for north-south edge concerns, use BFFs to tailor aggregation per client without leaking UI needs into domain services, and adopt a Service Mesh only when polyglot east-west scale justifies its latency, memory, and operational cost.
