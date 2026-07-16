# System Design Document
## Project 4: Executive Dashboard

**BrightFlow Digital Operations System (BDOS)**
Status: Draft
Repo path: `Project-04-Executive-Dashboard/documentation/SDD.md`

---

## 1. Architecture Overview

Project 4 has two components:

1. **Dashboard_Summary tab** — a new tab in the BDOS Automation Log, built entirely from native Google Sheets formulas and charts reading the four existing source tabs. No Make.com involvement. This is the primary deliverable and answers the BRD's core objective directly.
2. **Dashboard Health Check scenario** — a small, scheduled Make.com scenario that confirms source data is current and logs a warning if it isn't. This is the automation-consultant-facing half of the project: it demonstrates a monitoring pattern on top of a reporting layer, not just a formula sheet.

The BRD left the second component open pending this document. It's confirmed here because a dashboard with no freshness check has a silent failure mode: if Project 1, 2, or 3's scenarios stop writing rows for any reason, the dashboard keeps showing old numbers with no visible sign anything is wrong. A daily check closes that gap using infrastructure that already exists.

## 2. Data Flow

```
Deals, Contacts (BrightFlow CRM)
Onboarding_Status, Meeting_Tasks (BDOS Automation Log)
        │
        ▼
Dashboard_Summary tab (QUERY / SUMIFS / COUNTIFS formulas)
        │
        ▼
Native Sheets charts (pipeline by stage, task completion)

─────────────────────────────────────────────

Daily Scheduler (Make.com)
        │
        ▼
Get Row(s) — last-modified check on each of the four source tabs
        │
        ▼
Router — any tab stale beyond threshold?
    │                           │
    No                         Yes
    │                           │
    ▼                           ▼
End                    HTTP → Error Handler webhook
                                │
                                ▼
                        Telegram alert to coordinator
                                │
                                ▼
                        Log Activity (BDOS Automation Log)
```

## 3. Dashboard_Summary Tab Design

### 3.0 Cross-File Data Access (confirmed during build)

`Deals` and `Contacts` live in BrightFlow CRM, a separate Google Sheet file from BDOS Automation Log where `Dashboard_Summary` sits. `Onboarding_Status` and `Meeting_Tasks` are in the same file. This wasn't caught until build time — tested `SUMIFS(IMPORTRANGE(...), ...)` directly first, which failed ("Argument must be a range," since SUMIFS requires a true range reference, not a formula's array output).

**Resolved pattern:** two hidden helper tabs, `_Import_Deals` and `_Import_Contacts`, each holding a single `IMPORTRANGE` call pulling the full source range once. All Deals/Contacts-referencing formulas point at these local copies instead of a cross-file reference:

```
_Import_Deals!A1  = IMPORTRANGE("<BrightFlow CRM URL>", "Deals!A1:F")
_Import_Contacts!A1 = IMPORTRANGE("<BrightFlow CRM URL>", "Contacts!A1:F")
```

Both tabs are hidden (right-click → Hide sheet) once confirmed working, to keep the visible tab bar clean.

### 3.1 Layout (as built)

| Section | Metric | Formula basis |
|---|---|---|
| Pipeline | Value — Open | `SUMIFS(_Import_Deals!C:C, _Import_Deals!B:B, "Open")` |
| Pipeline | Value — Closed Won | `SUMIFS(_Import_Deals!C:C, _Import_Deals!B:B, "Closed Won")` |
| Pipeline | Value — Lost | `SUMIFS(_Import_Deals!C:C, _Import_Deals!B:B, "Lost")` — confirmed the real Stage value is "Lost", not "Closed Lost" as originally planned |
| Pipeline | Win rate | `IFERROR(COUNTIFS(_Import_Deals!B:B,"Closed Won") / (COUNTIFS(_Import_Deals!B:B,"Closed Won") + COUNTIFS(_Import_Deals!B:B,"Lost")), 0)` |
| Clients | Active client count | `COUNTA(UNIQUE(_Import_Contacts!C2:C))` |
| Onboarding | In Progress | `COUNTIFS(Onboarding_Status!I:I, """in_progress""")` |
| Onboarding | Completed | `COUNTIFS(Onboarding_Status!I:I, """completed""")` |
| Tasks | Completion rate | `IFERROR(COUNTIFS(Meeting_Tasks!G:G,"Completed") / COUNTA(Meeting_Tasks!G2:G), 0)` |
| Tasks | Completed count (chart support) | `COUNTIFS(Meeting_Tasks!G:G,"Completed")` |
| Tasks | Open count (chart support) | `COUNTIFS(Meeting_Tasks!G:G,"Open")` |
| Meta | Last Refreshed | `NOW()` |

D3 and H3 wrapped in `IFERROR(..., 0)` to protect against divide-by-zero on a fresh sheet with no Closed/Completed records yet.

### 3.2 Quoted-Field Handling

Confirmed from live sheet inspection: `Contacts.Date Added`, `Deals.Date Opened`, `Onboarding_Status.Onboarding Tier`, and `Onboarding_Status.Status` are written by the automation as quoted strings (e.g. `"completed"`, not `completed`). `Meeting_Tasks.Status` is written unquoted.

