# Testing — Meadowside Clinic

How the site is verified. This document covers **how** we tested: environments, user-story walkthroughs, and the test matrix. What the site does and the headline validation summary live in [`README.md`](README.md); the automated scripts live in the sibling project-state repository (`twickenham-osteopath-project-state`) and run via `npm run qa:fast | qa:full | qa:links | qa:lighthouse | qa:w3c`.

---

## 1. Test Environments

| Layer | Setup |
| --- | --- |
| Automated browsers | Playwright **WebKit** (headless) + **Chromium**, both engines run for every check |
| Viewports | Core Bootstrap breakpoints: `1440x900` (desktop), `768x1024` (tablet `md`), `390x844` (phone), `320x568` (minimum mobile width) |
| Accessibility | `axe-core` WCAG 2.1 A/AA (both engines, static + interactive states) |
| Validation | W3C Nu HTML (`vnu 26.11.20`), W3C Jigsaw CSS (`profile=css3svg`, `warning=1`), `html-validate`, `Stylelint` |
| Link integrity | `linkinator` across all 9 HTML pages (`8` clinic pages + `showcase.html`; same-origin links, `#fragment` targets, CSS `url()`, no redirects) |
| Performance | `Lighthouse 13.6.0` (mobile + desktop presets) against a local HTTP preview of the exact `main` tree |
| Cross-device spot checks | Safari 18 (macOS 15), Chrome (macOS 15), iPhone-class 390x844, Windows High Contrast via `forced-colors: active` emulation |

---

## 2. User Story Walkthroughs

Each story was walked end-to-end in WebKit and Chromium at `1440x900` and `390x844`. Acceptance criteria are listed per page.

### US-1 — A nervous first-timer learns what to expect, then books

**Scenario:** A Twickenham resident has never seen an osteopath. They are anxious about what happens, what it costs, and whether they need a GP referral.

1. Land on **Home** — sunlit room photo, short introduction to Lydia, common reasons people visit, and the two appointment pathways side by side with duration **and fee** (`£200` / `£100`) linking directly to `#initial-consultation` and `#follow-up-session`.
2. Open **Treatments** — compare the sessions in the table (*Best for*, *Duration*, *Fee*, *Includes*, with GP referral, clothing, and card payment noted cleanly underneath), inspect both always-visible paced session breakdowns, and read the 5-item FAQ (including payment & 24-hour rescheduling) with more than one answer open at once.
3. Read the *How hands-on care feels* gentle methods section (*Soft tissue*, *Mobilisation*, *Everyday support*).
4. Open **Booking** — switch between *Initial Consultation · 90 mins* and *Follow-Up · 45 mins* using the `.nav-pills` bar to pick a Cal.com slot (or open either session link in a new tab), or fall back to *Send Booking Enquiry* / *Call*.

**Acceptance criteria**

- Home: both fees visible without scrolling to Treatments; both cards keyboard-reachable.
- Treatments: table row *Fee* reads `£200` / `£100`; FAQ accordion keeps earlier answers open; no content hidden behind a referral requirement.
- Booking: both `.nav-pills` session tabs switch cleanly and load Cal.com (`90min` / `45min`), fallback new-tab/contact actions are reachable, and phone number is tap-to-call.

### US-2 — A local resident checks how to get there and finds the phone number fast

**Scenario:** A St Margarets resident is driving a relative in. They need parking info and want to call ahead—without hunting through the site.

1. Open **Visiting** — read the address, open the Google Maps link, inspect the illustrated Twickenham Green SVG map, and click **Expand map** to view `#mapModal` (plus its standalone SVG link).
2. Switch to the *Car & Parking* tab and verify the always-visible *Ground-floor, step-free clinic* callout (`#accessibility`) directly below.
3. Locate the phone number: inline in the header on desktop, full row inside the drawer on mobile—tap/click to call.

**Acceptance criteria**

- Visiting: both travel tabs (*Rail & Bus* / *Car & Parking*) switch cleanly; `#accessibility` step-free block is visible on initial load; SVG map renders cleanly and opens/closes in `#mapModal` (`Esc` & backdrop); Google Maps link opens in a new context.
- Header: number visible without opening the menu at `≥ 992px`; drawer row fits at `320x568` without clipping; `tel:+442085550142` well-formed on all pages.

