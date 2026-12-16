---
name: qa-edge
description: Find and fix the edge cases and broken states in websites, apps and tools built with Claude. Covers empty, one, many and huge amounts of data, awkward input (long text, apostrophes, emoji, £ signs, pasted spreadsheet cells, leading and trailing spaces), double clicks and double submits, slow and dropped connections, errors from the server or a third party, expired sessions, two people editing the same thing, deleting something that's in use, and the loading, empty and error states for each screen. Use when asked to test edge cases, break something, harden an app, or as part of qa-review.
---

# Edge cases

Demos run on the happy path: five tidy rows, a fast connection, one user who clicks once. Real use isn't like that. People paste from Excel with trailing spaces, have 4,000 rows, click Save twice because nothing seemed to happen, lose signal in a lift, and edit the same record at the same time as a colleague. This skill tries those cases on purpose.

## How to use this skill

1. **Take the critical flows** from `qa-flows` and the screens that show data.
2. **For each, run through sections 1 to 6.** Use test data you can throw away. Use the browser's dev tools to throttle the network and block requests, or Playwright's `page.route` to fake failures.
3. **Write down what happens** for each case: fine, ugly, broken or data lost.
4. Fix, add a test for anything that lost data or crashed, and report.

---

## 1. How much data

- **None:** a new account, an empty filter result, a client with no campaigns. Every list and chart needs an empty state that says what's missing and how to add it. A blank screen or a crash on empty: **major**, because it's the first thing a new user sees.
- **One:** one row, one day of data, one point on a chart. Charts with a single point, and averages over one item, often break.
- **Many:** 1,000 to 10,000 rows. Is it still usable? Is there pagination or virtualisation? Supabase returns at most 1,000 rows per request by default, so a query that doesn't page through silently shows the first 1,000. That's a **blocker** if totals depend on it.
- **Huge single values:** a 300-character name, a £10,000,000 budget, a 50 MB upload, a note with 20 paragraphs.

## 2. Awkward input

Try these in every text field that matters:

```
O'Brien                     apostrophes (breaks hand-built SQL and some search)
  Leading and trailing  	 spaces and a tab
Zoë, Łukasz, 李             accents and non-Latin scripts
£1,250.50  1250.5  1,250    money in the forms people actually type
=SUM(A1:A9)                 formula text (danger when exported to CSV, see qa-data)
<b>bold</b>                 markup should show as text (security: sec-input)
🙂                          emoji (length limits count it differently)
(pasted from Excel)         trailing newline, non-breaking spaces, smart quotes
```

- **Trim and normalise** where it makes sense (emails, names, IDs), and do it in one place. A search for "Acme" that misses "Acme " is a **minor** finding. A duplicate client created because of a trailing space is **major**.
- **Numbers typed the way people type them:** "£1,250", "1250.50", "1,250". Accept them, or reject them clearly. Never silently store 1.25 or NaN.
- **Dates typed by hand:** the UK format (16/12/2026), and an impossible date (31/02/2026).
- **Required fields** are enforced on the server too, not only by the form.

## 3. Clicking and timing

- **Double submit:** click Save twice quickly, press Enter twice, or retry after a slow response. Disable the button while saving and make the server tolerate repeats (a unique constraint or an idempotency key). Duplicate records from a double click: **major**.
- **Navigating away mid-save,** or closing the tab with unsaved changes. Warn before losing typed work if the form is long.
- **Fast typing in search or filters:** results for an older query must not overwrite newer ones (race conditions). Debounce, and ignore stale responses.
- **Leaving it open for hours:** expired sessions, stale data. Does the next action fail clearly and recover, or fail silently?

## 4. Slow and broken connections

Use dev tools to throttle to "Slow 3G", go offline, or block a single request:

- **Every action has a loading state,** and every screen that loads data shows something while it waits.
- **Failures say what happened and offer a way forward:** a retry, or keep the typed data. A failed save that looks like it succeeded is a **blocker** (see `qa-flows`). A failed save that loses what was typed is **major**.
- **A third party is down:** a data feed, Stripe, an email provider or the AI model. The rest of the app keeps working, and the affected feature says so.
- **Timeouts:** a request that hangs for 60 seconds is worse than one that fails at 10. Set timeouts on outbound calls (`sec-abuse`, section 4).

## 5. More than one person

- **Two people edit the same record:** the last save silently wins, and the first person's change disappears. For anything that matters, detect it: compare an `updated_at` or version number on save and tell the second person. Silent overwrites of shared data: **major**.
- **One person deletes what another is using:** a client deleted while someone has its page open, or a campaign deleted that a report references. Does the other screen cope?
- **Deleting with dependants:** deleting a client with campaigns. Is it blocked, cascaded, or orphaned? Is there a confirm step and an undo or recycle bin for anything hard to recreate?

## 6. States every screen needs

For each main screen, check all five:

| State | What good looks like |
| --- | --- |
| Loading | Skeleton or spinner that appears quickly and doesn't jump the layout |
| Empty | Says what's missing and offers the next step |
| Error | Plain words, what to do, a retry; details in the console or log, not on screen |
| Partial | Some data failed (one platform's feed is down); the rest shows, with the gap marked |
| Too much | Pagination, a limit, or a message, not a frozen tab |

Missing error or empty states on a main screen: **minor** each, **major** if it hides a failure.

## Checklist for the report card

| Check | If it fails |
| --- | --- |
| Empty states on every list and chart | Major |
| Works with one item and with thousands | Major |
| Queries page past the 1,000-row default where totals depend on it | Blocker |
| Long text and large values don't break layout or storage | Minor |
| Input trimmed and normalised; no duplicates from spaces or case | Major |
| Money and dates typed the usual UK ways are accepted or clearly refused | Major |
| Double submit creates one record | Major |
| Stale search responses don't overwrite newer ones | Minor |
| Failed saves keep typed data and offer a retry | Major |
| Third-party outage doesn't take down the rest | Major |
| Concurrent edits don't silently overwrite | Major |
| Deletes with dependants are confirmed and handled | Major |
| Loading, empty, error and partial states on main screens | Minor |

---

## Review output format

```
## Edge cases review: <project>

### Tried
| Case | Screen | Result |
| --- | --- | --- |
| New client, no campaigns | Project page | crashed: reduce of empty array (Project.jsx:212) → fixed |
| Double-click Save | Add campaign | 2 rows → fixed (button disabled, unique constraint) |
| Offline during save | Add campaign | lost typed data → fixed (kept, with retry) |
| 1,400 campaigns | Overview | totals stopped at 1,000 rows → fixed (paged) |

### Left as is
- Concurrent edits: last save wins. Low risk with 4 users; added updated_at check to the backlog
```
