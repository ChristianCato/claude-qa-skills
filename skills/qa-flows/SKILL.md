---
name: qa-flows
description: Test the critical flows of a website, app, dashboard or tool built with Claude end to end, the way a person would use it. Finds the three to seven journeys the app exists for, walks each one in a real browser (Claude's browser tools or Playwright), checks the outcome is actually saved and visible rather than just that a success message appeared, watches the console and network for errors, and turns each flow into a short Playwright smoke test. Use when asked to test or click through an app, check it works, smoke test before a release or handover, or as part of qa-review.
---

# Critical flows

Most apps exist to do a handful of things. If those work, people forgive a lot, and if one of them doesn't, nothing else matters. Vibe-coded apps often pass a quick look and fail on the second step. For example: the form says "Saved" but the row never reaches the database, the export button works for one client and not another, or the page breaks when you refresh it.

Facts below were checked against Playwright documentation in December 2026.

## How to use this skill

1. **Name the flows.** Ask "what would someone be annoyed to find broken?" Write each as a journey: who, starting where, doing what, and the **outcome you can check**. Three to seven is right; more than ten means the list mixes flows with features.
   ```
   1. Team member signs in with the email link → sees the overview with every client
   2. Adds a campaign to a project → it appears in the table with the right pacing
   3. Edits a budget → the change survives a refresh and shows in the audit log
   4. Exports the month → the Excel file opens with every campaign and correct totals
   ```
2. **Get a clean starting point:** the app running locally against test or seed data, and a fresh browser profile (no saved state). Sign in with a test account.
3. **Walk each flow** in a real browser. Use Claude's browser tools if available, otherwise a Playwright script (section 4). Go through the rules in section 2 for every step.
4. **Write it down as you go:** each step, what you expected, what happened, and any console errors or failed requests. A flow is `pass` only if the outcome check passed.
5. Fix what breaks, walk it again, add a smoke test, and report.

---

## 1. What counts as "it worked"

- **Check the outcome, not the message.** After "Saved", reload the page and confirm the change is still there. Check the database or API if you can. A success toast followed by nothing stored is a **blocker**, because people trust it.
- **Check it from where someone else would see it:** the overview, the other user's screen, the export, the email. Many bugs only show up downstream.
- **Check the numbers in the outcome** against what you entered (and `qa-numbers` for anything calculated).

## 2. On every step

- **Console:** no errors (red) during the flow. An uncaught error during a critical flow: **major** even if the screen looks fine, because something else is probably broken.
- **Network:** no failed requests (4xx/5xx) you didn't expect. Watch for requests that fire twice.
- **Refresh mid-flow:** the page still works, and state that should persist does. Deep links (pasting a URL into a new tab) open the right screen. A single-page app returning 404 on refresh is a **major** finding; it usually needs a rewrite rule on the host.
- **Back button:** goes somewhere sensible, without resubmitting or losing work.
- **Signed out:** protected pages send you to sign in, then back to where you were.
- **Feedback:** every action shows that something is happening, and how it ended. A button that does nothing visible for two seconds gets clicked again (see `qa-edge` for double submits).

## 3. Flows people forget to walk

- **First use:** a brand-new account with no data. That's the first impression, and often the most broken screen.
- **Sign-in and sign-out,** including an expired session (leave it overnight, or delete the token), and what happens to unsaved work.
- **Edit and delete,** not just create. Then undo or restore if the app offers it.
- **The export, the email, the PDF:** the output that leaves the app is what other people judge it by.
- **The second user:** if the app is shared, do two people see each other's changes? Does a change by one overwrite the other's (`qa-edge`, section 5)?
- **The admin side:** settings, adding users, allowlists. They're used rarely, so they break quietly.

## 4. Turn each flow into a smoke test

A smoke test proves the flow still works after every change, in seconds. Use [Playwright](https://playwright.dev/docs/intro) with its own advice in mind ([best practices](https://playwright.dev/docs/best-practices)):

```ts
// tests/e2e/smoke.spec.ts
import { test, expect } from '@playwright/test';

test('add a campaign and see it in the table', async ({ page }) => {
  const errors: string[] = [];
  page.on('console', m => m.type() === 'error' && errors.push(m.text()));

  await page.goto('/');
  await page.getByRole('button', { name: 'Add campaign' }).click();
  await page.getByLabel('Name').fill('Smoke test campaign');
  await page.getByLabel('Budget').fill('1500');
  await page.getByRole('button', { name: 'Save' }).click();

  await page.reload();                                   // outcome, not the toast
  await expect(page.getByRole('row', { name: /Smoke test campaign/ })).toContainText('£1,500');
  expect(errors).toEqual([]);
});
```

- **Find elements the way people do:** by role, label and visible text (`getByRole`, `getByLabel`, `getByText`), not CSS classes, which change with every restyle.
- **Use web-first assertions** (`await expect(locator).toHaveText(...)`), which wait and retry, rather than fixed `waitForTimeout` sleeps that make tests slow and flaky ([assertions](https://playwright.dev/docs/test-assertions)).
- **Each test sets up its own data** and doesn't depend on another test having run first.
- **Run against a test database or a mocked API,** never production. If the app calls paid or external APIs, mock them (`page.route`) so tests are free and repeatable.
- Keep the smoke suite to the critical flows: fast enough to run on every change. `qa-tests` covers the rest of the suite and running it in CI.

## Checklist for the report card

| Check | If it fails |
| --- | --- |
| Every critical flow completes with the expected outcome | Blocker |
| Saved changes survive a reload | Blocker |
| Outcome visible where others see it (overview, export, other user) | Major |
| No console errors during critical flows | Major |
| No unexpected failed requests | Major |
| Refresh and deep links work | Major |
| Back button doesn't resubmit or lose work | Minor |
| Signed-out users are sent to sign in and back | Minor |
| First use with no data works | Major |
| Edit and delete work, not just create | Major |
| Every action shows progress and result | Minor |
| Each critical flow has a smoke test | Minor (scored in qa-tests) |

---

## Review output format

```
## Flows review: <project>

| # | Flow | Result | Notes |
| --- | --- | --- | --- |
| 1 | Sign in with email link | pass | |
| 2 | Add a campaign → appears in table | fixed | Save showed "Saved" on a 400; row never stored (CampaignForm.jsx:88) |
| 3 | Export the month | fixed | Dates exported as text strings (exportXlsx.js:21) |

### Found
- [Blocker] Save ignores the Supabase error and shows "Saved" (CampaignForm.jsx:88)
- [Major] Refreshing /client/acme gives a 404 on Vercel: no rewrite for the SPA

### Fixed
- Errors from save are shown with a retry; success only after the row returns
- vercel.json rewrite to index.html

### Smoke tests
- tests/e2e/smoke.spec.ts: 4 flows, 11 s
```
