---
title: "When your backend is a client: preventing SSRF in URL fetchers"
date: 2026-12-31
summary: How user-supplied URLs trick your server into probing private networks and cloud metadata, and how to build a safe outgoing fetcher.
series: web-security
order: 401
part: Backend, data and edge
draft: false
---

**What you'll learn:** why naive URL string checks fail against SSRF, the DNS rebinding and redirect traps, and the layered controls needed whenever your backend fetches a URL supplied by a user.

Whenever your backend takes a URL from a user — to audit a website's favicons, generate a link preview, or fetch a remote avatar — your server becomes a proxy into whatever network it can reach. That opens the door to **Server-Side Request Forgery (SSRF)**.

For general reliability patterns on outgoing calls, see [Your backend is also a client](/blog/backend-as-a-client). Here we focus on the security boundary.

## What attackers aim at

- **Cloud metadata endpoints:** `http://169.254.169.254/latest/meta-data/iam/security-credentials/` to steal temporary IAM credentials on AWS/GCP/Azure.
- **Internal services:** `http://127.0.0.1:6379` (Redis), `http://postgres:5432`, or internal admin endpoints that have no public DNS entry.
- **Redirect tricks:** submitting `https://public-site.example/go`, which returns `302 Found` pointing to `http://169.254.169.254/...`.
- **DNS rebinding:** controlling `evil.example` so the first DNS lookup returns a public IP (passing your check) and the second lookup during `fetch()` returns `127.0.0.1`.

## Why string checks never work

Blocking `"localhost"` or `"127.0.0.1"` fails instantly against alternate representations: `http://2130706433/`, `http://0x7f000001/`, `http://[::1]/`, or a public domain whose DNS `A` record points to `127.0.0.1`.

## Building a safe `publicFetch`

1. **Allow only `http:` and `https:` schemes** — reject `file:`, `ftp:`, `gopher:`, and `data:`.
2. **Resolve DNS and validate the actual IP address** before connecting, rejecting every non-public range (loopback `127.0.0.0/8`, private `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, link-local `169.254.0.0/16`, IPv6 `::1`, `fc00::/7`, `fe80::/10`, and IPv4-mapped IPv6 addresses like `::ffff:127.0.0.1`).
3. **Pin the resolved IP or validate inside the socket lookup hook** so a second DNS lookup cannot swap in an internal IP (defeating DNS rebinding).
4. **Follow redirects manually (`redirect: 'manual'`)** and re-run steps 1–3 on every hop, capping the redirect count (for example 5 hops).
5. **Enforce tight timeouts and max byte limits** (for example 8 seconds and 2 MB) so an attacker cannot hang a worker or fill memory with an infinite stream.

## Infrastructure backstops

Even if application code slips, two host settings shrink the blast radius:

- Require **IMDSv2** on cloud VMs (forces a `PUT` token request before reading metadata, blocking simple GET-based SSRF).
- Keep databases and Redis authenticated and isolated on a private network rather than trusting `localhost` blindly.

> [!PRINCIPLE] Core principle
> Validate the resolved IP at connection time, not the URL string before the call. Re-check every redirect hop, bound time and size, and harden cloud metadata so a single missed edge case cannot leak IAM keys.
