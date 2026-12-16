---
name: qa-numbers
description: Check that every number a website, dashboard, report or tool built with Claude shows is right. Builds worked examples by hand and compares them with the app, reconciles totals with their parts and with the source data, and checks money in pence or decimals rather than floating point, rounding done once and consistently, percentages and averages of averages, divide-by-zero, dates, month ends, time zones and the BST clock changes, currency and number formatting, and units. Use when an app calculates or displays figures people act on (budgets, spend, pay, prices, KPIs, pacing, forecasts), when asked whether the numbers are right, or as part of qa-review.
---

# Numbers

A wrong number shown as fact does more damage than a crash. A crash is obvious. A budget that's 4% out, a pacing figure a day behind or a total that doesn't match its rows gets acted on, and someone finds out later. AI-written calculations look plausible and run without errors, which is exactly why they need checking against answers worked out another way.

Facts below were checked against MDN, Microsoft and GOV.UK in December 2026.

## How to use this skill

1. **List every number someone acts on:** totals, KPIs, percentages, forecasts, pacing, prices, anything exported. For each one, find where it's calculated (file:line) and write down the formula in plain words.
2. **Build worked examples.** For each calculation, pick 3 to 6 cases and work out the answer independently: by hand, in a spreadsheet, or from a source the business already trusts (the platform's own report, last month's invoice). Include:
   - a normal case
   - zero
   - a month end
   - a case over a clock change if dates are involved
   - a case with rounding that matters
   Write them down before running the app, so the app can't steer the answer.
3. **Compare.** Run the app's code on the same inputs: call the function directly with node, or enter the data in the UI. Every mismatch is a finding until explained.
4. **Reconcile.** Totals equal the sum of their rows. Page figures equal the export. Figures equal the source system for the same period.
5. Fix, turn the worked examples into tests (`qa-tests`), and report. Where the right answer depends on a business rule, don't pick one. Ask the owner (section 7).

---

## 1. Money

