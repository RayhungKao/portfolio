---
title: "Accessibility and semantic HTML: building usable interfaces by default"
date: 2027-01-01
summary: "Why semantic HTML beats ad-hoc ARIA attributes, how to fix clickable divs and modal focus traps, WCAG 2.2 AA contrast and motion defaults, and what axe-core in CI can and cannot catch."
series: web-frontend
order: 406
part: Ship it
draft: false
---

**What you'll learn:** why accessibility (a11y) is a core engineering property rather than a late polish pass, how semantic HTML out-performs manual ARIA attributes, concrete fixes for `<div onClick>` and modal focus trapping, WCAG 2.2 AA keyboard, contrast, and motion rules, and how to pair `axe-core` CI checks with manual verification.

Accessibility (**a11y**, a numeronym for the 11 letters between `a` and `y`) is often misunderstood as a niche compliance checklist for screen-reader users. In practice, accessible markup makes a Software-as-a-Service (SaaS) product faster for power users navigating by keyboard, readable on glossy phone screens in direct sunlight, easier to test with [Testing Library](/blog/frontend-testing-strategy), and compliant with legal standards such as the Americans with Disabilities Act (ADA) and the European Accessibility Act (EAA).

Most accessibility defects do not require exotic libraries to fix. They happen when teams rebuild native browser controls from scratch with `<div>` and `<span>` tags.

## Semantic HTML first—and the First Rule of ARIA

The browser already ships battle-tested keyboard handling, focus order, form submission, and assistive-technology semantics inside native Hypertext Markup Language (HTML) elements:

| Need | Use native HTML | What you get for free |
| --- | --- | --- |
| Trigger an action | `<button type="button">` | Focusable via `Tab`, activates on `Enter` and `Space`, announces role "button", supports `disabled` |
| Navigate to another URL | `<a href="/billing">` | Open in new tab (`Cmd/Ctrl+Click`), copy link, right-click menu, browser history |
| Page landmarks | `<header>`, `<nav>`, `<main>`, `<footer>` | Screen-reader landmark jumping and "Skip to main content" navigation |
| Form field name | `<label htmlFor="email">` + `<input id="email">` | Clicking the label focuses the input; screen readers announce the field name and error description |
| Modal dialog | `<dialog>` via `showModal()` | Native top layer, Escape-to-close, inert background content, and automatic focus restoration |

**Accessible Rich Internet Applications (ARIA)** attributes (`role`, `aria-expanded`, `aria-controls`, `aria-live`) exist to fill gaps where native HTML has no equivalent—such as a combobox, a custom tree view, or a toast announcement.

This is why the W3C's **First Rule of ARIA** states: *if you can use a native HTML element with the semantics and behavior you need, do so instead of re-purposing a generic element and adding ARIA.* Bad ARIA is worse than no ARIA because ARIA only changes what assistive technology *announces*—it adds zero keyboard behavior. A `<div role="button">` without `tabIndex={0}` and `onKeyDown` handlers for `Enter` and `Space` promises a button to a screen-reader user and then refuses to work.

## Fixing `<div onClick>` and modal focus traps

Two anti-patterns account for a huge share of real-world keyboard blockers in React applications.

First, clickable `<div>` elements instead of `<button>`:

```tsx
// Bad: unreachable by Tab, ignores Enter/Space, invisible to assistive tech
<div className="icon-btn" onClick={handleArchive}>
  <TrashIcon />
</div>
```

```tsx
// Fixed: native button with an accessible name for icon-only controls
<button type="button" className="icon-btn" onClick={handleArchive} aria-label="Archive project">
  <TrashIcon aria-hidden="true" />
</button>
```

Notice two details: `type="button"` prevents accidental form submission when the button sits inside a `<form>`, and `aria-hidden="true"` hides the decorative Scalable Vector Graphics (SVG) icon while `aria-label` gives screen readers and automated tests a clear name.

Second, custom modals that let focus escape behind the backdrop and lose the user's place when closed:

```tsx
// Bad: backdrop is just a div; Tab walks behind the modal, Escape does nothing
export function ConfirmModal({ open, onClose }: { open: boolean; onClose: () => void }) {
  if (!open) return null
  return (
    <div className="backdrop">
      <div className="modal">
        <h2>Delete API key?</h2>
        <button onClick={onClose}>Cancel</button>
      </div>
    </div>
  )
}
```