### US-3 — A returning patient sends an enquiry and gets a confirmation

**Scenario:** A patient is between follow-ups and wants to ask a question or rearrange.

1. Open **Contact** — fill Name, Email, Message (Phone optional; pick a preferred reply method).
2. Submit with a too-short message — the inline hint appears **only after** the field is interacted with, never on page load.
3. Submit a valid form — the **Thank You** page confirms receipt, lists next steps, and shows the fictional-practice educational disclosure.

**Acceptance criteria**

- Contact: no error hints visible before interaction; hints appear on blur (`:user-invalid`) in both engines; `maxlength` caps the message at 300 characters.
- Thank You: reachable via `method="get"` on static GitHub Pages; return CTAs and disclosure present.

---

## 3. Test Matrix

Desktop = `1440x900`, Mobile = `390x844` (tablet `768x1024` and minimum-width `320x568` also covered by the automated suite).

| # | Feature | Steps | Desktop | Mobile | Expected | Result |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Primary navigation | Click each nav link; check active state | ✅ | ✅ | All links resolve; active page shows hairline (desktop) / underline (drawer) | PASS (automated link + active-state checks) |
| 2 | Mobile drawer | Tap toggler; focus moves into drawer; Escape closes | — | ✅ | Drawer fits viewport, traps focus, closes on Escape/backdrop | PASS (offcanvas fit check, both engines) |
| 3 | Skip link | First `Tab` press | ✅ | ✅ | Link becomes visible at top-left; Enter jumps to `#main-content` | PASS (focus check) |
| 4 | Direct session anchors (Treatments) | Follow Home *Initial* / *Follow-Up* cards to `#initial-consultation` / `#follow-up-session` | ✅ | ✅ | Both sections visible immediately, clear sticky header, images decode cleanly | PASS (anchor clearance + image check) |
| 5 | Stay-open FAQ (Treatments) | Open two items simultaneously | ✅ | ✅ | Both stay open (no `data-bs-parent`) | PASS (FAQ check) |
| 6 | Travel tabs, step-free block & map (Visiting) | Switch *Rail & Bus* / *Car & Parking*; open/close `#mapModal`; confirm `#accessibility` is visible on load; inspect SVG | ✅ | ✅ | Tabs switch; `#mapModal` opens, passes axe, and closes on `Esc`; `#accessibility` always visible; map labels crisp | PASS (`qa:full`, both engines) |
| 7 | Session tabs & visit checklist (Booking) | Switch *Initial Consultation* / *Follow-Up* `.nav-pills`; toggle *Quick visit checklist* | ✅ | ✅ | Session tabs switch cleanly (`90min` / `45min` Cal.com iframes); `.collapse` expands/closes, `aria-expanded` tracks state | PASS (`qa:full`, both engines) |
| 8 | Form validation (Contact) | Leave fields empty / type 5 chars in message; blur | ✅ | ✅ | No hints on load; hints appear only via `:user-invalid` after interaction | PASS (`:user-invalid` check, both engines) |
| 9 | Enquiry flow (Contact → Thank You) | Submit valid form | ✅ | ✅ | `thank-you.html` shown with next steps + disclosure | PASS (GET action; live-site check) |
| 10 | Tap-to-call | Click/tap header + body `tel:` links | ✅ | ✅ | Dialer invoked on mobile; number never wraps mid-digit (`&nbsp;` joins) | PASS (link check + html-validate `tel-non-breaking`) |
| 11 | Branded 404 | Visit unknown URL on the live site | ✅ | ✅ | GitHub Pages serves `404.html` (home / book / contact CTAs + phone) | PASS (live-site check) |
| 12 | Focus rings | `Tab` through nav, buttons, form fields | ✅ | ✅ | 3px Dusty Rose outline, `≥ 3:1` against Porcelain/Mist/white | PASS (focus-visible check) |
| 13 | Windows High Contrast | Emulate `forced-colors: active` | ✅ | ✅ | Card/button/nav borders and focus outlines render in system colours | PASS (emulated media check) |
| 14 | Reduced motion | Emulate `prefers-reduced-motion: reduce` | ✅ | ✅ | No transforms/transitions; smooth scroll becomes `auto` | PASS (emulated media check) |
| 15 | Horizontal overflow | Measure at all 4 breakpoints (`1440`, `768`, `390`, `320`) | ✅ | ✅ | `scrollWidth == clientWidth` on every page | PASS (overflow check, both engines) |
| 16 | Anchor clearance | Load `treatments.html#follow-up-session`, `treatments.html#faq`, `visiting.html#accessibility` | ✅ | ✅ | Target section clears the sticky header (~23px gap, no occlusion) | PASS (clearance check) |
| 17 | axe-core WCAG 2.1 A/AA | Audit static + interactive states, both engines | ✅ | ✅ | 0 violations | PASS (`qa:full`) |
| 18 | Imagery | Inspect every `<img>` / SVG | ✅ | ✅ | No broken images, all `alt` present, no zero-sized SVGs, no `#0d6efd` default-blue leaks | PASS (asset checks, both engines) |

