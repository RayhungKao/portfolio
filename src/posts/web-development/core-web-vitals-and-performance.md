---
title: "Core Web Vitals and frontend performance: LCP, INP, and CLS"
date: 2027-01-01
summary: "How Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS) measure real user experience, lab vs. field telemetry, concrete code fixes, and CI performance budgets."
series: web-frontend
order: 404
part: Ship it
draft: false
---

**What you'll learn:** what LCP, INP, and CLS actually measure (and why INP replaced FID), the difference between lab scores and Real User Monitoring at the 75th percentile, concrete bad-vs-fixed optimizations for each vital, and how to enforce bundle and Lighthouse budgets in CI.

A fast local build on a high-end laptop with fiber internet tells you almost nothing about how a SaaS web app feels on a mid-range Android phone over congested 4G. Performance engineering needs metrics tied directly to what users see and feel—not just when `DOMContentLoaded` fires.

Google's **Core Web Vitals** distill user-perceived speed into three measurements that cover loading, responsiveness, and visual stability.

## The three Core Web Vitals (2026–2027 thresholds)

Each vital evaluates the **75th percentile (p75)** of page loads across mobile and desktop—meaning at least 75% of real visits must meet the "Good" threshold:

| Metric | Full name | What it measures | Good | Needs improvement | Poor |
| --- | --- | --- | --- | --- | --- |
| **LCP** | Largest Contentful Paint | Time until the largest visible image, video poster, or text block finishes rendering in the viewport | ≤ 2.5 s | 2.5 s – 4.0 s | > 4.0 s |
| **INP** | Interaction to Next Paint | Latency from a user interaction (click, tap, key press) to the next painted visual frame, measuring the worst-case interaction across the entire page session | ≤ 200 ms | 200 ms – 500 ms | > 500 ms |
| **CLS** | Cumulative Layout Shift | Sum of unexpected layout shift scores (impact fraction × distance fraction) during the page's lifespan | ≤ 0.1 | 0.1 – 0.25 | > 0.25 |

**Why INP replaced FID in 2024:** **First Input Delay (FID)** only measured the input delay of the *very first* click before JavaScript event handlers even ran. A page could score a 10 ms FID and still freeze for 600 ms every time the user opened a filter dropdown. **INP** tracks every click, tap, and key press for the entire session and measures the full cycle—input delay, event callback execution, and browser presentation (layout + paint)—reporting the slowest interaction (or the 98th percentile on very long sessions).

## Lab data vs. field data (RUM and CrUX)

Teams often celebrate a 98/100 Lighthouse score while real customers still complain that the dashboard feels sluggish. The reason is the gap between **lab data** and **field data**:

- **Lab data** (Lighthouse, WebPageTest, Chrome DevTools Performance panel) runs in a synthetic, repeatable environment with simulated throttling. It is ideal for debugging regressions before shipping and gating pull requests in Continuous Integration (CI), but it cannot capture real authentication states, warm vs. cold caches, or real user click patterns—which is why Lighthouse cannot directly measure real-session INP and uses **Total Blocking Time (TBT)** as a lab proxy.
- **Field data / Real User Monitoring (RUM)** measures actual user sessions in production. The **Chrome User Experience Report (CrUX)** aggregates public field telemetry from opted-in Chrome users over a rolling 28-day window (used by PageSpeed Insights and Google Search Console). For authenticated SaaS dashboards—which CrUX often cannot segment by route or feature—instrument the official `web-vitals` package to send p75 metrics to your own analytics endpoint:

```ts
import { onCLS, onINP, onLCP } from 'web-vitals'

function reportVital(metric: { name: string; value: number; rating: string }) {
  const body = JSON.stringify({
    name: metric.name,
    value: Math.round(metric.name === 'CLS' ? metric.value * 1000 : metric.value),
    rating: metric.rating,
    path: window.location.pathname,
  })
  navigator.sendBeacon('/api/telemetry/vitals', body)
}

onLCP(reportVital)
onINP(reportVital)
onCLS(reportVital)
```

Using `navigator.sendBeacon` ensures telemetry flushes reliably when the user navigates away or closes the tab without blocking the main thread.

## Fixing LCP: stop delaying the hero element

LCP breaks down into four phases: **Time to First Byte (TTFB)**, resource load delay, resource load duration, and element render delay. The single most common self-inflicted LCP bug is putting `loading="lazy"` on an above-the-fold hero image—or discovering the image URL only after a client-side JavaScript bundle downloads and fetches JSON.

```tsx
// Bad: lazy-loading the hero image delays discovery and deprioritizes the fetch
<img
  src="/images/dashboard-hero.png"
  alt="Workspace overview"
  loading="lazy"
/>
```

```tsx
// Fixed: discoverable in initial HTML, high fetch priority, modern format, explicit size
<img
  src="/images/dashboard-hero.avif"
  alt="Workspace overview"
  width={1200}
  height={630}
  fetchPriority="high"
  decoding="async"
/>
```