This is the automation's actual output shape, so the dashboard adapts to it rather than requiring a source-data change. Any formula that filters or matches on a quoted field wraps the comparison value in escaped quotes to match:

```
=COUNTIFS(Onboarding_Status!I:I, """completed""")
```

This is noted explicitly so the pattern is applied consistently across every quoted-field formula in the tab, rather than only where it happened to surface first.

### 3.3 Charts

- **Pipeline by Stage** — column chart, one bar per Deal Stage, sourced from the Pipeline section of Dashboard_Summary.
- **Task Completion** — donut or column chart, Completed vs. Open, sourced from the Tasks section.

Both charts point at Dashboard_Summary cells, not directly at the source tabs, so any future formula refinement doesn't require re-pointing the chart.

## 4. Dashboard Health Check Scenario

### 4.1 Modules (as built)

| # | Module | Purpose |
|---|---|---|
| 1 | Schedule (daily, 7 AM placeholder) | Trigger |
| 2 | Search Rows ×4 — Contacts, Deals, Onboarding_Status, Meeting_Tasks | Sorted descending, limit 1, returns the most recent row per tab |
| 3 | Set multiple variables — epoch conversions | Converts all four raw timestamp fields plus `now` into clean Unix-epoch numbers. See 4.3 for the full formula chain — this step absorbed far more complexity than originally planned. |
| 4 | Set multiple variables — diffs | Separate module (variables can't reference each other within the same module): `diff_contacts = epoch_now - epoch_contacts`, and the same pattern for deals, onboarding, meeting_tasks |
| 5 | Router — 2 routes, native OR-rule filters | **Stale** route: `diff_contacts > 604800` OR `diff_deals > 604800` OR `diff_onboarding > 259200` OR `diff_meeting_tasks > 259200`, built via Make's native filter UI (Add OR rule), not an inline boolean formula. **Not Stale** route: marked as fallback. |
| 6a | (Stale route) HTTP → BDOS Error Handler webhook | Body carries the four raw diff numbers, not a computed boolean — simpler and avoided further inline-formula risk |
| 6b | (Stale route) Retry: 2 attempts, 1 min apart, Store Incomplete Executions | Standard across all four projects |
| 6c | (Stale route) Telegram | Reuses existing bot and coordinator chat ID |
| 6d | (Stale route) HTTP → BDOS Log Activity webhook | Status: Warning |
| 7 | (Not Stale route) HTTP → BDOS Log Activity webhook | Status: Success — ensures a Log Activity row exists every day regardless of outcome, so silence never means "did this even run" |

### 4.2 Applied Patterns from Projects 1-3

- **Native modules over raw HTTP** for anything beyond the two confirmed webhook calls (Log Activity, Error Handler) — this scenario has no AI call, so this mainly governs the Get Row(s) and Router logic, which use native modules throughout.
- **Retry (2 attempts, 1 minute apart) with Store Incomplete Executions enabled** on the webhook calls.
- **Set multiple variables** used once for all four timestamp resolutions rather than four separate Set Variable modules.
- **Free-tier two-scenario cap:** this scenario and the Error Handler both need to be active for stale-path testing. Test with Error Handler toggled on, same workaround as Projects 1-3's test phases, then return to normal operating state after test.

### 4.3 Timestamp-to-Epoch Conversion (built, tested — the actual hardest part of this project)

Every timestamp Make's Search Rows module returns from these sheets comes back as a quoted, human-readable display string — not raw ISO, not a true Date type. This applied to all four source fields, not just the two (Onboarding Tier, Status) originally flagged as quoted in the Data Dictionary. Confirmed through direct testing rather than assumed:

- Direct date subtraction (`now - some_date_chip`) returns **empty**, silently, no error — Date-appearing values don't support `-` directly in Make.
- `formatDate(...)` on its own also returns a **quoted string**, not a number — needs `parseNumber()` wrapped around it before arithmetic works.
- Contacts/Deals date fields (`"2026-07-07"` style) need quote-stripping via `replace()` before `parseDate()` will accept them.
- Onboarding_Status/Meeting_Tasks Timestamp fields display as `"July 15, 2026 5:15 PM"` in the UI, but the real underlying value is ISO 8601 (`2026-07-15T09:15:00.000Z`) — confirmed via a DataError message that surfaced the raw value. They also turned out to be quoted, same as Contacts/Deals, despite being a different tab.

**Final working formula pattern**, applied per field:

```
parseNumber(formatDate(parseDate(replace(<field chip>; "\""; ""); <format>); "X"))
```

Where `<format>` is `"YYYY-MM-DDTHH:mm:ss.SSSZ"` for Onboarding_Status/Meeting_Tasks. See §4.3.1 for Contacts/Deals, which changed post-build.

**Note on precision:** an earlier version of this formula for Onboarding_Status/Meeting_Tasks used a display-matching format string (`"MMMM D, YYYY h:mm A"`), which parsed successfully but silently dropped time-of-day, rounding every timestamp to midnight. Caught by comparing two known-different timestamps (5:15 PM and 10:00 PM) that resolved to identical epoch values. Fixed by parsing against the real ISO format instead of the displayed one — worth remembering as a general rule: match the parse format to the underlying value, not what the UI shows.

### 4.3.1 Post-Build Fix: Same-Day Ordering Tie on Contacts/Deals

Discovered during demo-video test recording, after the SDD/Build Guide/Deployment Guide above were already written: `Date Added` and `Date Opened` are date-only (`YYYY-MM-DD`, no time). If two Contacts or Deals rows share the same calendar date, Search Rows' "sort descending, limit 1" cannot reliably determine which is actually most recent — a real gap, since the original design assumed date-level granularity would be sufficient for a 7-day threshold, but ties within the same day break the sort itself, not just the precision of the diff.

**Fix:** a new `Timestamp` column was added to both Contacts and Deals via an Apps Script trigger. It records the first time that row's `Date Added`/`Date Opened` cell becomes non-null, and never changes afterward, including on later edits or an accidental clear of the date field — so it functions as a stable "row created" marker independent of the business-facing date field.

**Confirmed format:** quoted, like every other timestamp in this build, but with its own distinct underlying shape: `YYYY-MM-DD HH:mm:ss` (space-separated, no `T`, no `Z`, no milliseconds) — different from Onboarding_Status/Meeting_Tasks' ISO format. Not assumed shared just because both are timestamps; confirmed separately, consistent with the standing practice in this build of testing each field's actual shape before writing a formula against it.

**Resulting changes:**
- Search Rows (Contacts, Deals) now sorts descending by the new `Timestamp` column, not `Date Added`/`Date Opened`.
- `epoch_contacts`/`epoch_deals` now reference the new `Timestamp` column:
```
epoch_contacts = parseNumber(formatDate(parseDate(replace(<Contacts Timestamp chip>; "\""; ""); "YYYY-MM-DD HH:mm:ss"); "X"))
epoch_deals     = parseNumber(formatDate(parseDate(replace(<Deals Timestamp chip>; "\""; ""); "YYYY-MM-DD HH:mm:ss"); "X"))
```
- `Date Added`/`Date Opened` remain as-is for all Dashboard_Summary formulas (Part A) — this fix is scoped entirely to the Health Check scenario's ordering/staleness logic, not the dashboard's pipeline/client aggregations.

### 4.4 Staleness Thresholds — Confirmed via Test

Thresholds used: 7 days (604800 seconds) for Contacts/Deals, 3 days (259200 seconds) for Onboarding_Status/Meeting_Tasks — these were a starting assumption based on the Company Profile's activity volume, tested via a deliberate backdating test (Test Plan T17) rather than left unconfirmed. The backdate test correctly routed to the Stale branch and fired the full alert chain (Error Handler, Telegram, Log Activity), confirming the thresholds function correctly, though the specific day-counts remain a business judgment call rather than a technical constant — worth revisiting if real usage patterns turn out different from the Company Profile's assumptions.

### 4.5 Scope of the Staleness Check — Tab-Level, Not Per-Record

Discovered during demo video recording, worth stating explicitly rather than leaving implicit: because Search Rows always sorts descending and returns the single newest row, this check confirms **the tab as a whole is still receiving activity**, not that any specific client's record is current. If one company's Contacts row hasn't been touched in months but another company was added yesterday, Search Rows finds the recent row and the tab reads as healthy — the stale, untouched row doesn't surface.

This is arguably the right scope for a system-level health check: it answers "has this automation pipeline gone silent entirely," which is the actual failure mode worth alerting on (a broken form, a disconnected scenario, a dead integration). It does not answer "is every client's data current," which would require a fundamentally different design — checking every row's timestamp against threshold, not just the newest one.

Confirmed directly during demo testing: backdating a single row's `Timestamp` while other rows in the same tab remained current did not trigger the Stale route, since Search Rows simply surfaced whichever row was still newest. Triggering a genuine Stale result required backdating every row in the target tab. This is expected behavior given the design, not a bug — but it should be understood by anyone relying on this alert, since "no alert" means "this tab is still active," not "every record in it is fresh."

## 5. Error Handling

Follows the confirmed cross-project standard: Retry (not "Break") at 2 attempts, 1 minute apart, Store Incomplete Executions enabled, paired with an HTTP call to the Error Handler webhook inside the same error route. No new error-handling infrastructure — this project reuses the Error Handler and Log Activity scenarios unchanged, consistent with Projects 2 and 3.

## 6. Dependencies and Assumptions

- Assumes the `Dashboard_Summary` tab lives in the same Google Sheet as the four source tabs (BDOS Automation Log / BrightFlow CRM), not a separate file, so formulas can reference source ranges directly without cross-file `IMPORTRANGE` calls.
- Assumes test data (per the earlier data audit) will be in place across multiple companies and all three Deal stages before formulas are validated — validating `SUMIFS`/`COUNTIFS` logic against a single-row sample would not catch aggregation errors that only appear with more than one match per category.
- No Gemini or other AI module is used in this project — confirmed unnecessary since dashboard metrics are direct aggregations, not generated or summarized content.