```tsx
// Fixed: native <dialog> handles top-layer focus trapping, Escape, and focus return
import { useEffect, useRef } from 'react'

export function ConfirmModal({ open, onClose }: { open: boolean; onClose: () => void }) {
  const dialogRef = useRef<HTMLDialogElement>(null)

  useEffect(() => {
    const dialog = dialogRef.current
    if (!dialog) return
    if (open && !dialog.open) dialog.showModal()
    if (!open && dialog.open) dialog.close()
  }, [open])

  return (
    <dialog ref={dialogRef} aria-labelledby="confirm-title" onClose={onClose}>
      <h2 id="confirm-title">Delete API key?</h2>
      <p>Active services using this key will immediately receive 401 errors.</p>
      <button type="button" onClick={onClose}>Cancel</button>
    </dialog>
  )
}
```

When you cannot use `<dialog>` (for instance, in a design system with custom portal animations), use a maintained accessible primitive such as Radix UI, React Aria, or Headless UI so `aria-modal="true"`, focus trapping, `Escape` dismissal, and returning focus to the trigger button on close are handled consistently.

## Keyboard focus, WCAG 2.2 AA contrast, and motion

Good semantics must be paired with three visual and interaction defaults grounded in the **Web Content Accessibility Guidelines (WCAG) 2.2 Level AA**:

1. **Never remove focus outlines without replacing them.** Writing `outline: none` in CSS breaks keyboard navigation completely. Use `:focus-visible` so mouse clicks stay clean while keyboard `Tab` users always see a crisp, high-contrast focus ring:

```css
button:focus-visible,
a:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

2. **Meet WCAG 2.2 AA contrast ratios.** Normal body text requires at least a **4.5:1** contrast ratio against its background; large text (≥ 18 pt or ≥ 14 pt bold) and User Interface (UI) components (input borders, focus rings, icon buttons, chart bars) require at least **3:1**. Subtle light-gray placeholder text (`#9ca3af` on `#ffffff` is only ~2.5:1) is one of the most common contrast failures in modern SaaS designs.
3. **Respect `prefers-reduced-motion`.** Users with vestibular disorders can experience nausea from parallax scrolling, bouncy modals, or large slide transitions. Gate non-essential animations behind the media query:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

## Operational trade-offs

Building accessible interfaces involves real design and engineering trade-offs:

- **Native elements vs. custom widgets.** Native `<select>` and `<input type="date">` give rock-solid mobile and screen-reader behavior for zero bundle cost, but offer limited CSS styling. Reach for an accessible headless library only when the product truly needs searchable multi-selects or custom popovers—never hand-roll ARIA keyboard matrices from scratch.
- **Strict WCAG AA palettes vs. brand colors.** Many pastel brand accents fail 4.5:1 with white text. Rather than abandoning brand identity, reserve bright accents for decorative borders or large badges, and use a darker shade from the same hue ramp for interactive button fills and links.
- **Automated gating vs. rollout speed.** Turning on strict `axe-core` failures across a legacy app can block unrelated pull requests. Start by enforcing zero new violations on new components and critical flows, then burn down existing pages incrementally.

## Automated CI checks (`axe-core`) and what automation misses

You can catch roughly **30% to 50%** of accessibility issues automatically in Continuous Integration (CI)—missing alt text, duplicate IDs, invalid ARIA roles, unlabeled inputs, and color contrast failures—by running **`axe-core`** inside both Vitest (`vitest-axe`) and Playwright (`@axe-core/playwright`):

```ts
// Playwright E2E accessibility check
import AxeBuilder from '@axe-core/playwright'
import { expect, test } from '@playwright/test'

test('billing page has no WCAG 2.2 AA violations', async ({ page }) => {
  await page.goto('/billing')
  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag21aa', 'wcag22aa'])
    .analyze()

  expect(results.violations).toEqual([])
})
```

However, **a green `axe-core` run does not prove a page is accessible.** Automation cannot judge whether `alt="image1.png"` is actually helpful, whether keyboard `Tab` order matches visual reading order, whether focus moves cleanly into and back out of a drawer, or whether a dynamic toast is announced clearly by VoiceOver or NVDA.

Before shipping any new interactive component, run a two-minute manual check: unplug the mouse, navigate the entire flow using only `Tab`, `Shift+Tab`, `Enter`, `Space`, and `Escape`, and verify one pass with a screen reader (macOS VoiceOver or Windows NVDA).

> [!PRINCIPLE] Core principle
> Start with semantic HTML so the browser handles keyboard interaction and assistive-technology roles for you, reach for ARIA only when native elements fall short, enforce `axe-core` in CI, and verify every new interactive flow with a real keyboard.
