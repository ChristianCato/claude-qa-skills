<img src="assets/mascot.svg" alt="The QA inspector: a tick box in a deerstalker with a magnifying glass" width="150" align="right">

# <img src="assets/logo.svg" alt="" width="40" align="top"> Claude QA skills

Things built with Claude rarely crash. When they're wrong, they're quietly wrong:
- a total that's a penny out
- a forecast a day behind after the clocks change
- a form that says "Saved" when nothing was saved
- an import that doubles the data if you run it twice
- an export that opens in Excel with every number as text

You only find out when someone acts on it.

So these skills check that an app works and gives the right answers. Point Claude at a project and it:
- finds the few journeys the app exists for and walks each one in a real browser
- checks every number people act on against an answer worked out by hand
- tries the awkward cases
- leaves tests behind so the same bugs can't come back unnoticed

It scores each area out of 100 before and after, and writes a report card.

They're general. Dashboards, internal tools, landing pages, side projects: anything with flows and numbers. Where a rule depends on a source (Playwright, MDN, RFC 4180, GOV.UK), the skill links to it. The sources were checked in December 2026. You don't need to be a developer to use them.

**[See the skills and a sample report card →](https://christiancato.github.io/claude-qa-skills/)**

## The skills

| | Skill | What it checks |
| --- | --- | --- |
| **Start here** | [`qa-review`](skills/qa-review/SKILL.md) | Finds the critical flows, runs everything below in order, scores each area before and after, and writes a report card with the next three fixes |
| Works | [`qa-flows`](skills/qa-flows/SKILL.md) | The three to seven journeys the app exists for, walked end to end, checking the outcome is really saved and visible, and turned into Playwright smoke tests |
| Right | [`qa-numbers`](skills/qa-numbers/SKILL.md) | Worked examples for every number people act on: money in pence, rounding, averages of averages, divide-by-zero, time zones and the BST clock changes, totals that reconcile |
| Robust | [`qa-edge`](skills/qa-edge/SKILL.md) | Empty, one and thousands of rows; awkward input; double clicks; dropped connections; two people editing at once; loading, empty and error states |
| Intact | [`qa-data`](skills/qa-data/SKILL.md) | CSV and Excel in and out: encoding, leading zeros, UK dates, quoted commas, formula injection, round trips, duplicates and database constraints |
| Unattended | [`qa-jobs`](skills/qa-jobs/SKILL.md) | Cron jobs, feeds, webhooks and alerts: safe to re-run, failures that don't overwrite good data, empty responses, schedules in UK time, someone told when it breaks |
| Everywhere | [`qa-browsers`](skills/qa-browsers/SKILL.md) | Safari and iPhone, Firefox and Edge, phone keyboards, downloads, locales and time zones, ad blockers, company networks |
| Lasting | [`qa-tests`](skills/qa-tests/SKILL.md) | The dozen tests that protect it (every fixed bug, every calculation, every critical flow), fast, not flaky, and running in CI on every pull request |

## Day to day

You don't have to name the skills; Claude picks them when a request fits. Some of the jobs they cover:

| When | Ask Claude | Runs |
| --- | --- | --- |
| Before a tool or dashboard goes to a client | "Test this before I send it to the client." | `/qa-review` |
| A number someone acts on: budgets, pacing, pay, forecasts | "Check the pacing numbers against a worked example." | `qa-numbers` |
| Importing or exporting CSV or Excel | "Check the export opens in Excel with the same numbers and dates." | `qa-data` |
| A scheduled job, feed or API pull | "What happens if the 7am import fails, or runs twice?" | `qa-jobs` |
| Forms and saving | "Check nothing is lost if someone double-clicks Save or the Wi-Fi drops." | `qa-edge` |
| "It doesn't work on my iPhone" | "Check it in Safari on an iPhone." | `qa-browsers` |
| A bug has just been fixed | "Add a test so this can't come back." | `qa-tests` |
| Handing a tool over to someone else | `/qa-review`, and send them the report card | All of them |

## qa-review: one command, a score and a report card

<img src="assets/previews/report-card.png" alt="A QA review report card: overall score 94, Ready to ship, seven area scores before and after, and the critical flows with whether each works" width="100%">

`/qa-review` starts by asking what the app is for, and writes the answer down as journeys with an outcome you can check. Everything else hangs off those journeys. Then it runs the skills in order, fixing as it goes:
1. flows
2. numbers
3. edge cases
4. data
5. jobs
6. browsers
7. tests, last, so every fix becomes a test

Scoring works like the other review skills (`ui-review`, `sec-review`, `ppc-review`):
- A blocker costs 15 points and a polish detail costs 1.
- Flows and numbers carry the most weight.
- **Any blocker still open makes the verdict "Not ready", whatever the score.**
- **Any major still open caps it at "Nearly there".**

| Overall | Verdict |
| --- | --- |
| 90–100 | Ready to ship |
| 75–89 | Nearly there |
| 60–74 | Needs work |
| Below 60 | Not ready |

When a number depends on a business rule ("does today count?", "is the target before or after VAT?"), the review doesn't guess. It writes down both readings with a worked example of each and asks you. The report card also lists every check that ran, not just the failures, and says what wasn't covered. It never claims an app is bug-free.

## Tried on a real tool

It was tried on a real planning tool that already had 171 automated checks, including replays of plans sent to the client months ago. That made it a test of whether the review would invent problems.

It didn't. It found one real bug: a CSV upload split every line on commas, so a single quoted name containing a comma moved every figure after it one column to the left. Spend read as 0 and applications as the spend, with no warning. The same rows uploaded as a spreadsheet were fine. The review proved it with the app's own code, fixed it, and added a check that fails without the fix. It also noted that the 171 checks don't run on pull requests, only when someone remembers.

## Install

**As a plugin.** Run these inside Claude Code:

```
/plugin marketplace add ChristianCato/claude-qa-skills
/plugin install qa-skills@claude-qa-skills
```

**By hand.** Copy the folders into your personal skills folder so they work in every project:

```bash
git clone https://github.com/ChristianCato/claude-qa-skills
cp -r claude-qa-skills/skills/* ~/.claude/skills/
```

On Windows the folder is `%USERPROFILE%\.claude\skills`. Restart Claude Code afterwards so it picks them up.

## Use

You don't have to name the skills. Claude loads them when a request fits:

> Test this before I send it to the client

> Are the pacing numbers right?

> What happens if the import runs twice?

Or call one by name, like `/qa-numbers`. For the whole set, scored, use `/qa-review`.

## With the other reviews

QA asks whether it works. [claude-ui-skills](https://github.com/ChristianCato/claude-ui-skills) asks whether it looks and reads like a person made it. [claude-security-skills](https://github.com/ChristianCato/claude-security-skills) asks whether it's safe and would survive the laptop dying. Each review leaves the other two's areas alone and points to them.

## Make them yours

Each skill is one Markdown file. If your team has a house rule (say, every money column is `numeric`, or every import gets a preview step), add it to the matching `SKILL.md` and the next review follows it.

```
claude-qa-skills/
├── skills/
│   ├── qa-review/        SKILL.md, report-template.html
│   └── qa-*/             SKILL.md for each of the seven areas
├── index.html            the page at christiancato.github.io/claude-qa-skills
├── demos/                CSV, rounding and clock-change demos, one HTML file each
├── assets/               logo, mascot, previews and report card examples
└── .claude-plugin/       plugin and marketplace manifests
```

---

If a rule here is wrong or has made something worse for you, open an issue.

[Christian Cato](https://github.com/ChristianCato). MIT licence, so use it however you like.