- **Don't do money in floating point.** `0.1 + 0.2` is `0.30000000000000004` in JavaScript ([MDN Number.EPSILON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/EPSILON)). Sums of many prices drift by pennies. Store and add in integer pence (or use a decimal type, such as Postgres `numeric`), and convert to pounds only for display. Totals that are a penny out against a worked example: **major**, or a **blocker** for invoices and pay.
- **Round once, at the end,** with a stated rule (half up, or banker's rounding if the finance system uses it). Rounding each row and then summing gives a different total from summing then rounding. Pick one, match the system of record, and say which in the code.
- **Show what the number includes:** VAT or not, fees or not, net or gross. A label that's wrong is as bad as a wrong number.
- **Currency formatting** with `Intl.NumberFormat('en-GB', { style: 'currency', currency: 'GBP' })` ([MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat)), not string concatenation. It handles negatives (−£1,200.00), thousands separators and decimals.

## 2. Percentages, rates and averages

- **Divide-by-zero:** CPA with no conversions, conversion rate with no clicks, percentage change from zero. The app should show "–" or "n/a", not `Infinity`, `NaN` or `£0.00`. A `NaN` or `Infinity` on screen: **major**. A zero that should be "no data": **major**, because it's read as a real zero.
- **Averages of averages are usually wrong.** The CPA across three campaigns is total spend ÷ total conversions, not the mean of the three CPAs. Same for conversion rates and click-through rates. This is one of the most common dashboard errors: **major**.
- **Percentage points vs percent:** 4% to 6% is up 2 points, or 50%. Label which.
- **Percentages that should add to 100** (shares and splits) add to 100 after rounding, or the page says why they don't.

## 3. Dates and time

- **Work in one time zone on purpose.** For a UK business, that's usually `Europe/London`. Store timestamps in UTC and convert for display and for "which day did this happen". A job running at 06:00 UTC runs at 07:00 in summer. "Yesterday" computed in UTC at 00:30 BST is the wrong day.
- **The clock changes:** the last Sunday in March and the last Sunday in October in the UK ([GOV.UK](https://www.gov.uk/when-do-the-clocks-change)). On those days a day has 23 or 25 hours, so "hours between" and "days between" calculated from milliseconds go wrong by one. Test a case that crosses each change. Wrong by a day around a clock change: **major**.
- **Month ends and lengths:** 28, 29, 30 and 31 days, and leap years (2028 is the next one). "Add one month" from 31 January. Days elapsed and days remaining in a month, and whether today counts (section 7).
- **`new Date('2026-03-29')` is UTC midnight,** while `new Date(2026, 2, 29)` is local midnight. Mixing the two causes off-by-one-day bugs that only appear in the evening, or in summer.
- **Display dates in one unambiguous format** (16 Dec 2026, or 2026-12-16 in data). Never `12/11/2026`, which means different days in the UK and the US.

## 4. Totals and reconciliation

- **Totals equal the sum of the visible rows,** with the same filters applied. A total that ignores the filter (or a filter that ignores the total) is a **major** finding.
- **Page equals export equals source.** For one client and one month, the figure on screen, the figure in the exported file and the figure in the source system (ad platform, finance system, the original spreadsheet) agree, or the difference is explained (time zone, attribution window, data delay). Note the data's freshness ("updated 07:02") next to the number.
- **Counting rows, not distinct things:** joins that duplicate rows inflate counts and sums. Check counts against a simple `count(distinct id)`.
- **Missing data isn't zero.** A campaign with no feed data today shows "no data", not £0 spent.

## 5. Units and scale

- **Pennies vs pounds, thousands vs units, percent stored as 0.05 vs 5:** check at every boundary. Imports and APIs are where these change (`qa-data`).
- **Large numbers:** formatting, and whether the column is wide enough for £1,234,567.89.
- **Negative numbers:** refunds, credits and overspend show clearly and are counted in totals the right way.

## 6. Forecasts and pacing

- **State the method** in the UI or a tooltip: straight line from spend so far, last seven days, or the budget schedule.
- **Test the extremes:** the first day of a period (one data point), the last day, a paused day in the middle, and a budget changed mid-month.
- **Thresholds and colours** (on track, at risk, over) are tested exactly at the boundaries: 95% and 100%, and whether that's inclusive.

## 7. Business rules: ask, don't guess

Some numbers have no single right answer until the owner decides. Typical ones:
- Does today count as a spent day?
- Is a month a calendar month or the billing cycle?
- Is the target gross or net of VAT?
- Do paused days count?
- Which time zone defines "a day"?

When you find one:
- Write down the question, the readings, what the code does now, and a worked example under each reading.
- Put it under "Questions for the owner".
- Leave the code as it is, unless it's internally inconsistent: for example, the page and the export use different rules. Then make them agree and flag it.

## Checklist for the report card

| Check | If it fails |
| --- | --- |
| Every acted-on number matches its worked examples | Blocker |
| Money added in pence or decimals, not floats | Major (blocker for invoices or pay) |
| Rounding done once, with a stated rule | Minor |
| Divide-by-zero shows "–", not NaN, Infinity or 0 | Major |
| Rates across groups computed from totals, not averaged | Major |
| Dates in one time zone; correct across BST changes | Major |
| Month ends and leap years handled | Major |
| Totals match visible rows and filters | Major |
| Page, export and source agree (or difference explained) | Major |
| Missing data shown as missing, not zero | Major |
| Units consistent across imports and APIs | Major |
| Thresholds tested at their exact boundaries | Minor |
| Business-rule questions put to the owner | Minor |
| Worked examples kept as tests | Minor (scored in qa-tests) |

---

## Review output format

```
## Numbers review: <project>

### Calculations checked (6)
| Number | Where | Worked examples | Before | After |
| --- | --- | --- | --- | --- |
| Projected month-end spend | pacing.js:88 | 5 | 3 of 5 | 5 of 5 |
| Blended CPA | Overview.jsx:140 | 4 | 0 of 4 (averaged CPAs) | 4 of 4 |

### Found
- [Major] Blended CPA is the mean of campaign CPAs (Overview.jsx:140): £41.20 shown, £36.85 correct on the example
- [Major] Days elapsed counts UTC days; wrong between 00:00 and 01:00 in summer (pacing.js:22)

### Fixed
- CPA = sum(spend) / sum(conversions); "–" when there are no conversions
- Day boundaries computed in Europe/London

### Questions for the owner
- Should today count in days elapsed? Code: yes. Your sheet: no. On 16 Dec with £1,000 spent of £3,100: projects £1,937 vs £2,066.
```
