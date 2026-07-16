# Build Guide
## Project 4: Executive Dashboard

**BrightFlow Digital Operations System (BDOS)**
Status: Draft — working document during build
Repo path: `Project-04-Executive-Dashboard/documentation/Build-Guide.md`

---

This document is the live build reference. Update it in place as the real build deviates from the SDD — this is the copy the Deployment Guide gets written from afterward, and the copy the other four documents get patched against before upload, not the other way around.

## Part A — Dashboard_Summary Tab (Google Sheets)

### A1. Create the tab

1. Open the BDOS Automation Log spreadsheet.
2. Add a new tab named `Dashboard_Summary`.
3. Reserve row 1 for section labels, row 2 for metric names, row 3+ for live values — keeps the tab readable without needing a legend elsewhere.

### A2. Build the Pipeline section

1. `Pipeline Value — Open`: `=SUMIFS(Deals!C:C, Deals!B:B, "Open")`
2. `Pipeline Value — Closed Won`: `=SUMIFS(Deals!C:C, Deals!B:B, "Closed Won")`
3. `Pipeline Value — Closed Lost`: `=SUMIFS(Deals!C:C, Deals!B:B, "Closed Lost")`
4. `Win Rate`: `=COUNTIFS(Deals!B:B,"Closed Won") / (COUNTIFS(Deals!B:B,"Closed Won") + COUNTIFS(Deals!B:B,"Closed Lost"))`
   - Format cell as Percent.
   - **Watch for**: division by zero if no Closed Won/Lost deals exist yet in a fresh sheet. Wrap in `IFERROR(..., 0)` before testing against real data.

### A3. Build the Clients section

1. `Active Client Count`: `=COUNTA(UNIQUE(Contacts!C2:C))`
   - Confirm this ignores blank trailing rows — test with a deliberately blank row appended to Contacts before trusting this in production.

### A4. Build the Onboarding section

1. `Onboarding — In Progress`: `=COUNTIFS(Onboarding_Status!I:I, """in_progress""")`
2. `Onboarding — Completed`: `=COUNTIFS(Onboarding_Status!I:I, """completed""")`
   - Per the Data Dictionary: this field is quoted in the actual sheet output. If either formula returns 0 despite visible matching rows, check for a quote-escaping mismatch before assuming the data is wrong — this is the exact failure mode flagged in the Test Plan (T10).

### A5. Build the Tasks section

1. `Task Completion Rate`: `=COUNTIFS(Meeting_Tasks!G:G,"Completed") / COUNTA(Meeting_Tasks!G2:G)`
   - Confirmed unquoted field — do not add quote-escaping here (Test Plan T12 exists specifically to catch this over-correction).

### A6. Add Last Refreshed

1. `Last Refreshed`: `=NOW()`
2. Format as datetime. Confirm it updates on any edit to the sheet, not just this cell.

### A7. Build charts

1. Select the Pipeline section values → Insert Chart → Column chart → confirm data range is Dashboard_Summary, not Deals directly.
2. Select the Tasks section values → Insert Chart → Donut or Column → same rule, chart points at Dashboard_Summary.
3. Add a test row to Deals and Meeting_Tasks after both charts exist, confirm both update without manual chart re-configuration (Test Plan T15).

## Part B — Dashboard Health Check Scenario (Make.com)

### B1. Prerequisites

- Confirm Error Handler scenario is currently OFF (free-tier 2-scenario cap). Turn it ON only for the testing steps in B5.
- Have the Error Handler and Log Activity webhook URLs on hand (unchanged since Project 1).

### B2. Build the trigger and read modules