In Next.js, passing `priority` (or `preload` in newer versions) to `next/image` adds `fetchpriority="high"` and injects a `<link rel="preload">` into the document `<head>`. Pair that with Server-Side Rendering (SSR) or Static Site Generation (SSG) (see [CSR, SSG and SSR](/blog/csr-ssg-ssr)) so the browser's preload scanner sees the hero image URL in the very first HTML chunk instead of waiting for JavaScript hydration.

## Fixing CLS: reserve space before assets arrive

Layout shifts happen when the browser lays out text, and then a late-arriving image, web font, or injected banner pushes everything down—causing users to accidentally click the wrong button.

```tsx
// Bad: no dimensions on the image and an unreserved announcement banner
export function PromoHeader({ banner }: { banner: string | null }) {
  return (
    <header>
      {banner && <div className="banner">{banner}</div>}
      <img src="/images/product-shot.webp" alt="Product screenshot" />
    </header>
  )
}
```

```css
/* Fixed: reserve aspect ratio for media and use font fallback metrics */
.product-shot {
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9;
}

@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter-var.woff2') format('woff2');
  font-display: swap;
  size-adjust: 100%;
}
```

In Next.js, `next/font` automatically generates size-adjusted fallback font descriptors (`ascent-override`, `descent-override`, `size-adjust`) so swapping from the system fallback font to your web font causes near-zero text reflow. For dynamic banners, Skeleton placeholders, or ads, reserve a fixed `min-height` container up front or render the banner in a fixed overlay rather than pushing document flow downward.

## Fixing INP: break up Long Tasks on the main thread

The browser's main thread handles JavaScript execution, style calculation, layout, and paint. Any synchronous JavaScript block running longer than **50 milliseconds** is a **Long Task**; if a user clicks while a 300 ms Long Task is running, the browser cannot even start handling the click until that task finishes.

```tsx
// Bad: filtering and re-rendering 10,000 rows synchronously blocks the keystroke paint
function handleSearch(value: string) {
  setQuery(value)
  setFilteredRows(filterAndSortRows(allRows, value))
}
```

```tsx
// Fixed: keep the input urgent, mark expensive table re-render as a non-urgent transition
import { startTransition, useState } from 'react'

function handleSearch(value: string) {
  setQuery(value) // Urgent: browser paints the typed character immediately
  startTransition(() => {
    setFilteredRows(filterAndSortRows(allRows, value))
  })
}
```

Three complementary techniques keep INP under 200 ms:

1. **Prioritize urgent updates with `startTransition` or `useDeferredValue`:** React yields back to the browser so the typed character or clicked button state paints before heavy list reconciliation runs.
2. **Yield inside long loops:** When processing large client-side batches, yield to the event loop with `await scheduler.yield()` (falling back to `new Promise((r) => setTimeout(r, 0))` in browsers without `scheduler.yield`) so pending user inputs can interrupt the batch.
3. **Move heavy computation off the main thread:** CSV parsing, cryptographic hashing, syntax highlighting, or image processing belong in a **Web Worker** (see [Web Worker vs Service Worker](/blog/web-worker-vs-service-worker)), keeping the main thread free for UI frames.

## Operational trade-offs

- **Preloading everything destroys priority.** Adding `fetchPriority="high"` to five images negates the signal and starves critical CSS and fonts. Reserve it for the single LCP candidate.
- **Aggressive code splitting can hurt INP.** Lazy-loading every small modal shrinks initial JavaScript, but adds a network round-trip on click over slow mobile networks. Prefetch likely dialogs on hover or focus.
- **Web Workers add serialization overhead.** Moving a 2 ms sort into a Worker can be *slower* than the main thread because `postMessage` copies structured data unless you transfer an `ArrayBuffer`. Profile first; offload only tasks exceeding ~16–50 ms.

## Enforcing budgets in CI (Lighthouse CI and bundle checks)

Performance regresses silently: one 180 KB date-formatting library or an unoptimized hero PNG can slip into a pull request and double mobile LCP. Guard against regressions automatically in CI with **Lighthouse CI** (`@lhci/cli`) and bundle-size checks:

```json
{
  "ci": {
    "collect": {
      "url": ["http://localhost:3000/", "http://localhost:3000/pricing"],
      "numberOfRuns": 3
    },
    "assert": {
      "assertions": {
        "largest-contentful-paint": ["error", { "maxNumericValue": 2500 }],
        "cumulative-layout-shift": ["error", { "maxNumericValue": 0.1 }],
        "total-blocking-time": ["error", { "maxNumericValue": 200 }],
        "resource-summary:script:size": ["warn", { "maxNumericValue": 204800 }]
      }
    }
  }
}
```

Run `numberOfRuns: 3` (or 5) so Lighthouse CI evaluates the median run and avoids flaking on noisy CI runners, and combine it with a build-time bundle budget (such as `size-limit` or Next.js build output checks) so oversized JavaScript chunks fail the pull request before they ever reach production.

> [!PRINCIPLE] Core principle
> Optimize for what real users experience at the 75th percentile—not a single local Lighthouse score. Make the LCP resource discoverable immediately, reserve layout space before assets arrive, keep the main thread free of Long Tasks, and lock those gains in with automated CI budgets.
