---
title: "Service discovery, load balancing, and probes"
date: 2027-01-01
summary: "How services locate healthy peers, why L4 load balancing breaks HTTP/2 and gRPC, how misconfigured Kubernetes liveness probes trigger cluster-wide restart loops, and how to drain pods with zero dropped requests."
series: microservices
order: 403
part: Resilience under traffic and failure
draft: false
---

**What you'll learn:** how client-side and server-side service discovery compare, why Layer 4 (L4) load balancing fails on multiplexed HTTP/2 and gRPC connections, how `startupProbe`, `readinessProbe`, and `livenessProbe` differ (and why checking databases in liveness causes outages), and how `preStop` hooks and `SIGTERM` draining deliver zero-drop shutdowns.

In a static single-server deployment, Internet Protocol (IP) addresses rarely change. In a microservice cluster running on Kubernetes or elastic container fleets, pod IPs are ephemeral: autoscalers add instances during traffic spikes, nodes get patched, and rolling deployments replace every container several times a day.

Routing traffic reliably in a constantly shifting topology requires three pieces working in lockstep: **service discovery** to track live endpoints, **load balancing** at the right network layer, and **health probes plus graceful shutdown** so traffic never hits a cold or dying pod.

## Client-side vs. server-side service discovery

Every service call starts with resolving a logical name (like `inventory.internal`) to one or more healthy network endpoints. Two primary models handle this:

| Model | How it works | Common implementations | Trade-offs |
| --- | --- | --- | --- |
| Server-side discovery | Clients call a stable virtual IP or hostname; an external load balancer or kernel routing table forwards the traffic to a healthy pod. | Kubernetes `ClusterIP` Service (`kube-proxy` / eBPF), cloud Application Load Balancer (ALB). | Simple clients with zero discovery libraries, but adds a network hop or lacks request-level routing awareness. |
| Client-side discovery | Clients (or a local sidecar proxy) fetch the live endpoint list from a registry and choose an instance directly. | Headless Kubernetes Domain Name System (DNS), Consul, Envoy Endpoint Discovery Service (EDS). | Supports smart policies (least-request, zone affinity, outlier ejection) with no extra load balancer hop, but requires smart clients or a service mesh. |

Pure DNS discovery has a notorious trap: **Time to Live (TTL) caching**. Even if you set a 5-second DNS TTL, language runtimes and Java Virtual Machine (JVM) resolvers frequently cache A/AAAA records indefinitely unless configured otherwise, causing clients to send traffic to terminated pod IPs long after a deploy. Control-plane push protocols like Envoy EDS solve this by streaming endpoint additions and removals directly to sidecars in milliseconds. See [API Gateway, BFF, and Service Mesh](/blog/api-gateway-bff-and-service-mesh) for how sidecar proxies fit into east-west traffic.

## Why L4 load balancing fails on HTTP/2 and gRPC

A standard Kubernetes `ClusterIP` Service operates at **Layer 4 (L4)**—the Transmission Control Protocol (TCP) connection level. When a client opens a new TCP socket, `kube-proxy` picks one backend pod and pins that entire TCP connection to it for the life of the socket.

For short-lived HTTP/1.1 connections, L4 balancing distributes load reasonably well. For **HTTP/2** and **gRPC**, L4 balancing breaks completely. HTTP/2 multiplexes thousands of concurrent Remote Procedure Call (RPC) streams over a **single long-lived TCP connection**:

- Suppose Service A starts with 1 pod talking to Service B (2 pods). Service A opens one persistent HTTP/2 connection, which L4 pins to Pod B-1.
- Traffic surges 5x, and the Horizontal Pod Autoscaler (HPA) scales Service B from 2 pods to 10 pods.
- Because Service A reuses its existing TCP connection, **100% of its traffic stays pinned to Pod B-1**, while Pods B-2 through B-10 sit at 0% Central Processing Unit (CPU) utilization. Pod B-1 runs out of memory and crashes.

To balance HTTP/2 and gRPC evenly, you must load-balance at **Layer 7 (L7)**—per request/stream rather than per TCP connection. You have two clean options:

1. **Sidecar or L7 proxy (Envoy / Linkerd / Istio):** The proxy terminates HTTP/2 from the client and distributes individual RPC streams across all healthy backend pods discovered via EDS using power-of-two-choices (`least_request`) balancing.
2. **Client-side gRPC load balancing:** Point the gRPC client at a headless Kubernetes Service (`clusterIP: None`) or an xDS control plane, and enable `round_robin` balancing plus a `max_connection_age` setting on the server so clients periodically rebalance across newly scaled pods. See [Synchronous RPC, REST, gRPC, and schema evolution](/blog/sync-rpc-rest-grpc-and-schema-evolution) for more gRPC transport details.

## Kubernetes probes and the liveness trap

Kubernetes uses three distinct health probes to manage a pod's lifecycle:

| Probe | Question it answers | Action when it fails | What it should check |
| --- | --- | --- | --- |
| `startupProbe` | Has this slow-starting app finished initializing? | Delays `livenessProbe` and `readinessProbe` until it succeeds; kills the pod if `failureThreshold` is exceeded. | Local boot completion (config loaded, caches warmed). |
| `readinessProbe` | Can this pod accept live traffic right now? | Removes the pod IP from Service endpoints; **does not restart** the container. | Local readiness, plus critical local pools or graceful-shutdown flag. |
| `livenessProbe` | Is the process deadlocked or permanently wedged? | **Kills and restarts** the container via `kubelet`. | Only in-process health (event loop responsiveness, internal watchdog). |

