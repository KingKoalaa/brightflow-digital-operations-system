# Data Dictionary — Project 5: Automation Monitoring System

## Activity_Log (existing tab, three fields modified, two helper columns added)

| Field | Column | Type | Notes |
|---|---|---|---|
| Timestamp | A | String (display) | Existing. Was hand-typed with literal quote marks in Log Activity's Add a Row template — fixed by removing the quotes directly from the template field, not via a variable. |
| Project | B | String | Existing, unmodified. |
| Scenario | C | String | Existing. Quote-stripped by this project's Set multiple variables fix, same as every other incoming field. |
| Module | D | String | Existing. Quote-stripped. |
| Status | E | String | Existing. Quote-stripped. |
| Record ID | F | String | Existing. Quote-stripped. |
| Details | G | String | **Modified by Project 5.** Was returning placeholder/quote-wrapped text instead of real values. Fixed via the Set multiple variables quote-stripping module. |
| Duration (ms) | H | Number | **Modified by Project 5.** Was hardcoded 0 since Project 1. Now calculated via `start_time` (set at scenario entry) and `parseDate`-based elapsed-time math at write time. Measures Log Activity's own brief internal processing, not the calling project's step duration — real step-level timing across Projects 1–4 is Version 2 scope. |
| Execution ID | I | String | Existing. Quote-stripped. |
| Timestamp_Parsed | J | Date (helper) | **Added by Project 5.** `ARRAYFORMULA` + `SUBSTITUTE`/`DATEVALUE`/`TIMEVALUE` chain, converting quote-wrapped text timestamps into true dates for comparison logic. |
| Duration_Parsed | K | Number (helper) | **Added by Project 5.** `ARRAYFORMULA` + `SUBSTITUTE`/`VALUE` chain, converting quote-wrapped text durations into true numbers. |

## Error_Log (existing tab, unmodified)

| Field | Column | Type | Notes |
|---|---|---|---|
| Timestamp | A | String (display) | Existing. |
| Project | B | String | Existing. |
| Scenario | C | String | Existing. |
| Error Type | D | String | Existing. |
| Error Message | E | String | Existing — newline-stripped per Project 2's fix. |
| Retry Count | F | Number | Existing. No Duration field exists in Error_Log. |
| Resolution | G | String | Existing. |
| Record ID | H | String | Existing. |
| Execution ID | I | String | Existing. |
| Timestamp_Parsed | J | Date (helper) | Pre-existing — confirmed already present, not added by this project. Used by Monitoring_Summary's error-count formulas. |

Error_Log likely carries the same quote-wrapping issue Activity_Log had, since it's written by the same class of caller. Not fixed in this project — Error Handler was left explicitly untouched (see BRD Section 5). Monitoring_Summary's formulas already read Error_Log successfully via its existing Timestamp_Parsed column.

## Monitoring_Summary (new tab)

| Field | Column | Type | Formula basis |
|---|---|---|---|
| Project Name | A | String | Static list of four project identifiers, confirmed matching Activity_Log's Project column values exactly. |
| Last Activity Timestamp | B | Date | `MAX(FILTER(Activity_Log!J:J, Activity_Log!B:B=A2))` — reads the parsed timestamp helper column. |
| Status | C | String (Active/Warning/Critical) | Per-project two-tier comparison against `NOW()`: 12h/24h (Project 1), 3d/7d (Project 2), 2d/5d (Project 3), 24h/48h (Project 4). |
| Errors (24h) | D | Number | `COUNTIFS(Error_Log!B:B, A2, Error_Log!J:J, ">"&(NOW()-1))` |
| Avg Duration (ms), 7d | E | Number | `IFERROR(AVERAGEIFS(Activity_Log!K:K, Activity_Log!B:B, A2, Activity_Log!J:J, ">"&(NOW()-7)), 0)` — reads the parsed duration helper column. Returns 0 (displayed as "No Data" in F) until real duration values exist for a project. |
| Duration Status | F | String (Normal/Anomaly/No Data) | Current row's parsed Duration vs. 2× the 7-day average, via `INDEX`/`MATCH` against the most recent matching row. |

## Telegram Alert Payload (Health Check → existing bot)

| Field | Type | Notes |
|---|---|---|
| Alert Type | String | "Critical Stale," "Error Spike," or "Duration Anomaly." Warning-tier staleness does not generate a payload at all — summary-only, per FR-5. |
| Project | String | Which of the four production projects triggered it. |
| Detail | String | Specific value that crossed the threshold (e.g., last activity timestamp for staleness, error count for spikes). |
