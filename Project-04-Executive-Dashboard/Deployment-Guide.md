# Deployment Guide
## Project 4: Executive Dashboard

**BrightFlow Digital Operations System (BDOS)**
Status: Complete — written from the tested build
Repo path: `Project-04-Executive-Dashboard/documentation/Deployment-Guide.md`

---

This guide reflects what was actually built and tested, not the original plan. Where the real build deviated from the SDD, this document follows the build — see the Build Guide's Deviations Log for the full reasoning behind each change.

## 1. Prerequisites

- Access to the **BrightFlow CRM** Google Sheet (Deals, Contacts tabs) and the **BDOS Automation Log** Google Sheet (Onboarding_Status, Meeting_Tasks, Activity_Log tabs) — two separate files.
- A Make.com account with the existing BDOS Error Handler and Log Activity scenarios already deployed and their webhook URLs on hand.
- The existing Telegram bot connection, already authorized from Project 1, reused here without changes.
- Awareness of the free-tier 2-active-scenario cap: this project's Health Check scenario and the shared Error Handler scenario cannot both run live simultaneously with any other active scenario beyond the cap. Normal operating state: Health Check ON, Error Handler OFF (toggle on only for testing).

## 1.1 Contacts/Deals Timestamp Column (Apps Script — required for accurate staleness ordering)

`Date Added` and `Date Opened` are date-only fields, so two rows added on the same calendar day can't be reliably ordered by Make's Search Rows sort. Add a sticky Timestamp column to both `Contacts` and `Deals` before configuring the Health Check scenario in Part B:

1. In each sheet, add a new column header: `Timestamp`.
2. Open **Extensions → Apps Script** on the spreadsheet.
3. Add an `onEdit(e)` trigger that checks whether the edited cell is `Date Added` (Contacts) or `Date Opened` (Deals), and if that cell just became non-null **and** the corresponding `Timestamp` cell in that row is still empty, writes the current timestamp to it. Do not overwrite `Timestamp` on subsequent edits to `Date Added`/`Date Opened` — it should record the first time only, and stay fixed even if the date field is later edited or accidentally cleared.
4. Confirm the resulting cell value format: quoted, `YYYY-MM-DD HH:mm:ss` (space-separated, no `T`/`Z`/milliseconds) — distinct from the ISO format used elsewhere in this build. Confirm this directly against a real cell rather than assuming it matches Onboarding_Status/Meeting_Tasks' format.

This column is used only by the Health Check scenario's ordering and staleness logic (Part B) — it does not feed any Dashboard_Summary formula in Part A.

## 2. Part A — Dashboard_Summary Tab Setup

### 2.1 Create helper tabs (required — do this first)

Deals and Contacts live in a separate file from the dashboard. Direct cross-file `SUMIFS(IMPORTRANGE(...), ...)` does not work in Google Sheets (confirmed: throws "Argument must be a range"). Two helper tabs are required:

1. In the BDOS Automation Log spreadsheet, create tabs named `_Import_Deals` and `_Import_Contacts`.
2. In `_Import_Deals!A1`: `=IMPORTRANGE("<BrightFlow CRM sheet URL>", "Deals!A1:F")`
3. In `_Import_Contacts!A1`: `=IMPORTRANGE("<BrightFlow CRM sheet URL>", "Contacts!A1:F")`
4. Approve the access prompt on each the first time — one-time action per tab.
5. Once confirmed working, hide both tabs (right-click → Hide sheet) to keep the visible tab bar clean. Hidden tabs still calculate normally.

### 2.2 Create Dashboard_Summary and enter formulas

1. Create a new tab named `Dashboard_Summary`.
2. Row 1: merged section headers (Pipeline, Clients, Onboarding, Tasks, Meta). Row 2: metric names. Row 3: live formulas.
3. Enter the following in row 3:

| Cell | Formula |
|---|---|
| A3 | `=SUMIFS(_Import_Deals!C:C, _Import_Deals!B:B, "Open")` |
| B3 | `=SUMIFS(_Import_Deals!C:C, _Import_Deals!B:B, "Closed Won")` |
| C3 | `=SUMIFS(_Import_Deals!C:C, _Import_Deals!B:B, "Lost")` |
| D3 | `=IFERROR(COUNTIFS(_Import_Deals!B:B,"Closed Won") / (COUNTIFS(_Import_Deals!B:B,"Closed Won") + COUNTIFS(_Import_Deals!B:B,"Lost")), 0)` — format as Percent |
| E3 | `=COUNTA(UNIQUE(_Import_Contacts!C2:C))` |
| F3 | `=COUNTIFS(Onboarding_Status!I:I, """in_progress""")` |
| G3 | `=COUNTIFS(Onboarding_Status!I:I, """completed""")` |
| H3 | `=IFERROR(COUNTIFS(Meeting_Tasks!G:G,"Completed") / COUNTA(Meeting_Tasks!G2:G), 0)` — format as Percent |
| I3 | `=NOW()` — format as Date time |
| J3 | `=COUNTIFS(Meeting_Tasks!G:G,"Completed")` (chart support) |
| K3 | `=COUNTIFS(Meeting_Tasks!G:G,"Open")` (chart support) |

