---
name: qa-jobs
description: Test the parts of a website or app built with Claude that run without anyone watching: scheduled jobs and cron, data feeds and syncs from third-party APIs, webhooks in and out, emails, Teams or Slack alerts. Covers running them by hand against test data, safe re-runs (idempotency), partial failures, API errors, rate limits, pagination and schema changes, time zones on schedules, timeouts, and making sure someone finds out when a job fails or quietly does nothing. Use when an app has cron jobs, imports, syncs, webhooks or automated messages, when a feed or alert stopped working, or as part of qa-review.
---

# Jobs and integrations

The job that runs at 7am is the part of the app nobody sees working. When it fails, the screen just shows yesterday's numbers, or last week's, and people go on acting on them. Background jobs fail in quiet ways: an API changes a field name, a token expires, the job times out halfway, it runs twice, or it succeeds and imports nothing. The question for every job is: **if this stopped working tonight, how would anyone know?**

Facts below were checked against Vercel, Playwright and MDN documentation in December 2026.

## How to use this skill

1. **List everything that runs on its own:**
   - cron entries (`vercel.json` `crons`, Supabase `pg_cron`, GitHub Actions schedules)
   - webhooks the app receives or sends
   - syncs with third-party APIs
   - emails and chat alerts

   For each one, record what triggers it, what it reads, what it writes, and who notices if it fails.
2. **Run each one by hand against test data,** with the third-party API faked or pointed at a test account. Many projects have a test server or a `*_BASE` env var for exactly this. Never trigger production jobs that send messages or change live data without the owner's say-so.
3. **Break it on purpose** (section 2), and see what happens.
4. Fix, add tests, and report.

---

## 1. Running it twice is safe

- **Idempotent writes:** a job that runs twice, or retries after a timeout, gives the same result as running once. Upsert on a natural key (campaign id plus day) rather than inserting. Track processed webhook event ids. A job that doubles data when re-run: **blocker**.
- **Overlapping runs:** if a run takes longer than the gap between runs, or someone clicks "refresh" during the cron, the two runs mustn't corrupt each other.
- **Re-running a past period** (backfill) is possible and doesn't disturb the present.

## 2. Ways it fails

Try each one with a fake API (a local test server, `page.route` in Playwright, or a stub):

- **The API returns an error:** 500, 401 (expired key) or 429 (rate limited). The job records the failure, doesn't overwrite good data with nothing, and retries sensibly or stops.
- **The API returns nothing:** an empty list where there's usually data. Is "zero rows" treated as a success? Often it shouldn't be. Writing zeros over yesterday's real figures: **blocker**.
- **The API changes shape:** a renamed or missing field, or a number arriving as a string. Validate the response (a schema, or at least the fields you use) and fail loudly. Silently storing `undefined` or `NaN`: **major**.
- **Pagination:** more results than one page. Does the job fetch them all? Missing pages mean totals quietly shrink: **major**.
- **Partial failure:** one client or connector out of five fails. The other four still update, and the failure is recorded against the one that failed.
- **Timeout:** serverless functions have a maximum run time, so a job over many clients can be cut off halfway. Check the platform limit and the job's real duration, and split the work up if it's close. Set timeouts on outbound requests, for example `AbortSignal.timeout(10000)` with `fetch` ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static)).
- **Matching:** feeds matched by name break when someone renames a campaign. Prefer stable ids, and report rows that didn't match rather than dropping them.

## 3. Schedules and time

- **Cron schedules are UTC** on Vercel ([Vercel cron jobs](https://vercel.com/docs/cron-jobs)) and on most platforms. `0 6 * * *` is 06:00 UTC: 06:00 in winter and 07:00 in summer in the UK. Make sure that's what the owner expects, and that "yesterday" inside the job is calculated in the right time zone (`qa-numbers`, section 3).
- **Delays in the source data:** ad platforms and other APIs often revise recent days. Does the job re-pull the last few days, or freeze the first figure it saw?
- **Cron endpoints are protected** by a secret (`sec-deploy`, section 3). This skill checks the job works; that one checks strangers can't trigger it.
- **Test time-dependent code** with a fixed clock: Playwright's [clock](https://playwright.dev/docs/clock) for the browser, and an injectable `now` in server code. That way the month-end and clock-change cases can be tested on any day.

## 4. Someone finds out

- **Every run is recorded** with time, outcome, rows changed and errors, in a `job_runs` table or the platform's logs. No record of runs: **major**.
- **Failures alert someone** by email, Teams or Slack, and so do suspicious successes: zero rows, a big drop, or no run at all when one was expected. A job that can fail silently: **major**.
- **The app shows freshness:** "Spend updated 07:02 today", and a warning when data is older than expected. Numbers without a freshness label, when they come from a feed: **minor**.
- **Alerts don't cry wolf:** deduplicate them, so a broken job doesn't send 200 messages, and don't alert on things nobody needs to act on.

## 5. Outgoing messages

- **Emails and chat alerts render properly:** names, money and dates are formatted (`qa-numbers`), links point at production rather than localhost, and nothing reads "undefined".
- **They go to the right people,** and test runs can't message real recipients. Use an env var that points test runs at a sandbox.
- **Email deliverability:** `sec-resilience`, section 7.

## 6. Webhooks received

- **Verified, idempotent, fast:** `sec-payments`, section 2, covers the pattern for Stripe, and it applies to any provider.
- **Replay a real event** from the provider's dashboard or CLI against the local app, and check the result.

## Checklist for the report card

| Check | If it fails |
| --- | --- |
| Each job runs by hand against test data | Major |
| Re-running a job doesn't duplicate or corrupt data | Blocker |
| Overlapping runs are safe | Major |
| API errors don't overwrite good data | Blocker |
| Empty responses aren't stored as real zeros | Blocker |
| Responses validated; shape changes fail loudly | Major |
| All pages of results fetched | Major |
| One failing source doesn't stop the rest | Major |
| Jobs finish well within the platform time limit | Major |
| Outbound requests have timeouts | Minor |
| Schedules are right in UK time across BST | Major |
| Recent days re-pulled where the source revises them | Minor |
| Every run recorded | Major |
| Failures and suspicious results alert someone | Major |
| Data freshness shown next to feed figures | Minor |
| Test runs can't message real people or change live data | Major |

---

## Review output format

```
## Jobs review: <project>

### What runs on its own
| Job | Trigger | Writes | Who notices a failure |
| --- | --- | --- | --- |
| sync-spend | cron 06:00 UTC + button | campaigns.spent, spend_history | Teams alert on critical flags; job_runs |

### Broke it on purpose (fake ad platform API)
| Case | Before | After |
| --- | --- | --- |
| API 500 for one platform | other connectors updated, error logged | same (pass) |
| Empty list for another platform | spend set to 0 for 14 campaigns | fixed: empty treated as an error, nothing written |
| Run twice | upsert, no duplicates | pass |

### Found
- [Blocker] Empty API response writes £0 over real spend (sync-spend.mjs:150)
- [Major] No alert when the 7am run doesn't happen at all
```
