# Solution Design Document — Project 5: Automation Monitoring System

**Project:** BrightFlow Digital Operations System (BDOS)
**Status:** Final — reflects the built system

## 1. Architecture Overview

Project 5 is a read layer, not a wrapper. It sits beside the four production scenarios and the two shared scenarios, reading their output from BDOS Automation Log. Log Activity received two scoped edits (Duration ms calculation, quote-stripping); Error Handler is fully untouched.

Two new pieces:

- **BDOS — Health Check (Monitoring)**: a scheduled Make scenario running every 30 minutes.
- **Monitoring_Summary**: a new tab in BDOS Automation Log, built with native Sheets formulas reading Activity_Log and Error_Log directly.

### Architecture decision: read, don't wrap

Log Activity and Error Handler have run since Project 1. Extending them ties Project 5's build risk to infrastructure Projects 1–4 depend on right now. A monitoring layer that reads Activity_Log and Error_Log after the fact — without touching either scenario's internal logic beyond the two scoped Log Activity edits — keeps that infrastructure stable. This was confirmed as the right call once Log Activity was found to be a native Google Sheets Add a Row module, not raw HTTP — meaning the quote-wrapping bug traced further upstream, to Projects 1–4's own hand-typed JSON webhook calls, not to Log Activity itself. Three options were weighed for fixing that (retrofit all four callers now; leave Log Activity untouched and patch only in Sheets formulas; fix it once in Log Activity's webhook parsing). The third was chosen: it fixes the problem for every future consumer of Activity_Log, stays inside the one scenario Project 5 already had reason to touch, and doesn't reopen the "touch four live production scenarios" scope question the BRD deliberately deferred to Version 2.

## 2. Component Breakdown

### 2.1 BDOS — Health Check (Monitoring)

Trigger: Scheduled, every 30 minutes — tighter than Project 4's daily cadence, chosen so the "catch it within one cycle" success metric stays meaningful rather than hollow.

Steps:
1. Search Rows against Monitoring_Summary, all 4 project rows.
2. Iterator, one row per project.
3. Router, three filtered branches:
   - **Critical Stale**: Status = Critical.
   - **Error Spike**: Errors (24h) > 3.
   - **Duration Anomaly**: Duration Status = Anomaly (current run more than 2× the trailing 7-day average for that project).
4. Telegram — Send a Message on each matched branch, naming the specific project and the specific value that crossed the threshold. A project can match more than one branch in the same run; each fires its own alert.
5. Warning-tier staleness generates no alert at all — visible only in Monitoring_Summary's Status column. This keeps alerts meaningful: a warning is a heads-up seen on a voluntary check-in, a critical or an anomaly is worth interrupting for.
6. Add a Row (self-log), placed immediately after Search Rows, before the Iterator — fires exactly once per 30-minute cycle regardless of Router outcome, so the monitor's own uptime is visible in the same log it reads.

### 2.2 BDOS — Log Activity (modified)

Two changes, both scoped narrowly:

**Timestamp fix.** Traced to a hand-typed literal in the Add a Row module's own field template (`"YYYY-MM-DD HH:mm:ss"`, quotes included as characters, not data). Fixed by removing the quote marks directly from the template — no variable needed.

**Quote-stripping for all other incoming fields.** A Set multiple variables module immediately after the webhook trigger strips literal quote characters (`replace({{field}}; "\""; "")`) from Project, Scenario, Module, Status, Record ID, Details, and Execution ID before Add a Row writes them.

**Duration (ms) — real calculation.** A `start_time` variable is set at scenario entry, mapped to Make's `now` function. A `calculated_duration` variable, set immediately before Add a Row, computes elapsed time using `parseDate` on both sides of the subtraction:

```
parseDate(now; "YYYY-MM-DDThh:mm:ss") - parseDate(start_time; "YYYY-MM-DDThh:mm:ss")
```

