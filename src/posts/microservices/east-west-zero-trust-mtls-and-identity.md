---
title: "East-west zero trust: mTLS, workload identity, and token exchange"
date: 2027-01-01
summary: "Why cluster perimeter firewalls fail to stop lateral movement, how mutual TLS with short-lived SPIFFE/SPIRE X.509 certificates establishes cryptographic workload identity, how default-deny authorization policies lock down east-west calls, and how OAuth 2.0 Token Exchange (RFC 8693) prevents the confused deputy problem."
series: microservices
order: 204
part: Communication and traffic entry
draft: false
---

**What you'll learn:** why perimeter firewalls and IP allowlists fail inside a microservices cluster, how mutual Transport Layer Security (mTLS) with short-lived SPIFFE/SPIRE certificates authenticates every workload, how to write default-deny service-to-service authorization policies, and when to replace raw end-user token forwarding with OAuth 2.0 Token Exchange (RFC 8693) to prevent the confused deputy problem.

Traditional network security followed a castle-and-moat model: put a firewall and an API Gateway at the edge, authenticate the user there, and trust every request flowing inside the private network. In a microservices cluster, that assumption collapses on contact with reality.

Kubernetes pod networks are flat by default: a compromised image-thumbnailer pod can open a TCP socket directly to the billing service on port `8080`. A single Server-Side Request Forgery (SSRF) bug in a webhook previewer lets an external attacker pivot into internal administrative endpoints. And because pods scale up, crash, and reschedule onto new Internet Protocol (IP) addresses every few minutes, IP-based firewall rules drift out of date almost immediately.

**Zero trust** replaces "trusted network" with a stricter rule: every east-west connection must be encrypted, cryptographically authenticated on *both* ends, and explicitly authorized for the exact action requested.

## Mutual TLS and SPIFFE/SPIRE workload identity

Standard TLS authenticates only the server to the client. **Mutual TLS (mTLS)** requires both the caller and the callee to present X.509 certificates signed by the cluster's internal Certificate Authority (CA) during the handshake.

Static, long-lived API keys or manually rotated TLS certificates do not scale across hundreds of ephemeral pods—and leaked static keys stay valid for months. The industry standard for cryptographic workload identity is **Secure Production Identity Framework for Everyone (SPIFFE)**, implemented by **SPIRE** (the SPIFFE Runtime Environment) and adopted natively by Istio and Linkerd.

Instead of binding identity to an IP address or a static secret, SPIRE attests each pod against the container runtime and Kubernetes API, then issues a short-lived **SPIFFE Verifiable Identity Document (SVID)**—an X.509 certificate valid for minutes to hours, rotated automatically in memory before expiry—carrying a Uniform Resource Identifier (URI) in its Subject Alternative Name (SAN):

```text
spiffe://prod.acme.internal/ns/checkout/sa/checkout-service
       └─ trust domain ────┘ └─ namespace ─┘ └─ workload identity ─┘
```

When `checkout-service` opens an mTLS connection to `billing-service`, `billing-service` does not trust an `X-Caller-Service: checkout` HTTP header (which any pod could forge). It extracts the verified SPIFFE ID directly from the TLS peer certificate.

## Service-to-service authorization policies

Authentication ("who is calling?") is useless without authorization ("are they allowed to call this method?"). Start every namespace with a **default-deny** policy, then grant least-privilege allowlists combining the caller's SPIFFE identity with Layer 7 (L7) HTTP methods and paths (or gRPC methods).

Compare an overly permissive policy against a least-privilege Istio `AuthorizationPolicy`:

```yaml
# Bad: allows any workload in the cluster to call every endpoint on billing-service
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-billing-all
  namespace: billing
spec:
  selector:
    matchLabels:
      app: billing-service
  action: ALLOW
  rules:
    - from:
        - source:
            namespaces: ["default", "checkout", "marketing"]
```

```yaml
# Fixed: default-deny plus explicit SPIFFE principal and L7 method/path allowlist
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-all
  namespace: billing
spec: {}
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: billing-charge-allowlist
  namespace: billing
spec:
  selector:
    matchLabels:
      app: billing-service
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - "cluster.local/ns/checkout/sa/checkout-service"
      to:
        - operation:
            methods: ["POST"]
            paths: ["/v1/charges"]
```

With the fixed policy in place, even if a vulnerability compromises the marketing thumbnailer or an unrelated pod in the `checkout` namespace, it cannot reach `/v1/charges`, and even `checkout-service` itself cannot call `DELETE /v1/invoices/*` on `billing-service`. Notice also that mTLS enforcement must be set to `STRICT` (not `PERMISSIVE`) once migration finishes; leaving `PERMISSIVE` enabled lets attackers bypass identity checks simply by speaking plaintext HTTP.

## End-user token propagation vs OAuth 2.0 Token Exchange

mTLS proves *which service* is calling, but many domain checks also need to know *which end user* initiated the request (for example, checking that Alice owns order `ord_4821` before refunding it). Teams handle end-user identity across hops in one of two ways:

| Approach | How it works | Security risk | Operational cost |
| --- | --- | --- | --- |
| Raw JWT forwarding | Service A forwards the user's original edge JSON Web Token (JWT) to Service B, which forwards it to Service C | **High:** any compromised intermediate service holds a broad-scoped token valid for every API the user can access | Low (no extra token-service calls) |
| OAuth 2.0 Token Exchange (RFC 8693) | Service A exchanges the incoming token with the Security Token Service (STS) for a short-lived, downscoped token whose `aud` is `billing-service` and whose `act` claim records Service A | **Low:** token is audience-bound, scope-narrowed, and non-replayable against other services | Medium (extra STS hop; mitigate with short in-memory caching) |

Forwarding raw edge JWTs everywhere creates a classic **confused deputy** and token-replay hazard: if a low-privilege reporting service receives Alice's full-scope session JWT just to read her display name, a bug or compromise in that reporting service can replay the exact same JWT against `billing-service` to issue a refund or export invoices.

With **OAuth 2.0 Token Exchange (RFC 8693)**, `checkout-service` asks the internal Security Token Service (STS) for a delegated token narrowed to a single audience (`billing-service`) and a single scope (`charges:create`):

```http
POST /oauth/token HTTP/1.1
Host: sts.internal.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<incoming-end-user-jwt>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&audience=spiffe://prod.acme.internal/ns/billing/sa/billing-service
&scope=charges:create
```

The STS validates `checkout-service`'s mTLS identity (or client assertion), verifies the user's `subject_token`, and mints a short-lived delegated JWT (for example, 60 seconds):

```json
{
  "sub": "user_9182",
  "aud": "spiffe://prod.acme.internal/ns/billing/sa/billing-service",
  "scope": "charges:create",
  "act": {
    "sub": "spiffe://prod.acme.internal/ns/checkout/sa/checkout-service"
  },
  "exp": 1798810620
}
```

Now `billing-service` enforces *both* checks independently:

1. **Workload authorization:** the mTLS peer certificate matches `act.sub` (`checkout-service`) and is allowed to call `POST /v1/charges`.
2. **User authorization:** the JWT signature is valid, `aud` matches `billing-service` itself, `scope` includes `charges:create`, and `sub` (`user_9182`) owns the target resource.

Because the exchanged token is bound to `billing-service`'s audience and expires in 60 seconds, a compromised `reporting-service` cannot use it anywhere else, and `billing-service` can never be tricked into exercising its own privileges on behalf of an unauthorized caller—eliminating the confused deputy problem.

> [!WARNING] Never trust caller-asserted user headers without cryptographic binding
> Passing plain headers like `X-User-Id: user_9182` between internal services only works if *every* path into the service enforces strict mTLS and only a trusted gateway or BFF can talk to it. The moment a second internal caller is allowed through, any bug in that caller can forge `X-User-Id` for another tenant. Always verify signed tokens—or enforce strict per-principal authorization policies paired with audience-bound exchanged tokens.

## Operational trade-offs and failure scenarios

Zero trust adds real moving parts that must be engineered for reliability:

- **Control-plane and CA outages.** If SPIRE or `istiod` goes down, existing pods keep communicating until their SVIDs expire. Set SVID lifetimes long enough to survive a control-plane incident (for example, 1–4 hours rather than 5 minutes) and alert as soon as certificate rotation failures exceed zero.
- **STS latency and availability.** Calling an STS on every request adds network latency and a critical dependency. Cache exchanged tokens in memory keyed by `(user_sub, target_audience, scope)` for a fraction of their lifetime, or use token exchange selectively at trust boundaries (especially before high-impact domains like billing, identity, and tenant administration) rather than on every read-only hop.
- **Clock skew.** Short-lived X.509 certificates and 60-second JWTs fail immediately if node clocks drift. Run Network Time Protocol (NTP) sync monitoring on every cluster node and allow a bounded clock-skew leeway (such as 5–10 seconds) during validation.

For how this east-west identity layer sits inside the broader traffic architecture, see [API Gateway, Backend-for-Frontend, and Service Mesh](/blog/api-gateway-bff-and-service-mesh) and [distributed observability with OpenTelemetry and tracing](/blog/distributed-observability-otel-and-tracing) for auditing `sub` and `act` identities across traces.

## Verifying zero-trust policies in CI

Security policies silently rot when teams add temporary `PERMISSIVE` modes or wildcard allowlists during an incident and forget to remove them. Enforce zero-trust invariants in Continuous Integration (CI):

```bash
# Reject PeerAuthentication in PERMISSIVE mode and any AuthorizationPolicy with wildcard principals
conftest test infra/mesh/security/*.yaml --policy policy/zero_trust/
```

Pair static policy tests with an integration test in a staging cluster (or ephemeral kind cluster in CI) that spins up an unauthorized test pod, attempts to call `POST /v1/charges` on `billing-service` both over plaintext HTTP and with a valid mTLS cert from the wrong namespace, and asserts that both attempts return `403 Forbidden` or a TLS handshake failure.

> [!PRINCIPLE] Core principle
> Assume the internal cluster network is hostile. Authenticate every workload with short-lived mTLS SPIFFE identities, enforce default-deny least-privilege authorization policies, and replace broad end-user JWT forwarding with audience-bound OAuth 2.0 Token Exchange so no compromised service can act as a confused deputy.
