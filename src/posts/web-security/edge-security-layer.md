---
title: "The edge security layer: WAF, origin secrets, HSTS and zero-inbound tunnels"
date: 2026-12-31
summary: Closing the front door so attackers cannot discover your origin IP, bypass your CDN and WAF, downgrade HTTPS, or lock you into an irreversible HSTS preload trap.
series: web-security
order: 404
part: Backend, data and edge
draft: false
---

**What you'll learn:** how attackers uncover your origin server's IP address even behind a CDN, how zero-inbound tunnels and firewall allowlists close direct origin access, how to verify an edge-injected origin secret with `crypto.timingSafeEqual` and rotate it safely, why TLS Full (Strict) and Managed WAF matter, and how to roll out HSTS without falling into the `preload` trap.

In [The edge layer: CDN and reverse proxy](/blog/edge-layer) we covered how a **Content Delivery Network (CDN)** absorbs traffic spikes and caches assets before they hit your servers. This article covers the security controls at that same boundary: ensuring every request from the internet actually passes through your edge defences before touching your application.

## 1. How origin IPs leak (even behind a CDN)

Placing a **Virtual Private Server (VPS)** or load balancer behind Cloudflare or CloudFront gives a false sense of security if your origin still listens on a public IP address. Attackers routinely uncover origin IPs through four passive sources:

- **Historical Domain Name System (DNS) records:** Services like SecurityTrails archive every `A` record your domain ever pointed to before you turned on CDN proxying.
- **Certificate Transparency (CT) logs:** Every publicly trusted **Transport Layer Security (TLS)** certificate is recorded in public append-only CT logs. A forgotten staging subdomain (`origin.example.com` or `staging.example.com`) sharing the same IP gives your origin away immediately.
- **Outbound traffic leaks:** Sending transactional emails, webhooks, or SSRF callbacks directly from your application server reveals its egress IP address in headers or receiver logs.
- **Internet-wide scanners:** Scanners like Shodan and Censys probe all of IPv4 on port 443 and index every server whose TLS certificate matches `*.example.com`.

Once an attacker knows your origin IP, a single command — `curl -H "Host: app.example.com" https://203.0.113.42/api/auth/login` — bypasses your **Web Application Firewall (WAF)**, DDoS mitigation, and edge rate limits completely.

## 2. Closing inbound ports: firewall allowlists vs zero-inbound tunnels

You have two proven ways to eliminate direct-to-origin bypass:

1. **Private VPC + firewall allowlist:** Place your application servers in private **Virtual Private Cloud (VPC)** subnets behind an **Application Load Balancer (ALB)** whose security group accepts port 443 *only* from your CDN's published IP ranges (and automatically updates if those ranges change).
2. **Outbound-only encrypted tunnel:** Run a tunnel daemon (`cloudflared` or AWS PrivateLink / VPC Lattice) on your origin that initiates an *outbound* encrypted connection to the edge. You close **all inbound HTTP/HTTPS ports (80 and 443)** on the server firewall completely, leaving zero public attack surface on your origin IP.

![Zero-inbound origin behind Cloudflare Edge and outbound-only encrypted tunnel](diagram:edge-zero-inbound-tunnel)

**Operational trade-off:** Outbound tunnels eliminate public IP exposure and firewall-rule drift, making them ideal for single-VPS or multi-cloud setups. In return, the tunnel daemon becomes part of your availability path — run at least two redundant tunnel replicas across separate instances or availability zones so a single process restart never drops traffic, and monitor tunnel health alongside your API.

## 3. Origin secret verification with `crypto.timingSafeEqual`

Even with a firewall allowlist or tunnel, a second control prevents misrouted traffic and multi-tenant CDN bypass (where another customer on the same CDN creates a zone pointing to your origin IP): configure your edge (for example via a Cloudflare Transform Rule or CloudFront Custom Origin Header) to inject a shared secret header (`x-origin-secret`) on every forwarded request, and reject any request on your API that lacks it.

Never compare secrets with `===` or `!==`, which short-circuit on the first mismatched byte and leak secret length or prefix information through response-time side channels:

```ts
// BAD: non-constant-time comparison + crashes or misbehaves on missing/array headers
app.use((req, res, next) => {
  if (req.headers['x-origin-secret'] !== process.env.ORIGIN_SECRET) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  next();
});
```

Instead, hash both values to a fixed 32-byte digest and compare with `crypto.timingSafeEqual`, while accepting both a current and next secret so you can rotate keys with zero downtime:

