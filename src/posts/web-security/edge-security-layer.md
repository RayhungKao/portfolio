---
title: "The edge security layer: WAF, origin secrets, HSTS and zero-inbound tunnels"
date: 2026-12-31
summary: Closing the front door so attackers cannot bypass your CDN, downgrade HTTPS, or reach your origin server directly.
series: web-security
order: 404
part: Backend, data and edge
draft: false
---

**What you'll learn:** how to combine WAF rules, origin secrets, HSTS, and outbound-only tunnels so your origin server exposes zero public HTTP ports.

In [The edge layer: CDN and reverse proxy](/blog/edge-layer) we covered how Cloudflare absorbs floods before they reach your server. This article focuses on the security controls that lock the door between the internet, the edge, and your origin.

## Zero inbound ports with Cloudflare Tunnel

A classic weakness of placing a VPS behind a CDN is **origin exposure**: if someone learns your server's IP address (from old DNS records or certificate logs), they can bypass Cloudflare's WAF and rate limits entirely.

Two ways to prevent bypass:

1. **Firewall allowlist:** accept ports 80 and 443 only from Cloudflare's published IP ranges.
2. **Outbound-only tunnel (`cloudflared` or AWS VPC Link):** your server opens an outbound encrypted connection to Cloudflare's edge and closes **all inbound HTTP/HTTPS ports** completely (keeping only SSH or a zero-trust bastion for operations).

```text
Internet  ──▶  Cloudflare Edge (TLS + WAF + Rate limit + Transform Rule)
                     │
                     ▼  (outbound-only encrypted tunnel; 0 inbound HTTP ports)
               Origin (kamal-proxy / web / api)
```

## Origin secret verification

Even with a tunnel, adding a shared secret header (`x-origin-secret`) injected at the edge (for example via a Cloudflare Transform Rule) lets your API verify that a request actually passed through your configured edge rules. If someone hits the internal API port directly without the matching header, the API rejects it immediately with `403`.

Use constant-time comparison (`crypto.timingSafeEqual`) when checking the header, and store separate secrets for test and production environments.

## Managed WAF + targeted rate limits

Turn on your CDN's managed WAF ruleset to catch automated exploits, common CVEs, SQLi probes, and path-traversal scanners before they consume CPU on your origin. Pair it with explicit rate-limit rules on sensitive paths like `/api/auth/*` and `/v1/auth/*`.

## HSTS (HTTP Strict Transport Security)

Once a site serves HTTPS reliably, send the `Strict-Transport-Security` header so browsers refuse to downgrade future visits to plain HTTP:

```http
Strict-Transport-Security: max-age=31536000
```

Be cautious before adding `includeSubDomains` or `preload`: once submitted to browsers' preload list, *every* subdomain must stay valid HTTPS, and removing a domain takes months. Starting with `max-age=31536000` (one year) on the exact host gives strong protection without locking out future test subdomains.

> [!PRINCIPLE] Core principle
> Edge security only works if attackers cannot walk around it. Close inbound HTTP ports with a tunnel, verify an edge-injected origin secret on the API, enforce WAF + TLS Strict, and ship HSTS deliberately.
