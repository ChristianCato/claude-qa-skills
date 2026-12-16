---
name: qa-review
description: Run every Claude QA skill over a website, app, dashboard or tool in the right order, score each area out of 100 before and after fixing, and produce one combined report plus a shareable HTML report card. Covers the critical flows people use it for, whether the numbers are right, edge cases and broken states, data in and out, scheduled jobs and integrations, browsers and devices, and the test suite. Use when asked to test something, QA it, check it works, "make sure the numbers are right", get it ready to ship or hand over, or when the user types /qa-review.
---

# QA review

One command for "does it actually work, and is it right?". It finds the few things the app exists to do, walks each one end to end in a real browser, checks the calculations against answers worked out by hand, tries the awkward cases, and leaves tests behind so the same bugs can't come back unnoticed. It scores each area before and after, and writes a report card.

Be clear about what it proves. A review shows which flows worked and which numbers matched on a given commit, with the data it used. It doesn't prove there are no bugs. Never write "bug-free", "fully tested" or "100% accurate".

## How to run it

1. **Find the critical flows.** Read the README, the routes and pages, and any handover notes, then ask the owner if it isn't obvious: what are the three to seven things people use this for? Write each one as a journey with a visible outcome, such as "add a campaign and see it in the pacing table", "export the month to Excel", "the 7am job updates yesterday's spend". These drive everything else. Also write down every number the app shows that someone acts on.
2. **Get it running locally,** with test or seed data rather than production data. If it can't run locally, say so, review the code, and mark the live checks `manual`. With the owner's permission, use a staging deployment they name. Don't create, change or delete data in production.
3. **Score before changing anything.** Run the existing tests (`npm test`, `npx playwright test`) and record the result. Walk each critical flow once (`qa-flows`). Go through each area below and list the findings with file:line, severity and steps to reproduce. Score using section 1.
4. **Run the skills in this order,** fixing as you go. Earlier passes change what later ones see:
   1. `qa-flows`: the journeys work end to end
   2. `qa-numbers`: what's shown is right
   3. `qa-edge`: empty, huge, odd and broken cases
   4. `qa-data`: imports, exports, storage and sync
   5. `qa-jobs`: scheduled jobs, webhooks and third-party APIs (if any)
   6. `qa-browsers`: browsers, devices, locales and slow networks
   7. `qa-tests`: last, to turn every fix into a test and make sure the suite runs on its own
   After each fix, check `git diff --stat` shows only the lines you meant to change. Tools on Windows can quietly rewrite a whole file's line endings, which buries a three-line fix in a 20,000-line diff nobody can review. Keep the file's own line endings.
5. **Prove the fixes.** Walk every critical flow again. Re-run the worked examples and the full test suite. A fix isn't done until the flow or example that failed now passes, and a test would catch it breaking again.
6. **Score again** the same way.
7. **Write the report** in chat (format at the end), **and the HTML report card** (section 4).
8. **Save the scores to history** (section 5).

If the owner only wants a score, do steps 1 to 3 and 7 to 8, and fill only the `after` scores.

## What "safe fix" means here

Fix without asking:
- Bugs where the right behaviour is clear: a wrong calculation, a crash, a button that does nothing, a missing empty state, a double submit.
- New tests, test fixtures and seed data.

Ask first, and list under "Needs the owner":
- Anything where the right answer is a business rule you'd be guessing. Should pacing count today? Is VAT included? Does a month close on the last working day? Put the question, both readings and what the code does now in the report.
- Changes to stored data, migrations, or anything that touches production.
- Removing a feature or changing how a flow works for its users.

---

## 1. How each area is scored

Every area starts at 100. Each finding takes points off by severity:

| Severity | Points | What it means | Examples |
| --- | --- | --- | --- |
| **Blocker** | −15 | A critical flow fails, data is lost, or a wrong number is shown as fact to someone who acts on it | Save does nothing; the export drops rows; a budget total is wrong; an import silently overwrites edits |
| **Major** | −8 | Fails for a common case or a large group | Breaks in Safari; wrong at month end or over the clock change; crashes on an empty account; a job fails without anyone knowing |
| **Minor** | −3 | Fails in a rare case, or works but confuses | A very long name breaks the layout; an error message with no way forward; a number rounded inconsistently |
| **Polish** | −1 | A small detail | A console warning; a spinner that flashes; an inconsistent date format |

The floor is 0. Severity follows impact on the person using it, not effort to fix. The same issue gets the same severity every time. A score of 100 means you looked hard and found nothing, not that you didn't look.

**Overall** is the weighted average of the areas that apply:

| Area | Weight | Skill |
| --- | --- | --- |
| Critical flows | 20 | `qa-flows` |
| Numbers | 20 | `qa-numbers` |
| Edge cases | 15 | `qa-edge` |
| Data | 15 | `qa-data` |
| Jobs and integrations | 10 | `qa-jobs` |
| Browsers and devices | 10 | `qa-browsers` |
| Tests | 10 | `qa-tests` |

Weights are relative. An area that doesn't apply (for example, no jobs or integrations) is `null`, and the rest scale up to fill the gap. A page that shows no numbers anyone acts on can set Numbers to `null`.

## 2. What the overall score means