---

## 4. Automated Evidence (2026-12-03)

| Command (project-state repo) | Scope | Result |
| --- | --- | --- |
| `npm run qa:css` (Stylelint) | `assets/css/style.css` token/specificity/no-`!important` hygiene | `0` errors |
| `npm run qa:html` (html-validate) | All 9 HTML files (`8` clinic pages + `showcase.html`), offline | `0` errors |
| `npm run qa:links` (linkinator) | All 9 pages as crawl starts: same-origin links, `#fragment` targets, CSS `url()`, `redirects: "error"` | `36` OK, `0` broken |
| `npm run qa:fast` | Stylelint + html-validate + Chromium/`axe-core` quick pass | PASS |
| `npm run qa:full` | Stylelint + html-validate + `linkinator` + WebKit & Chromium Playwright/`axe-core` (4 breakpoints + interactive states incl. `#mapModal`) | PASS, `0` violations |
| `npm run qa:w3c` | W3C Nu HTML + Jigsaw CSS (live validators) | `0` errors / `0` warnings on Jigsaw CSS (`2026-12-03`) & across all 9 HTML pages on Nu HTML (`vnu 26.11.20` baseline; post-modal HTML re-verified with `html-validate` due to Nu rate-limiting) |
| `npm run qa:lighthouse` | Lighthouse `13.6.0`, milestone preset: `index.html` + `booking.html` × mobile + desktop (current `main` w/ Cal.com) | Mobile `95` / `99` Perf, `100` A11y/BP/SEO · Desktop `100/100/100/100` (see §5) |

Screenshots of every clinic page (desktop `1440x900`, mobile `390x844`) and the validator/Lighthouse reports are stored in [`docs/screenshots/`](docs/screenshots/).

---

## 5. Known Limitations & Deliberate Trade-offs

- **Lighthouse runs against a local static-server preview** (no cache headers, single machine) — `lighthouse_qa.mjs` serves the exact site tree and reuses Playwright's Chromium binary. GitHub Pages serves the same assets from a global CDN with long `max-age` values, so production Core Web Vitals should be at least as good. Mobile Performance scores `95–99` due to sub-second LCP/FCP timing variance under Lighthouse's 4× CPU throttling; desktop scores `100`.
- **`style.css` is intentionally not minified** (Lighthouse's `unminified-css` insight). Readable, commented code is a course requirement; the file is `748` lines / ~19.7 kB.
- **~90% of CDN Bootstrap CSS is unused** (Lighthouse's `unused-css-rules` insight). Inherent to the locked decision to ship unmodified Bootstrap 5.3.9 via CDN rather than a custom build.
- **Home session cards stack at `4:3` below `576px` (`col-12 col-sm-4`).** Keeping the photo full-width on narrow phones prevents cropping the consultation scenes into tall narrow strips, then switches to a compact side-by-side horizontal card from `576px` upward.
- **The booking calendars are third-party embeds** (`<iframe>`s from `cal.com`); their internals are outside axe/overflow/validator reach (automated QA excludes `iframe` internals from `axe-core` and blocks service workers in headless WebKit so third-party Next.js RSC frames settle cleanly). The page's own `.nav-pills` switcher, fallback links, checklist, and cards are fully covered.
- **The contact form uses `method="get"`** so it works on static GitHub Pages without a 405; field values therefore appear in the `thank-you.html` URL. This is covered by the educational disclosure on that page; a live handler is a planned production upgrade (see README).