**Note on C3/D3:** the real Deals Stage value is `"Lost"`, not `"Closed Lost"` — confirmed against live data. Do not use "Closed Lost" if replicating this in a fresh environment; check the actual Stage values in use first.

**Note on F3/G3:** these use doubled escaped quotes (`"""in_progress"""`) because Onboarding_Status.Status is stored as a quoted string by the automation. This is intentional, not a typo.

### 2.3 Add charts

1. Select A3:C3 → Insert → Chart → Column → confirm data range reads `Dashboard_Summary`, not the source tabs.
2. Select J3:K3 → Insert → Chart → Donut or Column, labeled Completed/Open.
3. Verify both charts update automatically when a new row is added to Deals or Meeting_Tasks — no manual chart reconfiguration needed.

## 3. Part B — Dashboard Health Check Scenario (Make.com)

### 3.1 Scenario structure

Scenario name: `BDOS - Project 4 - Dashboard Health Check`.

| Order | Module | Configuration |
|---|---|---|
| 1 | Schedule | Daily, 7:00 AM (adjust based on real usage patterns once observed) |
| 2 | Search Rows ×4 | Contacts, Deals (BrightFlow CRM) sorted descending by their new `Timestamp` column (added post-build — see 3.2 note); Onboarding_Status, Meeting_Tasks (BDOS Automation Log) sorted descending by `Timestamp` — each limit 1 |
| 3 | Set multiple variables (epoch) | See 3.2 below — five variables |
| 4 | Set multiple variables (diff) | Four variables, each referencing module 3's output |
| 5 | Router | Two routes: Stale (native OR-rule filter), Not Stale (fallback) |
| 6 | (Stale route) HTTP → Error Handler webhook | Retry: 2 attempts, 1 min apart; Store Incomplete Executions enabled |
| 7 | (Stale route) Telegram | Existing bot/chat ID |
| 8 | (Stale route) HTTP → Log Activity webhook | Status: Warning |
| 9 | (Not Stale route) HTTP → Log Activity webhook | Status: Success |

### 3.2 Epoch conversion formulas (module 3)

Every timestamp field read via Make's Search Rows module comes back as a quoted, human-formatted string — confirmed across all four source tabs during build, not just the two originally expected to be quoted. Each needs quote-stripping and explicit parsing before any date math will work:

```
epoch_contacts        = parseNumber(formatDate(parseDate(replace(<Contacts Timestamp chip>; "\""; ""); "YYYY-MM-DD HH:mm:ss"); "X"))
epoch_deals            = parseNumber(formatDate(parseDate(replace(<Deals Timestamp chip>; "\""; ""); "YYYY-MM-DD HH:mm:ss"); "X"))
epoch_onboarding       = parseNumber(formatDate(parseDate(replace(<Onboarding_Status Timestamp chip>; "\""; ""); "YYYY-MM-DDTHH:mm:ss.SSSZ"); "X"))
epoch_meeting_tasks    = parseNumber(formatDate(parseDate(replace(<Meeting_Tasks Timestamp chip>; "\""; ""); "YYYY-MM-DDTHH:mm:ss.SSSZ"); "X"))
epoch_now              = parseNumber(formatDate(now; "X"))
```

**Note on the Contacts/Deals source field:** these reference a `Timestamp` column added to both tabs after initial testing, not `Date Added`/`Date Opened`. Those two fields are date-only (no time), so two rows added on the same calendar day tie, and Search Rows' sort can't reliably determine the true most-recent row. The `Timestamp` column is written by an Apps Script trigger — it records the first time `Date Added`/`Date Opened` becomes non-null, and never changes afterward regardless of later edits. It's quoted like every other timestamp field in this build, but uses its own format (`YYYY-MM-DD HH:mm:ss`, space-separated, no `T`/`Z`/milliseconds) — distinct from Onboarding_Status/Meeting_Tasks' ISO format, confirmed separately rather than assumed shared. `Date Added`/`Date Opened` themselves are untouched and still drive all Dashboard_Summary aggregations in Part A — this fix is scoped to the Health Check scenario's ordering logic only.