```ts
import crypto from 'node:crypto';
import type { Request, Response, NextFunction } from 'express';

function constantTimeEquals(provided: string, expected: string): boolean {
  // Hashing normalizes both buffers to 32 bytes so timingSafeEqual never leaks length
  const a = crypto.createHash('sha256').update(provided).digest();
  const b = crypto.createHash('sha256').update(expected).digest();
  return crypto.timingSafeEqual(a, b);
}

const VALID_SECRETS = [
  process.env.ORIGIN_SECRET_CURRENT,
  process.env.ORIGIN_SECRET_NEXT,
].filter((s): s is string => Boolean(s));

export function verifyOriginSecret(req: Request, res: Response, next: NextFunction) {
  const header = req.headers['x-origin-secret'];
  const provided = typeof header === 'string' ? header : '';

  if (!provided || !VALID_SECRETS.some((secret) => constantTimeEquals(provided, secret))) {
    return res.status(403).json({ error: 'Direct origin access denied' });
  }
  return next();
}
```

Always provision distinct origin secrets for staging and production environments, and strip `x-origin-secret` from logs so it never leaks into observability pipelines.

## 4. TLS Full (Strict), Managed WAF, and targeted rate limits

Lock down the edge configuration itself across three pillars:

- **TLS Full (Strict), never Flexible:** CDN "Flexible" TLS terminates HTTPS at the edge and speaks **plain HTTP** to your origin, exposing credentials and session cookies across the backhaul network. Always enable **Full (Strict)** with a valid origin certificate (or **Mutual TLS (mTLS)** via Authenticated Origin Pulls so the origin cryptographically verifies the CDN's client certificate).
- **Managed WAF rulesets:** Enable your CDN's managed WAF (such as the OWASP Core Rule Set and automated virtual patches for newly disclosed **Common Vulnerabilities and Exposures (CVEs)**) to drop automated **SQL Injection (SQLi)** probes, path-traversal scanners, and exploit bots before they consume origin CPU.
- **Targeted edge rate limits:** Pair broad WAF protection with tight per-IP and per-account rate limits on high-cost or credential-stuffing endpoints like `/api/auth/*`, `/api/billing/*`, and password resets (see [Rate limiting and abuse control](/blog/rate-limiting-and-abuse-control)).

**Operational trade-off:** Aggressive WAF rules can occasionally block legitimate SaaS payloads (for example, a customer saving a webhook description that happens to contain SQL keywords). Roll out new custom WAF rules in `Log` / `Simulate` mode for 24–48 hours, review false positives, and then switch to `Block`.

## 5. HSTS and the `preload` trap

**HTTP Strict Transport Security (HSTS)** tells browsers to refuse plain HTTP connections to your domain on future visits, blocking **Man-in-the-Middle (MITM)** SSL-stripping downgrades on untrusted Wi-Fi networks:

```http
Strict-Transport-Security: max-age=31536000
```

Roll HSTS out deliberately rather than copying the most aggressive snippet from a blog post:

1. Start with a short TTL (`max-age=300`, five minutes) on your primary host to verify every redirect and certificate chain works over HTTPS.
2. Ramp up to `max-age=31536000` (one year) once HTTPS is rock-solid.
3. **Beware the `includeSubDomains; preload` trap:** Submitting your domain to the browser HSTS preload list (`hstspreload.org`) hardcodes your root domain *and every subdomain* as HTTPS-only inside Chrome, Firefox, and Safari binaries. If your team has a legacy marketing site, an internal tool (`metrics.example.com`), or a local HTTP dev alias under that domain without valid TLS, browsers will block it with an unbypassable error — and getting removed from browser preload lists takes months. Only add `includeSubDomains; preload` when you own and enforce HTTPS across the entire domain tree.

## CI verification

Verify your edge-origin contract automatically in **Continuous Integration (CI)** and post-deploy smoke checks:

- Unit-test `verifyOriginSecret` to assert that missing headers, empty strings, array headers, and wrong secrets return `403`, while both `ORIGIN_SECRET_CURRENT` and `ORIGIN_SECRET_NEXT` succeed.
- Run a post-deploy smoke test against staging and production asserting that `https://app.example.com` returns `Strict-Transport-Security` with `max-age >= 31536000` and that HTTP port 80 redirects cleanly to HTTPS (`301`/`308`).
- Periodically scan your origin IP from outside the VPC to verify ports 80 and 443 are closed or reject requests without the edge secret.

> [!PRINCIPLE] Core principle
> Edge security only protects you if attackers cannot walk around it. Close inbound HTTP ports with a tunnel or strict VPC allowlist, verify a constant-time edge-injected origin secret on the API, enforce TLS Full (Strict) and Managed WAF, and deploy HSTS gradually without stepping blindly into the `preload` trap.
