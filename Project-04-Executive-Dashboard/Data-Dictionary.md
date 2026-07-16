# Data Dictionary
## Project 4: Executive Dashboard

**BrightFlow Digital Operations System (BDOS)**
Status: Draft
Repo path: `Project-04-Executive-Dashboard/documentation/Data-Dictionary.md`

---

## 1. Source Tabs (Read-Only for This Project)

### 1.1 Contacts (BrightFlow CRM)

| Field | Type | Format notes | Used by |
|---|---|---|---|
| Name | Text | Plain | — |
| Email | Text | Plain | — |
| Company | Text | Plain, join key across Deals/Onboarding_Status | Active client count, all company-level grouping |
| Category | Text | Comma-separated tags (e.g. "Web, Content") | Not aggregated in v1 |
| Score | Number | Plain integer | Not aggregated in v1 |
| Date Added | Date | **Quoted string**, e.g. `"2026-06-15"` | Client tenure calculations, if added later |
| Timestamp (added post-build) | Datetime | **Quoted string**, underlying format `YYYY-MM-DD HH:mm:ss` (space-separated, no `T`/`Z`/milliseconds — different shape from Onboarding_Status/Meeting_Tasks' ISO timestamps). Written by an Apps Script trigger: records the first time Date Added becomes non-null, never overwritten on later edits or accidental clears. Added specifically to break same-day ordering ties that Date Added's date-only granularity couldn't resolve. | Health check Search Rows sort, epoch_contacts |

### 1.2 Deals (BrightFlow CRM)

| Field | Type | Format notes | Used by |
|---|---|---|---|
| Company | Text | Plain, join key | Pipeline breakdown, win rate |
| Stage | Text | Plain — `Open`, `Closed Won`, `Lost` (confirmed during Project 4 build; "Lost" is used, not "Closed Lost" as originally planned) | Pipeline by stage, win rate |
| Estimated Value | Number | Plain integer, no currency symbol | Total pipeline value |
| Category | Text | Comma-separated tags | Not aggregated in v1 |
| Score | Number | Plain integer | Not aggregated in v1 |
| Date Opened | Date | **Quoted string**, e.g. `"2026-06-15"` | Not aggregated in v1; available for future trend charts |
| Timestamp (added post-build) | Datetime | **Quoted string**, underlying format `YYYY-MM-DD HH:mm:ss`. Same pattern and same reason as Contacts.Timestamp above — sticky, first-write-only, added to break same-day ordering ties. | Health check Search Rows sort, epoch_deals |

### 1.3 Onboarding_Status (BDOS Automation Log)

| Field | Type | Format notes | Used by |
|---|---|---|---|
| Timestamp | Datetime | **Quoted string when read via Make's Search Rows module** — underlying value is ISO 8601 (`"2026-07-15T09:15:00.000Z"`), but displays as `"July 15, 2026 5:15 PM"` in the Make UI. Confirmed quoted during Project 4 build; previously assumed clean. Requires quote-stripping before parsing, same as the fields below. | Health check (most recent row) |
| Client Name | Text | Plain, individual contact name — not Company | Row identification only |
| Submission Date | Datetime | Plain ISO 8601 | Duplicate-client disambiguation (per Project 2) |
| Deal Reference | Text | Plain, matches Deals.Company | Join key back to Deals/Contacts |
| Onboarding Tier | Text | **Quoted string**, e.g. `"premium"`, `"standard"` | Not aggregated in v1; available for tier-based breakdowns |
| Checklist Items | Text | Plain, comma-separated list | Not aggregated in v1 |
| Folder Link | URL | Plain | Not used |
| Welcome Email Sent | Boolean | Plain `TRUE`/`FALSE` | Not aggregated in v1 |
| Status | Text | **Quoted string**, e.g. `"in_progress"`, `"completed"` | Onboarding status breakdown |

### 1.4 Meeting_Tasks (BDOS Automation Log)

| Field | Type | Format notes | Used by |
|---|---|---|---|
| Timestamp | Datetime | **Quoted string when read via Make's Search Rows module**, same as Onboarding_Status.Timestamp above — underlying value is ISO 8601, displays formatted in the UI. Requires quote-stripping before parsing. | Health check (most recent row) |
| Client | Text | Plain, matches Deals.Company | Join key |
| Meeting Date | Date | Plain, `M/D/YYYY` | Not aggregated in v1 |
| Task Description | Text | Plain | Not aggregated in v1 |
| Owner | Text | Plain | Not aggregated in v1; available for per-owner load in future iteration |
| Due Date | Date | Plain, `M/D/YYYY` | Not aggregated in v1 |
| Status | Text | **Plain**, unquoted — e.g. `Open`, `Completed`. Confirmed different from Onboarding_Status.Status, which is quoted. | Task completion rate |

## 2. New Fields — Dashboard_Summary Tab

| Field | Type | Derivation |
|---|---|---|
| Pipeline Value — Open | Number | `SUMIFS(Deals!C:C, Deals!B:B, "Open")` |
| Pipeline Value — Closed Won | Number | `SUMIFS(Deals!C:C, Deals!B:B, "Closed Won")` |
| Pipeline Value — Closed Lost | Number | `SUMIFS(Deals!C:C, Deals!B:B, "Closed Lost")` |
| Win Rate | Percent | `COUNTIFS(Deals!B:B,"Closed Won") / (COUNTIFS(Deals!B:B,"Closed Won") + COUNTIFS(Deals!B:B,"Closed Lost"))` |
| Active Client Count | Number | `COUNTA(UNIQUE(Contacts!C2:C))` |
| Onboarding — In Progress | Number | `COUNTIFS(Onboarding_Status!I:I, """in_progress""")` |
| Onboarding — Completed | Number | `COUNTIFS(Onboarding_Status!I:I, """completed""")` |
| Task Completion Rate | Percent | `COUNTIFS(Meeting_Tasks!G:G,"Completed") / COUNTA(Meeting_Tasks!G2:G)` |
| Last Refreshed | Datetime | `NOW()`, displayed for user confidence the tab is live, not a static export |

## 3. New Fields — Health Check Scenario (internal, not sheet-facing)

| Variable | Type | Purpose |
|---|---|---|
| `contacts_last_ts` | Datetime | Most recent Contacts row timestamp, resolved via Set multiple variables |
| `deals_last_ts` | Datetime | Most recent Deals row timestamp |
| `onboarding_last_ts` | Datetime | Most recent Onboarding_Status row timestamp |
| `meeting_tasks_last_ts` | Datetime | Most recent Meeting_Tasks row timestamp |
| `is_stale` | Boolean | Router condition result — true if any tab exceeds its staleness threshold (see SDD §4.3) |

## 4. Cross-Reference: Quoted vs. Plain Fields

A single table for quick reference during build, since inconsistency here was the exact class of bug that surfaced in Project 3 — and turned out to be broader than originally scoped in Project 4:

| Tab | Field | Quoted? | Underlying format |
|---|---|---|---|
| Contacts | Date Added | Yes | `YYYY-MM-DD` (date only) |
| Contacts | Timestamp (added post-build) | Yes | `YYYY-MM-DD HH:mm:ss` |
| Deals | Date Opened | Yes | `YYYY-MM-DD` (date only) |
| Deals | Timestamp (added post-build) | Yes | `YYYY-MM-DD HH:mm:ss` |
| Onboarding_Status | Onboarding Tier | Yes | text |
| Onboarding_Status | Status | Yes | text |
| Onboarding_Status | Timestamp | Yes | `YYYY-MM-DDTHH:mm:ss.SSSZ` (ISO 8601) |
| Meeting_Tasks | Status | No | text |
| Meeting_Tasks | Timestamp | Yes | `YYYY-MM-DDTHH:mm:ss.SSSZ` (ISO 8601) |

**Lesson carried forward:** don't assume a field is clean just because it's a Timestamp column, and don't assume two Timestamp columns share a format just because they're both datetimes. Contacts/Deals' new Timestamp columns and Onboarding_Status/Meeting_Tasks' Timestamp columns are all quoted, but use two genuinely different underlying formats (space-separated vs. ISO-with-T-and-Z) — each needs its own `parseDate` format string, confirmed individually rather than assumed shared.

## 5. New Fields — Chart Support (added during build)

| Field | Type | Derivation | Purpose |
|---|---|---|---|
| Completed Task Count | Number | `COUNTIFS(Meeting_Tasks!G:G,"Completed")` | Task Completion chart — a single percentage doesn't render as a column/donut chart on its own |
| Open Task Count | Number | `COUNTIFS(Meeting_Tasks!G:G,"Open")` | Task Completion chart |

## 6. Internal Variables — Health Check Scenario (final, as built)

Supersedes the originally planned single-pass timestamp variables — the real build required an intermediate epoch-conversion step, split across two modules:

| Variable | Type | Module | Purpose |
|---|---|---|---|
| `epoch_contacts` | Number | Set multiple variables (epoch) | Contacts' new Timestamp column (not Date Added — post-build fix for same-day ordering ties), quote-stripped, parsed as `YYYY-MM-DD HH:mm:ss`, converted to Unix epoch |
| `epoch_deals` | Number | Set multiple variables (epoch) | Deals' new Timestamp column (not Date Opened), same treatment |
| `epoch_onboarding` | Number | Set multiple variables (epoch) | Onboarding_Status' most recent Timestamp, quote-stripped, parsed against real ISO format, converted to epoch |
| `epoch_meeting_tasks` | Number | Set multiple variables (epoch) | Meeting_Tasks' most recent Timestamp, same treatment |
| `epoch_now` | Number | Set multiple variables (epoch) | Current time, converted to epoch the same way, for a consistent basis of comparison |
| `diff_contacts` | Number | Set multiple variables (diff) | `epoch_now - epoch_contacts`, seconds |
| `diff_deals` | Number | Set multiple variables (diff) | `epoch_now - epoch_deals`, seconds |
| `diff_onboarding` | Number | Set multiple variables (diff) | `epoch_now - epoch_onboarding`, seconds |
| `diff_meeting_tasks` | Number | Set multiple variables (diff) | `epoch_now - epoch_meeting_tasks`, seconds |

The originally planned `is_stale` boolean variable was dropped — the Router's native OR-rule filter UI reads the four `diff_` values directly, avoiding the inline formula parsing issues encountered when an `is_stale` computation was attempted directly.
