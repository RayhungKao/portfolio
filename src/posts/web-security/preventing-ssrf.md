---
title: "When your backend is a client: preventing SSRF in URL fetchers"
date: 2026-12-31
summary: How user-supplied URLs trick your server into probing private networks and cloud metadata, concrete DNS rebinding, 302 redirect, and IPv4-mapped IPv6 bypasses, and how to build a safe outgoing fetcher.
series: web-security
order: 401
part: Backend, data and edge
draft: false
---

**What you'll learn:** why naive URL string checks fail against SSRF, how DNS rebinding, HTTP `302` redirects, and IPv4-mapped IPv6 addresses bypass basic filters, how to build a hardened outgoing fetcher with socket-time IP validation, and what infrastructure backstops and CI tests close the remaining gaps.

Whenever your backend accepts a URL from a user — to deliver a webhook, generate a link preview, or import a remote avatar — your server acts as an HTTP client inside your private network. That opens the door to **Server-Side Request Forgery (SSRF)** (see the [SaaS threat map](/blog/where-attacks-happen)).

For general reliability patterns on outgoing calls, see [Your backend is also a client](/blog/backend-as-a-client). Here we focus on the security boundary: stopping external users from steering your server toward internal targets.

## What attackers aim at

From the public internet, your internal infrastructure is unreachable behind a firewall or **Virtual Private Cloud (VPC)**. From inside your application server, however, those same endpoints are often one unauthenticated HTTP request away:

- **Cloud Instance Metadata Service (IMDS):** `http://169.254.169.254/latest/meta-data/iam/security-credentials/` on AWS (and equivalent link-local endpoints on GCP and Azure) can expose temporary **Identity and Access Management (IAM)** credentials attached to the virtual machine or container task.
- **Internal databases and caches:** `http://127.0.0.1:6379` (Redis), `http://10.0.1.24:9200` (Elasticsearch), or internal admin APIs that rely on network isolation instead of strong per-request authentication.
- **Internal network reconnaissance:** even when your server does not return the full response body to the user (**blind SSRF**), response timing differences (`ECONNREFUSED` in 2 ms vs a timeout in 5 seconds) let an attacker map open ports across your private subnets.

## Four bypasses that defeat naive URL checks

A common first attempt is checking the hostname string before calling `fetch()` — for example, rejecting `"localhost"`, `"127.0.0.1"`, or URLs starting with `"http://10."`. Following the OWASP SSRF Prevention guidelines, string-based blocklists fail against four well-known bypasses:

1. **Alternate IP encodings and IPv4-mapped IPv6:**
   Operating system resolvers accept decimal, hexadecimal, and shorthand IP notations. `http://2130706433/`, `http://0x7f000001/`, and `http://127.1/` all resolve to `127.0.0.1`. On dual-stack hosts, **IPv4-mapped IPv6** addresses such as `http://[::ffff:127.0.0.1]/` or `http://[::ffff:169.254.169.254]/` slip past checks that only inspect IPv4 ranges.
2. **HTTP `302` redirect traps:**
   The attacker submits `https://attacker.example/logo.png`, which resolves to a public IP and passes your check. When your server fetches it, `attacker.example` responds with `302 Found` and `Location: http://169.254.169.254/latest/meta-data/`. Because `fetch()` defaults to `redirect: 'follow'`, your HTTP client dutifully follows the redirect straight into cloud metadata without re-running your validator.
3. **DNS rebinding (Time-of-Check to Time-of-Use):**
   The attacker owns `rebind.attacker.example` and configures its **Domain Name System (DNS)** server with a Time-to-Live (TTL) of 0 seconds. On the first lookup (your validation check), their DNS server returns a public IP (`93.184.216.34`). Milliseconds later, when `fetch()` performs a second DNS lookup to open the TCP socket, the DNS server returns `127.0.0.1` or `169.254.169.254`.
4. **Scheme and parser differentials:**
   Allowing arbitrary URL schemes lets attackers use `file:///etc/passwd` to read local files or `gopher://127.0.0.1:6379/_FLUSHALL` to smuggle raw protocol commands into Redis. Even within HTTP, userinfo syntax like `https://allowed.example@127.0.0.1/` can trick naive regex parsers into validating `allowed.example` while the HTTP client connects to `127.0.0.1`.

## Building a safe `publicFetch` (bad vs fixed)

Compare a vulnerable URL fetcher with one that validates the resolved IP at socket connection time and re-checks every redirect hop:

```ts
// BAD: string check + separate DNS lookup + automatic redirects
export async function unsafeFetch(rawUrl: string): Promise<Response> {
  if (rawUrl.includes('localhost') || rawUrl.includes('127.0.0.1')) {
    throw new Error('Blocked');
  }
  // Vulnerable to 0x7f000001, ::ffff:127.0.0.1, 302 redirects, and DNS rebinding
  return fetch(rawUrl);
}
```

To close all four bypasses in Node.js, validate the scheme with `new URL()`, inspect the resolved IP **inside the socket `lookup` hook** (so only one DNS resolution occurs and **Transport Layer Security (TLS)** certificate verification plus **Server Name Indication (SNI)** continue to work cleanly against the original hostname), follow redirects manually, and cap both time and response size:

