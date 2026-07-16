# Project 4: Executive Dashboard

**BrightFlow Digital Operations System (BDOS)**

Part of a five-project Make.com automation portfolio simulating a fictional digital agency. See the [root README](../README.md) for the full BDOS roadmap.

**Demo video:** https://youtu.be/fXeZvX5rhnA

---

## The Problem

BrightFlow Digital's managers were compiling weekly status reports by hand — opening four different sheets, doing the math themselves, every week. The founder had no way to check pipeline health without interrupting someone else's work to ask for it.

## The Solution

A single live dashboard tab, `Dashboard_Summary`, built entirely on native Google Sheets formulas — pipeline value by stage, win rate, active client count, onboarding status breakdown, and task completion rate — plus a small Make.com scenario, **Dashboard Health Check**, that runs daily and confirms all four source tabs are still receiving activity, alerting via Telegram if one goes quiet.

Notably, this project uses **no AI model or Gemini call** — a deliberate departure from Projects 1-3. Not every automation problem needs an AI layer; this one needed the right formulas and one clean monitoring check on top.

## Architecture

Two Google Sheets files hold the data: **BrightFlow CRM** (Deals, Contacts) and **BDOS Automation Log** (Onboarding_Status, Meeting_Tasks, Activity_Log, and the new Dashboard_Summary tab). A single Make.com scenario, `BDOS - Project 4 - Dashboard Health Check`, reads all four source tabs on a schedule and routes to either a clean log or a Telegram alert.

See `diagrams/Project-4-Architecture-Diagram.svg`, `diagrams/Project-4-Workflow-Diagram.svg`, and `diagrams/Project-4-Data-Flow-Diagram.svg` for full visual detail.

## What This Demonstrates

- **Cross-file data access in Google Sheets** — Deals and Contacts live in a separate file from the dashboard; direct cross-file `SUMIFS(IMPORTRANGE(...))` doesn't work in Sheets, resolved with local `IMPORTRANGE` helper tabs.
- **Reliable date/time handling in Make.com** — every timestamp field in this build came back as a quoted display string, not a true Date type. Getting real date math working required an explicit parse → clean → convert-to-epoch chain, confirmed field by field rather than assumed.
- **Judgment on when automation is the wrong tool** — the reporting logic lives in Sheets formulas, not a Make scenario, because that was the simpler, lower-risk way to meet the actual business need. The Make scenario exists only for the monitoring layer, where it's genuinely needed.
- **Honest scope, documented plainly** — the Health Check confirms a tab is still active, not that every individual record is current. That distinction is stated explicitly in the docs rather than left to be discovered by whoever relies on the alert.

## Documentation

| Document | Purpose |
|---|---|
| [BRD](documentation/BRD.md) | Business requirements and objectives |
| [SDD](documentation/SDD.md) | System design, including the full build-vs-plan reasoning |
| [Data Dictionary](documentation/Data-Dictionary.md) | Every field used, source, and format |
| [Test Plan](documentation/Test-Plan.md) | Test cases and confirmed results |
| [Build Guide](documentation/Build-Guide.md) | Step-by-step build reference, including the full deviations log |
| [Deployment Guide](documentation/Deployment-Guide.md) | Setup instructions written from the tested build |
| [Demo Script](documentation/Demo-Script.md) | Video script and production notes |

## Known Open Items

- Staleness thresholds (7 days / 3 days) are a starting assumption, not derived from real operating data.
- `Duration (ms)` in Log Activity calls remains hardcoded to `0`, consistent with the still-open item from Project 1.
- The staleness check is tab-level, not per-record — see SDD §4.5 for the full explanation.

## Stack

Google Sheets (native formulas, IMPORTRANGE, Apps Script) · Make.com (Search Rows, Set Multiple Variables, Router, HTTP, Retry) · Telegram Bot API