| Score | Verdict | Meaning |
| --- | --- | --- |
| 90–100 | **Ready to ship** | Every critical flow works and the numbers check out. What's left is rare. |
| 75–89 | **Nearly there** | Works for the main cases; some groups or situations would hit problems. |
| 60–74 | **Needs work** | Real bugs in normal use. Fine for a demo, not for people relying on it. |
| Below 60 | **Not ready** | A core job fails or the numbers can't be trusted. |

**Gates:**
- **Any blocker still open makes the verdict Not ready,** whatever the score.
- **Any major still open caps the verdict at Nearly there.**

The report card applies both gates on its own from the `left` list.

## 3. What to do next

List **the three fixes that would add the most points** (severity points × the area weight ÷ the sum of the weights that apply, rounded up), open blockers first. Business-rule questions waiting on the owner usually belong here.

## 4. The HTML report card

Copy [`report-template.html`](report-template.html) into the project as `.qa-review/report.html` and replace the JSON in `<script id="report-data">`, keeping the shape the template shows:

- Area keys are `flows`, `numbers`, `edge`, `data`, `jobs`, `browsers` and `tests`. Use `null` for an area that doesn't apply.
- `flows` lists each critical flow with `result`: `pass`, `fixed`, `fail` or `manual` (couldn't be walked, for example a job that runs at 7am against a live API).
- `checks` lists every check that ran from each skill's checklist, not only the failures, with `result` `pass`, `fixed`, `fail`, `manual` or `na`.
- `left` items carry a `severity`, which drives the gates.
- `metrics` holds the counts that tell the story: flows passing, worked examples matching, tests, console errors.

### Area drill-downs

Clicking an area card opens a plain-English breakdown of that score. It is built from `details`, one entry per area you scored, keyed by area. Fill it for every scored area, not just the ones with problems:

```json
"details": {
  "numbers": {
    "summary": "One or two plain sentences: what was wrong and what is true now.",
    "looked_at": ["Twelve worked examples from the payroll team, checked to the penny", "Hours across both clock changes"],
    "deductions": [
      { "severity": "blocker", "points": 15, "status": "fixed", "text": "Pay was rounded per shift in floating-point pounds, so totals drifted by a penny", "where": "src/pay.ts:18", "snippet": "total += shift.hours * rate  // 85.80000000000001" }
    ],
    "screenshot": "shots/numbers.png",
    "caption": "What the screenshot shows"
  }
}
```

- Write for someone who doesn't code. `looked_at` lists what you actually opened, ran or clicked, not what the skill could have checked.
- Each finding you scored is one deduction, with the same `severity` and `points` as section 1 and `status` `fixed` or `open`. The open points should add up to 100 minus the after score, and the fixed points to the gap from before; the card shows the sum and labels any shortfall as small items not listed, so a gap is visible.
- `snippet` is the real code at `where`, copied and trimmed to about eight lines, never paraphrased or invented. A `-`/`+` pair of lines works well for a before and after.
- `screenshot` is optional: a path relative to `report.html` for something visible, saved in `.qa-review/shots/`. Take it with the browser you tested in.
- The `?public` view hides every file path and, for open deductions, the text and snippet too, leaving only severity and points. `summary` and `looked_at` stay visible, so don't describe an open problem there in a way that helps someone use it.
- Use ids and counts in snippets and screenshots, never real customer names or data.

The template works out the overall score, the verdict and the gates. Open it in a browser before handing it over. `report.html?public` hides file paths, the URL and open items for sharing outside the team. Don't put real customer data in the report: use row counts and ids, not names.

## 5. History

Keep `.qa-review/history.json`: an array of `{ "date", "commit", "overall", "scores" }`, newest last. Pass earlier entries in as `history`, so the card shows the trend.

## 6. Alongside the other reviews

QA asks whether it works. [`ui-review`](https://github.com/ChristianCato/claude-ui-skills) asks whether it looks and reads like a person made it. [`sec-review`](https://github.com/ChristianCato/claude-security-skills) asks whether it's safe. If either is installed, mention it at the end, and don't score their areas here. The overlap points are:
- accessibility goes to `ui-accessibility`
- speed goes to `ui-speed`
- security bugs found while testing go to the `sec-` skill that owns them

---

## Report format in chat

```
## QA review: <project> at <commit>

**58 → 94 · Ready to ship** (52 at the last review on 20 November)
No blockers or major issues open.

### Critical flows
| Flow | Before | After |
| --- | --- | --- |
| Add a campaign and see it in pacing | broken (save silent on error) | works |
| Export the month to Excel | dates exported as text | works |

| Area | Before | After |
| --- | --- | --- |
| Critical flows | 55 | 100 |
| Numbers | 46 | 97 |
| ... | | |

### Fixed
Grouped by skill, one line each with file:line.

### Questions for the owner (business rules)
- Pacing: should today count as a spent day? The code counts it; the spreadsheet doesn't. Both shown in the report.

### Left as is (with reason)
- ...

### Next three fixes
1. +1 · Jobs · Alert when the import brings in zero rows
2. ...

Report card: .qa-review/report.html (shareable view: report.html?public)
This review covers the flows and data listed at <commit>. It doesn't prove there are no other bugs.
```
