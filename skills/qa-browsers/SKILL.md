---
name: qa-browsers
description: Check that a website, app or tool built with Claude works in the browsers and on the devices people actually use, not just Chrome on the builder's laptop. Covers Safari and WebKit (including iPhone), Firefox, Edge, Windows and Mac differences, phone inputs (date pickers, number keyboards, file uploads from the camera), downloads and pop-ups, locale and time zone settings, browser zoom, dark mode, private browsing and blocked storage, ad and tracker blockers, print, and slow devices. Use when something works on one machine but not another, before launching to a wider audience, or as part of qa-review.
---

# Browsers and devices

"Works on my machine" usually means Chrome, on a fast laptop, in the builder's time zone, with no extensions. The people using it might be on an iPhone, in Safari, behind a company proxy, with an ad blocker, at 150% zoom. Layout on small screens is `ui-responsive`'s job. This skill is about things that **stop working**.

Facts below were checked against Playwright and MDN documentation in December 2026.

## How to use this skill

1. **Find out who uses it and on what.** Ask the owner, or check analytics if there are any. An internal tool used on company Windows laptops in Edge needs different checks from a public site that's 70% iPhone.
2. **Run the smoke tests** from `qa-flows` in Chromium, WebKit and Firefox. Playwright runs all three with one config ([emulation](https://playwright.dev/docs/emulation)):
   ```ts
   // playwright.config.ts
   projects: [
     { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
     { name: 'webkit',   use: { ...devices['Desktop Safari'] } },
     { name: 'firefox',  use: { ...devices['Desktop Firefox'] } },
     { name: 'iphone',   use: { ...devices['iPhone 15'] } },
   ],
   ```
   WebKit in Playwright is close to Safari, but it isn't Safari. Do one pass on a real iPhone for anything public, and mark it `manual` if you can't.
3. **Go through the sections below** for the critical flows.
4. Fix, add the browser projects to the test config, and report.

---

## 1. Safari and iPhone

The most common source of "it's broken for some people":

- **Date and time inputs:** `<input type="date">` looks and behaves differently. Check that a date can be picked, typed and cleared, and that the value the code reads is `yyyy-mm-dd`.
- **Date parsing:** `new Date('2026-12-16 10:00')` (with a space) returns Invalid Date in Safari. Use ISO strings with a `T`, or a date library. Invalid Date on a critical screen in Safari: **major**.
- **File downloads and pop-ups:** `window.open` after an `await` is blocked as a pop-up. Generated files (Excel, PDF) downloaded via a blob URL behave differently on iOS. Test the export flow on WebKit and an iPhone.
- **Storage:** Safari's private mode and its tracking prevention can block or clear `localStorage` and third-party cookies. The app should still load, and say so if sign-in needs cookies.
- **100vh, the address bar and the keyboard** belong to `ui-responsive`.

## 2. Phones in general

- **The right keyboard:** `type="email"`, `type="tel"`, and `inputmode="decimal"` for money. `type="number"` changes the value when the user scrolls over it, and drops leading zeros (`qa-data`).
- **File uploads from the camera** or the Photos app: HEIC images from iPhones, and large photos. Check type checks don't reject HEIC if photos are expected.
- **Hover-only controls** have no hover on touch (`ui-responsive`).
- **Slow devices:** a mid-range Android phone is several times slower than a laptop. Heavy charts or a 3,000-row table can freeze it. Test with CPU throttling in Chrome dev tools (4× or 6× slowdown).

## 3. Settings people have

- **Locale:** browsers set to English (US) format dates and numbers differently if the code uses `toLocaleString()` without a locale. Pass `'en-GB'` explicitly where the format matters (`qa-numbers`).
- **Time zone:** a colleague abroad, or a laptop set to UTC. Set the test browser's time zone (`timezoneId: 'America/New_York'` in Playwright) and check dates and "today" still make sense.
- **Zoom at 150% and 200%** and larger default text: nothing overlaps so badly it can't be used (`ui-accessibility` covers the full rules).
- **Dark mode:** if the app supports it, every screen is readable. If it doesn't, browser auto-darkening shouldn't make it unreadable.
- **Reduced motion** belongs to `ui-accessibility`.

## 4. Things in the way

- **Ad and tracker blockers** block requests whose URLs look like analytics or ads, and sometimes the app's own routes (`/ads/`, `/track`, `/analytics`). Test the critical flows with uBlock Origin installed. A critical flow broken by a blocker: **major**. Rename the route.
- **Company networks and proxies** can block WebSockets (Supabase Realtime), large uploads or some CDNs. If an internal tool's users are on a company network, test from there, or ask one of them.
- **Browser extensions** (password managers, Grammarly) inject markup into forms. Check that inputs still work with a password manager filling them in.
- **CDN scripts:** pages that load React, fonts or libraries from a public CDN break when that CDN is blocked or down. Bundle them where you can (`sec-dependencies`, section 6).

## 5. Old and odd

- **Supported browsers stated:** for example "last two versions of Chrome, Edge, Safari and Firefox". The build target matches (`browserslist` or Vite `build.target`).
- **Print:** if people print or save to PDF (reports, invoices), check the print preview. Hide navigation, avoid cutting tables in half, and keep colour that carries meaning.
- **JavaScript fails:** the page shows something useful rather than a blank white screen. At minimum, a `<noscript>` message.

## Checklist for the report card

| Check | If it fails |
| --- | --- |
| Critical flows pass in Chromium, WebKit and Firefox | Major |
| Checked on a real iPhone for public apps (or marked manual) | Minor |
| Date inputs and date parsing work in Safari | Major |
| Downloads and pop-ups work in Safari and on iOS | Major |
| App loads with storage blocked or in private mode | Minor |
| Right keyboards on phones; no number-input surprises | Minor |
| Usable on a throttled, mid-range phone | Minor |
| Dates and numbers formatted with an explicit locale | Major |
| Works for a user in another time zone | Minor |
| Critical flows work with an ad blocker | Major |
| Works on the users' network (WebSockets, CDNs) | Major |
| Supported browsers stated and matched by the build | Polish |
| Print layout works where people print | Minor |
| Something useful shows if JavaScript fails | Polish |

---

## Review output format

```
## Browsers review: <project>

### Matrix (smoke tests)
| Flow | Chromium | WebKit | Firefox | iPhone 15 |
| --- | --- | --- | --- | --- |
| Export month | pass | fail → fixed | pass | fail → fixed |

### Found
- [Major] Export opens a blank tab in WebKit: window.open after await (Invoices.jsx:2019)
- [Major] Dates use toLocaleDateString() with no locale; en-US browsers show 12/16/2026

### Fixed
- Download via an <a download> link created before the await
- All date formatting through fmtDate('en-GB')
```
