# Business Requirements Document — Project 5: Automation Monitoring System

**Project:** BrightFlow Digital Operations System (BDOS)
**Company:** BrightFlow Digital
**Status:** Final — reflects the built system

---

## 1. Purpose

BrightFlow Digital runs four live automations: intake, onboarding, an AI operations assistant, and an executive dashboard. None of them report on themselves. When Log Activity or Error Handler misfires, or when a scenario silently stops running, nobody at BrightFlow finds out until a client asks why a step never happened. This document defines a fifth project that closes that gap: a monitoring layer over the four existing systems.

## 2. Background

Every prior BDOS project writes to a shared Google Sheet, BDOS Automation Log, through two shared scenarios: BDOS — Log Activity and BDOS — Error Handler. Both scenarios had run unmodified since Project 1. That track record was real, but untested from the outside — nothing confirmed the log itself stayed healthy, caught a scenario that stopped firing, or told the BrightFlow team about a failure faster than a client complaint does.

The Company Profile scopes BrightFlow at 6 people, 8–10 active clients, and 40–60 leads a month. At that volume, a missed onboarding step or a dropped intake reply reaches a client before anyone at BrightFlow notices a pattern. This project treats that lag as the core operational problem, not the automation failures themselves — those are Project 1 through 4's job to run correctly. Project 5's job is to catch it when they don't.

## 3. Problem Statement

BrightFlow has no visibility into its own automation layer. A scenario can stop triggering, an API can start failing silently, or a log entry can go missing, and the first signal reaching the team is a client asking why they never heard back. There is no dashboard, alert, or scheduled check confirming the four production systems are still doing what they're supposed to.

## 4. Objectives

1. Detect when any of the four production scenarios stops producing expected log activity within a defined, per-project window.
2. Detect error-rate spikes in Error_Log that a single Telegram alert wouldn't surface as a pattern.
3. Detect duration anomalies — a project's run taking meaningfully longer than its own recent baseline.
4. Give the BrightFlow team a single place to check system health, rather than five separate sheets.
5. Wire real Duration (ms) timing into the shared Log Activity webhook, replacing the hardcoded zero that had persisted since Project 1.
6. State plainly, in the project's own documentation, what this monitoring system catches and what it doesn't — following the precedent Project 4's Health Check set.

## 5. Scope

**In scope:**
- A new Make.com scenario, BDOS — Health Check (Monitoring), reading Activity_Log and Error_Log on a schedule and evaluating them against defined health rules.
- Telegram alerting when a critical-tier rule fails, reusing the existing bot and coordinator chat.
- A monitoring summary view, Monitoring_Summary, built with native Sheets formulas reading the shared log — not a Make scenario recomputing it.
- A scoped edit to BDOS — Log Activity: real Duration (ms) calculation, and quote-stripping for every incoming field (Timestamp, Details, and others), fixing a data-quality issue that surfaced during this project's own build.
- Documentation stating explicitly what "monitoring" means here: activity presence, error-rate, and duration anomalies — not correctness of what was logged.

**Out of scope:**
- Retrofitting real, step-level Duration (ms) into Projects 1–4's individual logging calls. Each of those scenarios calls Log Activity as a black box; changing what they send it means editing four live, shipped scenarios. Deferred to a Version 2 pass. Log Activity's own calculation is now real and correct — it measures Log Activity's own brief processing time, not the calling project's actual step duration.
- Any fix to Error Handler, including the same quote-wrapping issue Activity_Log had. Error_Log likely carries it too; Monitoring_Summary's Sheets-side helper columns already work around it, so nothing is broken, but the underlying scenario wasn't touched. Deferred alongside the Version 2 retrofit.
- Verifying that logged data is itself correct (e.g., that an onboarding step that logged as complete was actually done correctly). This system confirms the log is being written to, not that every entry reflects reality — the same distinction Project 4 drew for its Health Check.

## 6. Stakeholders

- BrightFlow operations team (6-person agency): primary users of the health summary and Telegram alerts.
- BrightFlow's clients: indirect beneficiaries — the whole point is a failure reaching the team before it reaches them.

## 7. Functional Requirements

| ID | Requirement |
|----|-------------|
| FR-1 | System checks Activity_Log for recent entries from each of the four production scenarios on a defined schedule. |
| FR-2 | System flags a project as stale using a two-tier model — warning and critical — with thresholds set per project based on expected activity frequency (12h/24h, 3d/7d, 2d/5d, 24h/48h), not one blanket window. |
| FR-3 | System checks Error_Log for error-rate spikes above a defined threshold (3 errors/24h) within a rolling window. |
| FR-4 | System checks for duration anomalies — a project's most recent run exceeding 2× its own 7-day average. |
| FR-5 | System sends a Telegram alert, via the existing bot, only for critical-tier staleness, error-rate spikes, and duration anomalies. Warning-tier staleness is summary-only, to avoid alert fatigue. |
| FR-6 | System surfaces current health status in Monitoring_Summary, readable without opening Make. |
| FR-7 | BDOS — Log Activity records real elapsed time in Duration (ms) instead of a hardcoded 0. |
| FR-8 | BDOS — Log Activity strips quote-wrapped characters from all incoming fields (Timestamp, Details, and others) before writing to Activity_Log. |

## 8. Non-Functional Requirements

- Stays within Make's free-tier two-active-scenario limit, consistent with every prior project's constraint. Log Activity and Health Check remain active by default; Error Handler toggles on for failure-path testing.
- Alerting latency: a failed check should reach Telegram within one scheduling cycle. Cycle set to 30 minutes, not the daily cadence Project 4 used, so this metric stays meaningful.
- No new third-party Marketplace add-ons introduced without a fallback identified first, per the Project 3 precedent.

## 9. Success Metrics

- A deliberately broken scenario (activity withheld, or a forced Error_Log spike) is caught and alerted on within one 30-minute monitoring cycle during testing.
- Duration (ms) reflects real, non-zero, plausible values for Log Activity's own processing time going forward.
- The health summary view answers "is everything still running?" in one glance, without cross-referencing five sheets manually.

## 10. Assumptions & Constraints

- Assumes Projects 1–4 continue running unmodified except for the single Log Activity edit described above.
- Assumes staleness windows are a starting assumption tuned from expected activity volume, not derived from months of real production data — the same caveat Project 4 documented for its own thresholds.
- Assumes Telegram remains the sole alert channel; no outbound email is planned for this project.
- Assumes Duration (ms) test data may need to be manually seeded for realistic anomaly testing, since production traffic won't generate meaningful step-level duration until Version 2.

## 11. Open Items Carried Into This Project

- Project 1's documentation still doesn't explain the Gmail/Outlook split — closed out after this project ships, not part of Project 5 itself.

## 12. Version 2 Roadmap

- Retrofit real, step-level Duration (ms) into Projects 1–4's individual logging calls, once each scenario can be safely touched outside a production window.
- Fix the same quote-wrapping issue in Error Handler that was found and fixed in Log Activity during this project.
