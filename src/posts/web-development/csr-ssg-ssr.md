---
title: "When the HTML is produced: CSR, SSG and SSR"
date: 2026-10-18
summary: "The three rendering modes differ in one thing, the moment the page HTML is produced, and that moment sets their costs."
series: web-frontend
order: 202
part: Needs to architecture
draft: false
---

**What you'll learn:** how the three rendering modes differ, what each one costs, and what hydration is.

The three rendering modes differ in one thing: **when the HTML is produced**.

![The three modes differ in when the page HTML is produced](diagram:when-html-is-produced)

Every row has one highlighted cell. That is the moment the page HTML actually comes into existence.

## CSR: client-side rendering

The HTML is an empty shell, and JavaScript builds the content inside the browser. Deployment is the simplest, because the output is only static files, and moving between pages feels smooth. The cost is that the first load waits for JavaScript—hurting Largest Contentful Paint (LCP)—and SEO and link sharing are weaker: Googlebot executes JavaScript in a delayed second wave, while social link-preview bots (Open Graph) and many AI crawlers do not execute JavaScript at all and only see an empty shell.

Typical use: dashboards, SaaS tools and creator tools. Example: the screens of an admin panel behind a login.

## SSG: static site generation

HTML is generated at build time, one file for each route. It is fast, cheap and good for SEO, and it needs no server. The cost is that content must be known at build time, so changing data means building again.

Typical use: blogs, documentation and portfolios. Example: this blog, where each post becomes an HTML file when the site is built.

## SSR: server-side rendering

The server generates the HTML on every request. Content is always current, can differ for each visitor, and is good for SEO. The cost is a server runtime that has to stay available, which means more money and more operations, and response time now depends on the server.

Typical use: product pages and social feeds. Example: a product page that must show up in search results and show today's stock. The server looks up the stock when a request arrives and sends back finished HTML.

## Hydration

The HTML from SSG and SSR arrives as plain markup: it shows the content, but nothing reacts to clicks yet. For the page to react, JavaScript has to take over. That takeover is **hydration**.

| Term | Meaning | Where it happens |
| --- | --- | --- |
| Rendering | Turning a component (a reusable piece of the page, such as a button) into HTML or a visible screen. The general word. | Any of the three places |
| Pre-rendering | Producing the HTML before the user receives the page. SSG and SSR both do this. | Build time or server |
| Hydration | After the HTML is already on screen, JavaScript downloads, attaches to it, binds events and creates state, so the page can respond | Browser |

So SSG and SSR pre-render the HTML, and hydration is what makes that HTML interactive. CSR does not pre-render, so it has nothing to hydrate.

![What the page looks like at each step, pre-rendered versus CSR](diagram:hydration-steps)

In the top row (SSG or SSR) the HTML arrives first, so content is visible quickly, but buttons do nothing until JavaScript has taken over. The CSR row has no hydration: the HTML is an empty shell and JavaScript builds the screen from nothing.

Concretely, the HTML already contains a button, but the button has no click handler. In the browser, React runs your components once more, since they already ran once to produce the HTML. It matches them to the HTML already on the page and attaches the click handlers, instead of throwing the HTML away and drawing it again. The price is that the JavaScript still has to download and run before anything responds. React reduces this in two ways. Selective hydration makes parts of the page interactive one by one, starting with the part the user touches first. Server Components run only on the server, so their code is never sent to the browser and never needs hydrating.

Hydration also requires the browser's first render to match the HTML produced on the server. Reading browser-only APIs like `window`, or non-deterministic values like `Date.now()` or `Math.random()`, during the initial render causes a **hydration mismatch**, forcing the framework to warn or discard and re-render that subtree.

## Modes can be mixed—and blended

Different pages of one site can use different modes: the home page SSG, product pages SSR, the admin area CSR. Modern frameworks also blend the three basics to avoid all-or-nothing trade-offs:

- **ISR and on-demand revalidation.** Serve pre-rendered HTML like SSG, then regenerate individual pages in the background on a timer or when a CMS webhook fires—fresh content without full rebuilds.
- **Streaming SSR (`<Suspense>`).** Instead of waiting for the slowest database query before sending the first byte, the server streams the page shell immediately and sends deferred `<Suspense>` chunks as each query resolves.
- **Partial Prerendering (PPR), Next.js 16 `use cache`, and Islands.** Even inside a *single* page, static and dynamic work can coexist: a static shell is served immediately while dynamic holes stream in (PPR / `use cache`), or static HTML ships with isolated interactive widgets hydrated on demand (Astro's Islands Architecture).

## Rendering mode and the backend are two separate questions

Rendering mode answers where the HTML comes from. It does not answer where the data lives or who checks permissions, and the two vary independently.

With CSR or SSG, the browser gets the page files from a CDN. If the page needs data per user, JavaScript then calls a backend API, which reads the database and returns JSON.

![CSR and SSG: files from a CDN, data from an API](diagram:csr-ssg-request-flow)

With SSR, the backend produces the finished HTML itself, reading the database on the way, while the JavaScript and CSS still come from a CDN.

![SSR: the backend returns finished HTML](diagram:ssr-request-flow)

So "SSR" is one way of having a backend, not the only one. [Full-stack framework or a separate backend](/blog/full-stack-or-separate-backend) covers how to choose between the shapes.

> [!PRINCIPLE] Core principle
> Choosing a rendering mode means choosing at which moment the page HTML is produced: build time, request time or in the browser.