> [!WARNING] Never check downstream databases or peer APIs in `livenessProbe`
> Checking PostgreSQL or Redis inside `/healthz` (liveness) is one of the most destructive anti-patterns in Kubernetes. If the database experiences a 10-second failover, every pod in your fleet fails its `livenessProbe` simultaneously. `kubelet` kills and restarts every pod at once; when they boot back up together, they hit the recovering database with a massive connection storm—turning a 10-second failover into a 20-minute outage. Restarting your app pod cannot fix a remote database.

Compare a dangerous probe configuration with a production-safe one:

```yaml
# Bad: liveness checks the DB, no startup probe, and no preStop drain window.
livenessProbe:
  httpGet:
    path: /health/full-db-check
    port: 8080
  periodSeconds: 5

# Fixed: liveness is process-local, readiness gates traffic, and preStop drains cleanly.
startupProbe:
  httpGet:
    path: /health/startup
    port: 8080
  failureThreshold: 30
  periodSeconds: 2
readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  periodSeconds: 5
  failureThreshold: 2
livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  periodSeconds: 10
  failureThreshold: 3
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 10"]
terminationGracePeriodSeconds: 45
```

## Graceful shutdown without dropped requests

Even with proper probes, rolling deployments frequently produce a burst of `502 Bad Gateway` or `Connection Reset` errors. The culprit is a race condition in Kubernetes pod termination.

When Kubernetes deletes a pod, **two things happen in parallel**:
1. The control plane removes the pod's IP from `EndpointSlices`, and `kube-proxy` / Envoy / ingress controllers asynchronously update their routing tables (which takes anywhere from 500 ms to 5 seconds).
2. `kubelet` sends `SIGTERM` to the container immediately.

If your server closes its listening socket the instant it receives `SIGTERM`, it rejects new requests that are still arriving from ingress controllers whose routing tables have not updated yet.

The clean four-step shutdown sequence eliminates those drops:

1. **`preStop` sleep (5–15 seconds):** Keep accepting requests while `EndpointSlice` removal propagates across every node and load balancer.
2. **Flip readiness to `503`:** On `SIGTERM` (or during `preStop`), fail `/health/ready` immediately so no new traffic is routed here.
3. **Stop accepting new connections and send drain signals:** Close the listener, send `Connection: close` on HTTP/1.1 responses, or send HTTP/2 / gRPC `GOAWAY` frames so clients open fresh streams on other pods.
4. **Await in-flight requests, then close pools:** Wait for active handlers to complete (bounded by `terminationGracePeriodSeconds` minus the `preStop` sleep), flush telemetry, close database pools, and exit with status `0`.

```ts
let isShuttingDown = false

app.get('/health/ready', (_req, res) => {
  res.status(isShuttingDown ? 503 : 200).json({ ok: !isShuttingDown })
})

process.on('SIGTERM', () => {
  isShuttingDown = true
  // Stop accepting new TCP connections while allowing in-flight requests to finish.
  server.close(async () => {
    await dbPool.end()
    process.exit(0)
  })
})
```

## Operational trade-offs

| Choice | What you gain | What you pay |
| --- | --- | --- |
| L7 proxy / service mesh for gRPC | True per-request load balancing across autoscaled pods | Extra memory, CPU overhead, and operational complexity of sidecars |
| Longer `preStop` sleep (10–15 s) | Near-zero `502` errors during rolling updates | Slightly slower rollout completion times |
| Strict process-only `livenessProbe` | Zero cascading restart storms during DB blips | Truly broken DB driver state requires pool self-healing or readiness ejection rather than pod kill |
| Checking dependencies in `readinessProbe` | Stops sending traffic to a pod that lost its local network path | If all pods lose the DB simultaneously, removing every pod from Endpoints can cause ingress `503`s instead of graceful app-level fallbacks |

With discovery, L7 balancing, and graceful shutdown in place, pods can enter and leave the fleet cleanly—which is the foundation for safe release strategies in [Zero-downtime rollouts, canary releases, and feature flags](/blog/zero-downtime-rollouts-canary-and-flags).

## Verifying probes and graceful shutdown in CI

You do not need a production outage to discover a broken probe or abrupt shutdown. Test both automatically in Continuous Integration (CI):

1. **Manifest policy checks:** Run a static policy tool (such as Open Policy Agent (OPA) / Conftest or Kyverno) against Kubernetes manifests to require `readinessProbe`, `livenessProbe`, `preStop` sleep, and `terminationGracePeriodSeconds >= 30`, and verify liveness and readiness do not point to the same deep-check URL.
2. **Dependency-fault liveness test:** In a containerized integration test, block the test database port and assert `/health/live` still returns `200 OK` (no restart loop).
3. **In-flight `SIGTERM` drain test:** Send a request that takes 1.5 seconds to process, send `SIGTERM` to the server process after 200 ms, and assert that (a) `/health/ready` immediately returns `503`, (b) the in-flight request completes with `200 OK`, and (c) the process exits cleanly with code `0` within 5 seconds.

> [!PRINCIPLE] Core principle
> Route traffic by live readiness, balance multiplexed protocols at Layer 7, keep liveness strictly local to the process, and always outlive endpoint propagation before closing a listening socket.