1. Add a **Schedule** module, daily, time TBD based on when BrightFlow's team actually checks in each morning — confirm this with a placeholder time and adjust once real usage patterns are known.
2. Add four **Get Row(s)** modules (or one per tab, depending on Make's Google Sheets module capabilities for "most recent row") — one each for Contacts, Deals, Onboarding_Status, Meeting_Tasks — sorted or filtered to return the latest row by timestamp/date field.

### B3. Resolve variables

1. Add a single **Set multiple variables** module resolving:
   - `contacts_last_ts`
   - `deals_last_ts`
   - `onboarding_last_ts`
   - `meeting_tasks_last_ts`
2. Click each value in from the mapping panel — do not type module references by hand, per the standing pattern.

### B4. Build the staleness check

1. Add a **Router**.
2. Route 1 condition: any of the four resolved timestamps older than its threshold (7 days for Contacts/Deals, 3 days for Onboarding_Status/Meeting_Tasks — thresholds are provisional, confirm against Test Plan T21/T22 before finalizing).
3. Route 2 (else): no action, scenario ends cleanly.

### B5. Build the alert path

1. On the stale route: **HTTP** module → Error Handler webhook, with a body identifying which specific tab(s) triggered the alert (not a generic "something is stale" message — Test Plan T18 checks that multiple stale tabs are each named).
2. Add **Retry**: 2 attempts, 1 minute apart, Store Incomplete Executions enabled — standard across all four projects now.
3. Add **Telegram** module using the existing bot/chat ID.
4. Add **HTTP** module → Log Activity webhook, logging the check outcome regardless of route (clean or stale) so there's an audit trail either way.

### B6. Test

Work through Test Plan sections 5 and 6 (T16-T22) here, toggling Error Handler on only for the duration of T17-T19, then back off.

## Part C — Deviations Log

*(Fill in during the actual build. This section is what the Deployment Guide and the patch-pass on BRD/SDD/Data Dictionary/Test Plan get written from.)*

| Date | What changed from the SDD | Why | Docs patched? |
|---|---|---|---|
| Build | Deals and Contacts formulas reference local `_Import_Deals`/`_Import_Contacts` helper tabs (via IMPORTRANGE) instead of the source tabs directly | SDD assumed Dashboard_Summary lived in the same file as all four source tabs; Deals/Contacts actually live in a separate BrightFlow CRM file. Tested `SUMIFS(IMPORTRANGE(...), ...)` inline first — confirmed it fails ("Argument must be a range") since SUMIFS requires a true range reference, not a formula's array output. | Yes — SDD §6, Data Dictionary source notes |
| Build | Deals.Stage uses the literal value "Lost", not "Closed Lost" as planned | Confirmed against real sheet data mid-build; "Closed Won" confirmed correct, "Closed Lost" was not. C3/D3 formulas updated. | Yes — BRD §5, SDD §3.1, Data Dictionary §1.2, Test Plan T3/T4 |
| Build | Task Completion chart needed two supporting raw-count cells (J3: Completed count, K3: Open count) in addition to the H3 percentage | A single percentage doesn't render as a column/donut chart on its own; charts need the underlying counts. | Yes — SDD §3.3, Data Dictionary new-fields table |
| Build | Google Sheets' Search Rows module in Make returns **every** date/time field as a quoted, human-readable display string (e.g. `"July 15, 2026 5:15 PM"`), not raw ISO or a true Date type — not limited to the two fields (Onboarding Tier, Status) originally flagged as quoted in the Data Dictionary | Discovered when `formatDate()` and direct subtraction failed on Onboarding_Status/Meeting_Tasks timestamps, which were assumed clean. Required `replace()` quote-stripping on all four timestamp fields (Contacts, Deals, Onboarding_Status, Meeting_Tasks), not just two. | Yes — Data Dictionary §1.3/§1.4, SDD §4.3 |
| Build | Onboarding_Status/Meeting_Tasks Timestamp underlying value is ISO 8601 (`YYYY-MM-DDTHH:mm:ss.SSSZ`), despite displaying as `"July 15, 2026 5:15 PM"` in the UI | An initial `parseDate` format string matching the display text ("MMMM D, YYYY h:mm A") failed with a DataError showing the true raw value was ISO. Format string corrected to match the actual underlying data, not the UI display. | Yes — SDD §4.3 build notes |
| Build | Date/time subtraction in Make requires explicit conversion: `parseNumber(formatDate(parseDate(...), "X"))` on both sides before using `-` | Direct subtraction between two Date-type (or Date-appearing) values returned empty silently, with no error — `formatDate()` output is also text and needs `parseNumber()` before arithmetic works. Confirmed via isolated single-value tests before combining into the full scenario. | Yes — SDD §4.2, Build Guide B3 |
| Build | Staleness comparison logic implemented as four native Router OR-rule conditions, not a single computed `is_stale` boolean via inline formula | Inline boolean formula (`or(...)`) repeatedly failed to parse in Make's formula field for reasons not fully resolved (mix of case sensitivity, separator, and chip-insertion issues) despite several corrected attempts. Native Router UI filters proved reliable where hand-typed formulas did not. | Yes — SDD §4.1 module table, Data Dictionary internal variables |
| Build | Two separate "Set multiple variables" modules required instead of one, both for the epoch conversions→diffs split and originally considered for is_stale | Variables set within the same module can't reference each other, since all rows in one module resolve from the same input bundle simultaneously. | Yes — SDD §4.1 module table |
| Build | Log Activity HTTP call body schema corrected to match Activity_Log's actual columns (Timestamp, Project, Scenario, Module, Status, Record ID, Details, Duration (ms), Execution ID) | Initial body was built from general logging convention, not the real sheet headers, and didn't match. Corrected on both the Stale and Not Stale routes once real headers were confirmed. | Yes — SDD §4.1 |
| Build | `Duration (ms)` hardcoded to 0 in Project 4's Log Activity calls | Consistent with Project 1's still-unresolved open item (Duration (ms) hardcoded to 0). Not solved here — deliberately deferred rather than solved inconsistently across projects. | Noted as still-open, carried into Deployment Guide and repo-wide known issues, not treated as a Project 4-specific gap |
| Build | Scenario named `BDOS - Project 4 - Dashboard Health Check`, confirming the project-numbered naming convention applies to project-specific scenarios even when a project has only one | Clarified naming convention mid-build; shared infrastructure (Log Activity, Error Handler) stays unnumbered since it's reused across all projects, project-specific scenarios carry the number. | Yes — SDD §1 terminology note |
| Post-build (demo recording) | Added a `Timestamp` column to both Contacts and Deals (Apps Script, sticky first-write, never overwritten); Search Rows now sorts on this instead of Date Added/Date Opened; `epoch_contacts`/`epoch_deals` now parse this column with format `YYYY-MM-DD HH:mm:ss` | Date Added/Date Opened are date-only, so two rows added the same calendar day tie and Search Rows can't reliably pick the true most-recent one — discovered during demo video test recording, after initial testing (which used well-spaced test dates) never surfaced the tie. Confirmed the new column is quoted like every other timestamp in this build, with its own distinct format, not assumed shared with Onboarding_Status/Meeting_Tasks' ISO format. | Yes — SDD §4.3.1 (new), Data Dictionary quoted-field table and internal variables table |