This was not the first formula tried. The build initially assumed Sheets-style date math (a day-fraction difference requiring a ×86,400,000 multiplier) — incorrect for Make. A theorized "variable type" setting on Set Variable modules (Text vs. Date) was raised and confirmed not to exist in Make's UI at all. The actual issue was that `start_time`, despite being correctly mapped to the `now` function chip, was being read back downstream as a formatted display string rather than a live date object — confirmed when `formatDate()` on the raw value threw a "not a valid date" error. `parseDate()` resolved it by re-parsing that string into a genuine date before the subtraction runs. This calculation reflects Log Activity's own brief internal processing time only — it does not measure the calling project's actual step duration, which is Version 2 scope.

**Explicitly out of scope:** Error Handler was left completely unmodified. It likely carries the same quote-wrapping issue Activity_Log had, since it's written by the same class of caller, but opening it up wasn't part of what this project needed to touch — Monitoring_Summary's Sheets-side helper columns already work around it via Error_Log's existing parsed-timestamp column.

## 3. Data Flow

```
Project 1–4 scenarios
      │
      ▼
BDOS — Log Activity (writes Activity_Log: real Duration ms, quote-stripped fields)
BDOS — Error Handler (writes Error_Log, unchanged)
      │
      ▼
BDOS — Health Check (Monitoring) reads both, on a 30-minute schedule via Monitoring_Summary
      │
      ├─→ Telegram alert (critical staleness / error spike / duration anomaly only)
      └─→ writes its own "health check ran" row to Activity_Log

Monitoring_Summary tab reads Activity_Log + Error_Log directly (native formulas, always live)
```

## 4. Timestamp and Duration Handling

Timestamps and durations in Activity_Log were both found to be quote-wrapped literal text, not just text-formatted-looking values — `DATEVALUE`/`VALUE` failed outright rather than silently misbehaving. Fixed with helper columns using `ARRAYFORMULA` plus `SUBSTITUTE` (stripping the literal quote character) before `DATEVALUE`/`TIMEVALUE` or `VALUE` conversion, guarded with `IF(A2:A="","",...)` so blank rows below the data don't throw errors into the whole column:

- **Activity_Log column J (`Timestamp_Parsed`)**: parses column A.
- **Activity_Log column K (`Duration_Parsed`)**: parses column H (confirmed as the actual Duration column — not column C, which was the original, incorrect assumption based on Data Dictionary convention rather than the live sheet).
- **Error_Log column J**: already existed as a parsed timestamp column prior to this project; no new helper column was needed there.

## 5. Staleness Windows (Per-Project)

| Project | Expected frequency | Warning window | Critical window |
|---|---|---|---|
| Project 1 — Client Intake | 40–60 leads/month, roughly 1–2/day | 12 hours | 24 hours |
| Project 2 — Client Onboarding | New client starts, sparse and lumpy | 3 days | 7 days |
| Project 3 — AI Operations Assistant | Meeting-driven, several/week | 2 days | 5 days |
| Project 4 — Executive Dashboard | Daily Health Check by design | 24 hours | 48 hours |

These are starting assumptions, the same caveat Project 4 documented for its own thresholds — not derived from real operating data yet.

## 6. Error Handling

Retry directive on Health Check itself: 2 attempts, 1 minute apart, Store Incomplete Executions enabled — same settings as every prior BDOS scenario. On exhaustion, Health Check routes to the shared Error Handler, same as any other project, so a broken monitor doesn't fail silently in the one place meant to catch silent failures.

## 7. Free-Tier Constraint

Log Activity, Health Check, and Error Handler together exceed the two-active-scenario Make free-tier limit. Log Activity and Health Check stay active by default; Error Handler toggles on only for failure-path testing, the same pattern used since Project 3. Stated plainly in the Deployment Guide rather than left to be discovered at build time.

## 8. Monitoring Boundary (Stated Explicitly, Per Project 4's Precedent)

This system checks three things: activity presence, error rate, and duration anomalies relative to a project's own baseline. It does not verify that logged data is correct — that a step marked complete was actually done correctly. That line stays exactly where Project 4 drew it for its own Health Check.
