---
title: "Frontend testing strategy: unit, component, MSW, and Playwright E2E"
date: 2027-01-01
summary: "How to balance Vitest unit tests, Testing Library component tests, Mock Service Worker with Zod contract validation, and Playwright E2E tests so your CI suite stays fast, trustworthy, and flake-free."
series: web-frontend
order: 405
part: Ship it
draft: false
---

**What you'll learn:** how to structure a modern frontend testing pyramid across Vitest, Testing Library, and Playwright, why querying by accessible roles beats CSS selectors and snapshots, how to prevent mock drift with Mock Service Worker (MSW) and Zod schemas, and how to run each test layer in CI without slow, flaky builds.

Most frontend test suites fail in one of two ways: either they are full of brittle snapshot and mock tests that pass while the real checkout flow is broken, or they pile every edge case into slow End-to-End (E2E) browser tests until Continuous Integration (CI) takes 25 minutes and developers start clicking "Re-run failed jobs" without reading the logs.

A sustainable testing strategy pushes each assertion to the lowest layer that still gives real confidence.

## The modern frontend testing pyramid

Rather than treating all tests equally, split your suite into three distinct layers with clear responsibilities:

| Layer | Tooling | What it tests | Speed | Where mocks live |
| --- | --- | --- | --- | --- |
| **Unit** | Vitest | Pure TypeScript functions: price calculators, date formatters, validators, state reducers | < 5 ms per test | None (pure inputs → outputs) |
| **Component** | Vitest + Testing Library + MSW | Interactive UI components, form validation, loading/error/rollback states, keyboard behavior | 20–100 ms per test | Network boundary only (MSW) |
| **End-to-End (E2E)** | Playwright | Critical multi-page user journeys against a real server and database (sign-up, billing, core workflow) | 2–10 s per journey | Real stack (mock only third-party payment/email gateways) |

Notice the middle layer: **component tests** do the heaviest lifting in modern web applications. They render real components into a simulated Document Object Model (DOM) such as `jsdom` or `happy-dom`, trigger real clicks and typing via `@testing-library/user-event`, and run hundreds of scenarios in a few seconds—leaving Playwright free to guard the small set of high-value journeys that actually require a real browser, real routing, and a real backend.

## Query like a user, not a compiler

The fastest way to make a component test brittle is coupling it to CSS class names, internal component state, or `data-testid` attributes that users never see. Testing Library encourages querying by **accessible roles and labels**—which simultaneously verifies your [accessibility semantics](/blog/accessibility-and-semantic-html).

```tsx
// Bad: coupled to internal CSS classes, DOM nesting, and a brittle snapshot
it('submits the invite form', async () => {
  const { container } = render(<InviteForm />)
  const input = container.querySelector('.invite-box input[type="text"]')!
  fireEvent.change(input, { target: { value: 'alex@acme.test' } })
  fireEvent.click(container.querySelector('.btn-primary')!)

  expect(container).toMatchSnapshot()
})
```

```tsx
// Fixed: interacts the way a user does and asserts observable behavior
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

it('sends an invite and confirms the recipient email', async () => {
  const user = userEvent.setup()
  render(<InviteForm />)

  await user.type(screen.getByLabelText(/teammate email/i), 'alex@acme.test')
  await user.click(screen.getByRole('button', { name: /send invite/i }))

  expect(await screen.findByRole('status')).toHaveTextContent(/invite sent to alex@acme.test/i)
})
```

**Why snapshot tests age poorly:** A `toMatchSnapshot()` check breaks every time someone adjusts a Tailwind padding class or wraps an element in a `<div>`, training engineers to blindly run `vitest -u` to update snapshots without inspecting the diff. Meanwhile, snapshots say nothing about whether the submit button is actually enabled or whether the error banner appears on failure. Reserve snapshots for tiny, deterministic serialized outputs (like a generated configuration string), never whole component trees.

## Mocking the network cleanly with MSW + Zod

When testing components that fetch data (see [State management and data fetching](/blog/state-management-and-data-fetching)), avoid spying on `global.fetch` or mocking your own `apiClient.ts` module. Mocking internal modules skips serialization, headers, status-code handling, and URL construction—so a broken `JSON.stringify` or wrong path passes the test and breaks in production.