```ts
import dns from 'node:dns';
import net from 'node:net';
import { Agent, fetch as undiciFetch } from 'undici';

function isBlockedIp(rawIp: string): boolean {
  // Unwrap IPv4-mapped IPv6 (e.g. ::ffff:127.0.0.1 or ::ffff:7f00:1)
  const ip = rawIp.toLowerCase().startsWith('::ffff:') ? rawIp.slice(7) : rawIp.toLowerCase();

  if (net.isIPv4(ip)) {
    const [a, b] = ip.split('.').map(Number);
    return (
      a === 0 ||                            // 0.0.0.0/8
      a === 10 ||                           // 10.0.0.0/8 (private)
      (a === 100 && b >= 64 && b <= 127) || // 100.64.0.0/10 (CGNAT)
      a === 127 ||                          // 127.0.0.0/8 (loopback)
      (a === 169 && b === 254) ||           // 169.254.0.0/16 (link-local / IMDS)
      (a === 172 && b >= 16 && b <= 31) ||  // 172.16.0.0/12 (private)
      (a === 192 && b === 168) ||           // 192.168.0.0/16 (private)
      a >= 224                              // multicast & reserved
    );
  }
  // IPv6 loopback (::1), unspecified (::), unique local (fc00::/7), link-local (fe80::/10)
  return (
    ip === '::' ||
    ip === '::1' ||
    ip.startsWith('fc') ||
    ip.startsWith('fd') ||
    ip.startsWith('fe8') ||
    ip.startsWith('fe9') ||
    ip.startsWith('fea') ||
    ip.startsWith('feb')
  );
}

const safeAgent = new Agent({
  connect: {
    lookup(hostname, options, callback) {
      dns.lookup(hostname, { ...options, all: true }, (err, addresses) => {
        if (err) return callback(err, []);
        for (const entry of addresses) {
          if (isBlockedIp(entry.address)) {
            return callback(new Error(`SSRF blocked: ${entry.address}`), []);
          }
        }
        return callback(null, addresses);
      });
    },
  },
});

export async function publicFetch(rawUrl: string, maxRedirects = 5, maxBytes = 2 * 1024 * 1024) {
  let current = new URL(rawUrl);

  for (let hop = 0; hop <= maxRedirects; hop++) {
    if (current.protocol !== 'https:' && current.protocol !== 'http:') {
      throw new Error(`Unsupported protocol: ${current.protocol}`);
    }
    const res = await undiciFetch(current, {
      dispatcher: safeAgent,
      redirect: 'manual',
      signal: AbortSignal.timeout(8_000),
    });

    if (res.status >= 300 && res.status < 400) {
      const location = res.headers.get('location');
      if (!location) throw new Error('Redirect without Location header');
      current = new URL(location, current);
      continue;
    }

    // Stream-bound the body so an infinite response cannot trigger Out of Memory (OOM)
    const chunks: Uint8Array[] = [];
    let total = 0;
    for await (const chunk of res.body ?? []) {
      total += chunk.byteLength;
      if (total > maxBytes) throw new Error('Response exceeded max size');
      chunks.push(chunk);
    }
    return { status: res.status, headers: res.headers, body: Buffer.concat(chunks) };
  }
  throw new Error('Too many redirects');
}
```

In production, prefer a battle-tested IP-parsing library such as `ipaddr.js` (which handles every compressed IPv6 and **Classless Inter-Domain Routing (CIDR)** edge case, including hex IPv4-mapped forms like `::ffff:7f00:1`) rather than hand-rolled prefix checks. Notice also that we strip or reject credentials in URLs (`current.username || current.password`) and avoid forwarding internal cookies or `Authorization` headers on outgoing requests.

## Operational trade-offs and infrastructure backstops

Application-layer validation is only one layer of [Defence in depth](/blog/defence-in-depth-three-stages). Consider two architectural trade-offs as your SaaS grows:

- **In-process safe fetcher vs dedicated egress proxy:** An in-process `publicFetch` adds zero extra infrastructure, but every new service or runtime (Python, Go, Node.js) must remember to use it. At scale, route user-triggered outbound traffic (webhooks, link previews, PDF renderers) through a dedicated **egress proxy** (such as Smokescreen or Squid) in an isolated VPC subnet with **no network route** to internal databases, Redis, or admin APIs.
- **Allowlists beat blocklists when targets are known:** If a feature only calls known partner APIs (like Stripe or GitHub), enforce a strict hostname allowlist instead of accepting arbitrary public URLs.

Pair application controls with two host-level backstops:

1. **Enforce Instance Metadata Service version 2 (IMDSv2) on cloud VMs:** AWS IMDSv2 requires a `PUT /latest/api/token` request with a custom header before reading metadata, blocking `GET`-based SSRF. Setting the hop limit to `1` also stops containers from reaching host metadata across a bridge.
2. **Authenticate every internal service:** Never treat `localhost` or VPC membership as implicit trust. Require passwords or mutual TLS on Redis, PostgreSQL, and internal admin APIs.

## CI verification

Add automated tests in **Continuous Integration (CI)** exercising `publicFetch` against IP edge cases and a local stub HTTP server:

- Assert `127.0.0.1`, `[::1]`, `[::ffff:127.0.0.1]`, `169.254.169.254`, `0x7f000001`, `file:///etc/passwd`, and `gopher://127.0.0.1:6379` are rejected before any socket connects.
- Serve a `302 Found` redirect to `http://127.0.0.1:9999/secret` and verify `publicFetch` aborts on the redirect hop.
- Stream a 5 MB response and assert `publicFetch` aborts cleanly once the 2 MB limit is exceeded.

> [!PRINCIPLE] Core principle
> Validate the resolved IP at socket connection time, never the raw URL string beforehand. Re-check every redirect hop, bound timeouts and response bytes, and backstop application code with IMDSv2 and egress network isolation so a single missed edge case cannot leak cloud credentials.
