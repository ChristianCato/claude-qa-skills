---
name: qa-tests
description: Give a website, app or tool built with Claude the small set of automated tests that actually protect it, and make them run on their own. Covers what to test first (calculations with worked examples, the critical flows, every bug that was fixed), choosing a runner (node:test, Vitest, Playwright), test data and fakes for external APIs, keeping tests fast and not flaky, running them in GitHub Actions on every pull request, and what not to bother testing. Use when asked to add tests, when an app has none, when tests are flaky or ignored, after fixing bugs, or as part of qa-review.
---

# Tests

Tests aren't there to hit a coverage number. They're there so that next week's change, made by Claude, can't quietly break this week's fix without someone finding out. A dozen good tests, covering the money, the critical flows and the bugs already fixed once, beat hundreds that check whether a button has a class.

Facts below were checked against Node.js, Vitest, Playwright and GitHub documentation in December 2026.

## How to use this skill

1. **See what exists:** `package.json` scripts, `tests/`, `*.test.*` and `*.spec.*` files, and CI workflows in `.github/workflows/`. Run them. Record how many tests there are, how many pass, how long they take, and whether CI runs them.
2. **Write the tests that matter most, in this order** (section 1).
3. **Make them run on their own** in CI (section 4).
4. Report what's covered, what isn't, and why.

---

## 1. What to test first

1. **Every bug fixed in this review,** and every one fixed in future. Each fix comes with a test that fails without it. That's the rule that makes the rest of the review stick.
2. **Calculations,** using the worked examples from `qa-numbers` as test cases. These tests are cheap, fast and catch the costliest bugs. Pull the maths out of components into plain functions so it can be tested without a browser.
3. **The critical flows** as Playwright smoke tests (`qa-flows`, section 4).
4. **Data in and out:** the nasty import file and the export round trip from `qa-data`, kept as fixtures.
5. **Jobs:** each job run against a fake API, including the empty response and the error case (`qa-jobs`).

Skip, at least for now:
- tests that repeat the framework (does React render a div)
- snapshot tests of whole pages, which break on every change and get updated without being read
- tests of code that's about to be deleted

## 2. Choosing a runner

Use what the project already has. If there's nothing:

| Testing | Use |
| --- | --- |
| Plain functions in a Node project | [`node:test`](https://nodejs.org/api/test.html), built in, no install |
| A Vite project, or functions that import browser code | [Vitest](https://vitest.dev/guide/) |
| Whole flows in a browser | [Playwright](https://playwright.dev/docs/intro) |

```js
// src/pacing.test.js: run with node --test
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { projectedSpend } from './pacing.js';

const cases = [ // worked out by hand in qa-numbers; keep the working in the name
  ['mid-month, today counts: 1000 / 16 days × 31', { spent: 1000, day: 16, days: 31 }, 1937.5],
  ['first day', { spent: 40, day: 1, days: 30 }, 1200],
  ['no spend yet', { spent: 0, day: 5, days: 31 }, 0],
];
for (const [name, input, want] of cases) test(name, () => assert.equal(projectedSpend(input), want));
```

Add one `npm test` script that runs the fast tests, and a separate `test:e2e` for the browser ones.

## 3. Tests people trust

- **Fast:** unit tests in seconds, the smoke suite in under a couple of minutes. Slow tests stop being run.
- **Independent:** each test makes its own data and doesn't rely on order. Reset the test database (or a seeded local Supabase) between runs.
- **No real outside world:** fake external APIs with a local stub server, `page.route` in Playwright ([mocking](https://playwright.dev/docs/mock)), or an env var such as `API_BASE_URL` pointing at a fake. Never call production, paid APIs or real email in tests.
- **A fixed clock** for anything date-based, so tests pass on 31 March and in December alike (`qa-jobs`, section 3).
- **Not flaky:** a test that fails sometimes gets ignored, and then so does a real failure. Fix the cause: a fixed sleep, shared data, a race, or a real external call. Playwright retries help in CI ([retries](https://playwright.dev/docs/test-retries)), but a test that only passes on retry still needs fixing. Note it in the report.
- **Readable names:** the test name says what should be true, for example "export keeps leading zeros on campaign ids".

## 4. Running on their own

- **On every pull request,** with GitHub Actions ([Node.js workflow](https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-nodejs)):
  ```yaml
  # .github/workflows/test.yml
  name: Tests
  on: [pull_request, workflow_dispatch]
  jobs:
    test:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-node@v4
          with: { node-version: 22, cache: npm }
        - run: npm ci
        - run: npm test
        - run: npx playwright install --with-deps chromium webkit
        - run: npm run test:e2e
  ```
- **Required to pass before merging** (branch protection) for anything shared. That's the owner's setting, so mark it `manual`.
- **Failures are visible:** upload the Playwright report as an artefact, so a failure can be understood without re-running locally.
- **No secrets in tests.** Use test keys and fakes, and mask anything generated.

## 5. What good looks like at the end

- Every fixed bug has a test.
- Every acted-on number has worked-example tests.
- Every critical flow has a smoke test.
- `npm test` passes on a fresh clone (`sec-ops`, section 4).
- CI runs it on every pull request.

Coverage percentage isn't scored. Say what isn't tested and why instead.

## Checklist for the report card

| Check | If it fails |
| --- | --- |
| Tests exist and `npm test` runs them | Major |
| Every bug fixed in this review has a test | Major |
| Calculations tested with worked examples | Major |
| Critical flows have smoke tests | Major |
| Import/export fixtures tested | Minor |
| Jobs tested against a fake API, including errors and empty responses | Minor |
| No test calls production, paid APIs or real email | Major |
| Date-based tests use a fixed clock | Minor |
| No flaky tests (or flaky ones listed with a cause) | Minor |
| Tests run in CI on every pull request | Major |
| Passing tests required before merge (owner confirms) | Minor |
| Test reports kept as CI artefacts | Polish |

---

## Review output format

```
## Tests review: <project>

### Before → after
- Tests: 4 → 19 (unit 0 → 12, e2e 4 → 7); all pass; 38 s
- CI: e2e only → unit and e2e on every pull request

### Added
- src/pacing.test.js: 8 worked examples, including the BST change and month end
- tests/e2e/smoke.spec.mjs: export flow in WebKit
- 3 regression tests for bugs fixed in this review (named after the bug)

### Not tested, and why
- Teams alert formatting: checked by hand; low risk, changes rarely
```