**Mock Service Worker (MSW)** intercepts outgoing HTTP requests at the network layer (using Node's request interceptors in Vitest, or a Service Worker in the browser). Your application runs its real `fetch`, real TanStack Query hooks, and real error handling untouched.

The main risk of any mock is **contract drift**: the backend renames `teamName` to `workspaceName`, your MSW handler still returns `teamName`, and every frontend test stays green while production crashes. Solve this by sharing a **Zod** schema between your API layer and your MSW handlers, and calling `.parse()` inside every mock factory:

```ts
// shared/api-schemas.ts
import { z } from 'zod'

export const ProjectSchema = z.object({
  id: z.string().uuid(),
  workspaceName: z.string().min(1),
  status: z.enum(['active', 'archived']),
})

export type Project = z.infer<typeof ProjectSchema>
```

```ts
// test/msw/handlers.ts
import { http, HttpResponse } from 'msw'
import { ProjectSchema } from '../../shared/api-schemas'

export const handlers = [
  http.get('/api/projects', () => {
    const payload = ProjectSchema.array().parse([
      { id: '550e8400-e29b-41d4-a716-446655440000', workspaceName: 'Core', status: 'active' },
    ])
    return HttpResponse.json(payload)
  }),
]
```

If the API contract changes in `ProjectSchema`, `ProjectSchema.array().parse(...)` immediately fails the test suite until both the mock and the component are updated.

## Keeping Playwright E2E fast and flake-free

Playwright excels at testing things `jsdom` cannot simulate: real CSS layout, cross-page navigation, cookies, authentication redirects, file uploads, and server-side rendering. Where teams go wrong is writing 80 Playwright specs to test every form validation message and empty state—turning CI into a slow, flaky bottleneck.

Keep E2E focused on **5 to 15 critical user journeys** and follow three anti-flake rules:

1. **Never use `waitForTimeout(2000)`.** Hard-coded sleeps either waste time or flake under CI CPU load. Use Playwright's built-in auto-waiting locators (`await expect(page.getByRole('heading', { name: 'Billing' })).toBeVisible()`).
2. **Isolate test data per test.** Never depend on another test having created a record, and avoid sharing a single mutable user account across parallel workers. Seed a fresh tenant or user via an API helper before each spec.
3. **Assert on user-visible state and network completion.** When triggering a save, await both the expected UI confirmation and (when relevant) `page.waitForResponse` on the mutation endpoint so the test does not race ahead of the database write.

## Operational trade-offs

Every testing layer involves a cost-versus-confidence trade-off:

- **`jsdom` / `happy-dom` is not a real browser.** It does not compute CSS layout, `IntersectionObserver` geometry, or real focus rings. Never rely on component tests to prove a sticky header does not overlap a button—that belongs in Playwright.
- **Playwright Browser Component Testing vs. Vitest.** Running component tests in a real headless browser catches CSS and browser quirks, but boots slower than Vitest + `jsdom`. Most SaaS teams get the best speed-to-confidence ratio by running Vitest for unit/component tests and reserving Playwright for full-stack E2E journeys.
- **Coverage percentages are a floor, not a goal.** Chasing 100% line coverage encourages meaningless tests that assert getter return values. Measure whether every critical failure path (auth expiry, 500 error, empty state, concurrent edit) has a test that actually fails when you intentionally break the implementation.

## CI execution strategy

Structure your CI pipeline so developers get fast feedback first and expensive browser work runs only when needed:

```yaml
# .github/workflows/ci.yml (excerpt)
jobs:
  unit-and-component:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run typecheck && npm run lint
      - run: npx vitest run

  e2e:
    runs-on: ubuntu-latest
    needs: unit-and-component
    strategy:
      matrix:
        shard: [1, 2]
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test --shard=${{ matrix.shard }}/2
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-trace-${{ matrix.shard }}
          path: test-results/
```

Two details save hours of debugging in CI: **sharding** (`--shard=1/2`) keeps E2E wall-clock time flat as journeys grow, and **uploading Playwright traces on failure** (`trace: 'on-first-retry'`) lets engineers replay the exact DOM snapshot, network waterfall, and console errors locally instead of guessing why a headless run failed.

> [!PRINCIPLE] Core principle
> Test behavior at the lowest layer that still catches real bugs: pure logic in Vitest, UI states and error paths in Testing Library with schema-validated MSW mocks, and only critical end-to-end journeys in Playwright.
