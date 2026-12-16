---
name: qa-data
description: Check that data going into and out of a website, app or tool built with Claude survives the trip intact. Covers CSV and Excel imports and exports (encoding, leading zeros, dates as numbers, the Excel 1900 date system, formula injection, delimiters), round trips, duplicates and matching rules, database constraints, nulls versus empty strings, migrations, data that only lives in the browser, and backups of anything people type in. Use when an app imports, exports, syncs or stores data people rely on, when numbers or text come out mangled, or as part of qa-review.
---

# Data

Data breaks at the edges of an app: on the way in from a spreadsheet, and on the way out to one. A postcode loses its leading zero, a date becomes 45291, "1-2" becomes 1 February, a £ turns into "Â£", or the export opens with every number as text. And a duplicate quietly doubles a total. None of these throw an error, so nobody notices until someone checks the figures.

Facts below were checked against RFC 4180, Microsoft and OWASP documentation in December 2026.

## How to use this skill

1. **List every way data enters and leaves:** imports (CSV, Excel, paste), API feeds and syncs (`qa-jobs`), forms, exports (CSV, Excel, PDF), emails and reports.
2. **Make a nasty test file** for each import, and push it through (section 1).
3. **Round-trip test:** export, re-import (or open in Excel and compare), and check nothing changed.
4. **Read the schema** for constraints, types and defaults (section 3).
5. Fix, keep the test files as fixtures for `qa-tests`, and report.

---

## 1. Imports

Build a test file with these rows:

```
id,name,postcode,start,budget,notes
007,O'Brien & Sons,01234,01/02/2026,"1,250.50","line one
line two"
008,Zoë Łukasz,SW1A 1AA,2026-02-01,1250.5,  padded  
008,Duplicate id,,31/02/2026,£300,=HYPERLINK("http://example.test")
```

- **Encoding:** UTF-8, with and without a byte-order mark. Excel on Windows saves CSV in the local code page unless "CSV UTF-8" is chosen, so test a file saved that way. Accents and £ survive, or the import says what's wrong. Mangled characters stored: **major**.
- **Leading zeros:** IDs, phone numbers and postcodes stay text. Parsing `007` to `7` is **major** if it's a key.
- **Dates:** decide which formats are accepted. Be explicit about UK `dd/mm/yyyy`, because the default parsing in many libraries is US. Reject impossible dates. Excel serial numbers (45,000-ish) need converting, and Excel's 1900 date system wrongly treats 1900 as a leap year, so old dates can be a day out ([Microsoft](https://learn.microsoft.com/en-us/troubleshoot/microsoft-365-apps/excel/wrongly-assumes-1900-is-leap-year)).
- **Numbers:** thousands separators, £ signs and spaces are handled or refused, never silently turned into `NaN` or 0.
- **Quoted fields with commas and line breaks** parse correctly ([RFC 4180](https://www.rfc-editor.org/rfc/rfc4180)). Use a real CSV parser, not `split(',')`. Hand-split CSV: **major**.
- **Duplicates and matching:** what happens when an id appears twice, or a row matches an existing record? Is the rule (skip, update or create) stated and shown in a preview? Imports that double data on a second run: **blocker** (and see `qa-jobs` for idempotency).
- **Preview and report:** show what will be added, changed and skipped before writing, and afterwards say how many rows went in and which failed and why. A silent partial import: **major**.
- **Size:** a 10,000-row file doesn't freeze the tab or time out the function.

## 2. Exports

- **Excel files with real types:** numbers as numbers and dates as dates, so sums and filters work. An export full of text-numbers (the green triangles in Excel) is **minor**. Wrong values are **major**.
- **CSV for Excel:** UTF-8 with a BOM, so Excel opens £ and accents correctly.
- **Formula injection:** a cell starting with `=`, `+`, `-` or `@` can run as a formula when a CSV is opened. Prefix such values from users with a `'` in exports ([OWASP CSV Injection](https://owasp.org/www-community/attacks/CSV_Injection)). **Minor**, or **major** if outside users can write into exported fields.
- **What's exported matches what's on screen,** with the same filters and the same totals (`qa-numbers`, section 4).
- **File names say what's inside:** client, period and the date generated, for example `acme-2026-11-spend-2026-12-16.xlsx`.
- **Round trip:** where the app imports its own exports, re-import one and check nothing changed.

## 3. Storage

- **Types and constraints in the database,** not just the form:
  - `not null` where a value is required
  - `check (budget >= 0)`
  - `unique` on natural keys (client name, external campaign id)
  - foreign keys for references
  - `numeric` for money

  Constraints catch the bugs the UI misses. A missing unique constraint that allows duplicates the business cares about: **major**.
- **Null versus empty versus zero:** pick one meaning for each and stick to it. "No budget set" isn't £0. Mixed meanings break filters and totals.
- **Defaults** that hide missing data (a default of `0` for spend) need a second look.
- **Migrations:** run in order on a fresh database, without errors, and don't lose data on an existing one. Test on a copy before production. Writing migration files is `sec-ops`' "everything in the repo" rule. This check is that they work.
- **Text limits and truncation:** a database column shorter than the form allows.

## 4. Data that could vanish

- **Browser-only storage** (`localStorage`) as the only copy of work people care about: **major**. Clearing the browser or switching laptops loses it. See `sec-ops`, section 2.
- **Soft deletes and a recycle bin** for things that are hard to recreate. Check that restore actually works.
- **An audit trail** of who changed what, for shared data where mistakes need tracing.
- **Backups and a tried restore** for the database: `sec-resilience`, section 4.

## 5. Personal data in test files

Use made-up data in fixtures and test files. Don't commit exports with real names, emails or client figures to the repo (`sec-privacy`).

## Checklist for the report card

| Check | If it fails |
| --- | --- |
| Imports keep accents and £ signs (UTF-8, with and without BOM) | Major |
| Leading zeros kept on IDs, phones and postcodes | Major |
| UK dates parsed correctly; impossible dates refused | Major |
| Numbers with £ and commas handled or refused, never NaN or 0 | Major |
| Real CSV parser handles quotes, commas and line breaks | Major |
| Re-running an import doesn't duplicate data | Blocker |
| Import previews and reports added, changed, skipped and failed rows | Major |
| Excel exports use real numbers and dates | Minor |
| CSV exports open correctly in Excel | Minor |
| Exported cells starting with = + - @ are neutralised | Minor |
| Export matches the screen, with the same filters and totals | Major |
| Database constraints back up the form rules | Major |
| Null, empty and zero used consistently | Minor |
| Migrations run cleanly on a fresh database | Major |
| No important data kept only in the browser | Major |
| Restore from the recycle bin works | Minor |

---

## Review output format

```
## Data review: <project>

### In and out
| Path | Test | Result |
| --- | --- | --- |
| Import campaigns CSV | nasty file, 3 rows | 007→7, £ mangled → fixed |
| Export month to Excel | open in Excel, sum column | dates as text → fixed |
| Re-run import | same file twice | duplicated 3 rows → fixed (upsert on campaign_id) |

### Fixed
- papaparse with header detection, UTF-8 BOM stripped, ids kept as text (import.js:14)
- exceljs writes Date and number cells (exportXlsx.js:21)
- unique (client, campaign_id) constraint (sql/release-5.sql)
```