**Why this matters if rebuilding elsewhere:** direct subtraction between two Date-type values silently returns empty in Make, with no error — it does not implicitly convert. `formatDate()` alone also returns text, not a number, so `parseNumber()` is required on top of it. Skipping either step produces silent empty results, not a visible failure, which makes this easy to miss without deliberate testing.

### 3.3 Diff formulas (module 4, separate from module 3)

```
diff_contacts        = epoch_now - epoch_contacts
diff_deals            = epoch_now - epoch_deals
diff_onboarding       = epoch_now - epoch_onboarding
diff_meeting_tasks    = epoch_now - epoch_meeting_tasks
```

This must be a separate module from the epoch conversions — variables set within the same "Set multiple variables" module cannot reference each other, since all rows resolve from the same input bundle simultaneously.

### 3.4 Router filter (module 5)

Built using Make's native filter UI (field / operator / value, joined with "Add OR rule"), not an inline formula — a hand-typed boolean expression repeatedly failed to parse reliably in this field during build.

**Stale route:**
- `diff_contacts` **Greater than** `604800`
- OR `diff_deals` **Greater than** `604800`
- OR `diff_onboarding` **Greater than** `259200`
- OR `diff_meeting_tasks` **Greater than** `259200`

**Not Stale route:** marked as the fallback route (catches everything not matching Stale).

Thresholds: 7 days (604800 sec) for Contacts/Deals, 3 days (259200 sec) for Onboarding_Status/Meeting_Tasks — starting values based on the Company Profile's expected activity cadence, confirmed functional via a deliberate backdate test, but worth revisiting if real usage patterns differ once live.

### 3.5 HTTP bodies

**Error Handler (Stale route):**
```json
{
  "source": "BDOS - Project 4 - Dashboard Health Check",
  "diff_contacts": <chip>,
  "diff_deals": <chip>,
  "diff_onboarding": <chip>,
  "diff_meeting_tasks": <chip>
}
```

**Log Activity (both routes)** — must match Activity_Log's real columns (`Timestamp, Project, Scenario, Module, Status, Record ID, Details, Duration (ms), Execution ID`), confirmed against the live sheet header during build, not assumed from a generic template:

```json
{
  "Timestamp": <now chip>,
  "Project": "Project 4",
  "Scenario": "BDOS - Project 4 - Dashboard Health Check",
  "Module": "Log Activity - Stale Alert" or "Log Activity - Not Stale",
  "Status": "Warning" or "Success",
  "Record ID": "",
  "Details": "Stale data detected — check diff values" or "Health check ran, all sources current",
  "Duration (ms)": 0,
  "Execution ID": <chip if available, else blank>
}
```

`Duration (ms)` is hardcoded to `0`, consistent with Project 1's still-open, unresolved item — not solved here, deliberately deferred rather than solved inconsistently across projects.

## 4. Testing Before Go-Live

Run the full sequence from the Test Plan before considering this live:

1. **Clean-state run** with real (non-backdated) data — confirm Not Stale fires, Log Activity records a Success row with real Details text (not a placeholder — the exact Project 2 failure mode, directly re-verified here).
2. **Backdate one source row** (e.g. Contacts' most recent Date Added, 14+ days back) — confirm Stale fires, Error Handler webhook receives the four diff values, Telegram delivers a message to the coordinator chat, and Log Activity records a Warning row.
3. **Revert the backdated row** and confirm the sheet returns to its correct test state.
4. **Turn the Error Handler scenario back off** after testing, to respect the free-tier 2-scenario cap.

## 5. Known Open Items (carried forward, not resolved by this project)

- **The staleness check is tab-level, not per-record.** It confirms each source tab has received *some* recent activity, not that every individual client's row is current — it always evaluates the single newest row per tab. A stale record sitting alongside recently-added ones will not trigger an alert. This is the intended scope (catching a dead pipeline, not auditing every record), but worth stating plainly rather than letting "no alert" be read as "everything's current." See SDD §4.5.

- `Duration (ms)` hardcoded to `0` across all Log Activity calls — same open item from Project 1, still unresolved as of Project 4.
- Staleness thresholds (7 day / 3 day) are a starting business assumption, not derived from real operating data — worth revisiting once the scenario has run against real usage for a few weeks.
- Gmail/Outlook documentation split for Project 1 — still deferred to after Project 5 per the standing decision.

## 6. Rollback

If the Health Check scenario needs to be disabled: turn off the Schedule trigger or deactivate the scenario entirely in Make.com. The Dashboard_Summary tab and its charts are independent of the Health Check scenario and continue functioning normally — disabling the health check only removes the staleness-alert layer, not the dashboard itself.
