# Project 5: Automation Monitoring System

**BrightFlow Digital Operations System (BDOS)**

Part of a five-project Make.com automation portfolio simulating a fictional digital agency. See the [root README](../README.md) for the full BDOS roadmap.

**Demo video:** https://youtu.be/kibsJQoQhXY

---

## The Problem

BrightFlow Digital runs four live automations — client intake, client onboarding, an AI operations assistant, and an executive dashboard. All four write to a shared log. None of them watch each other. If one goes quiet or starts failing, nobody at BrightFlow finds out until a client asks why they never heard back.

## The Solution

A monitoring layer over the other four projects, built without modifying how any of them work: **Monitoring_Summary**, a new tab built entirely on native Google Sheets formulas reading the shared log directly, plus **BDOS — Health Check (Monitoring)**, a Make.com scenario that runs every 30 minutes and only interrupts anyone when something crosses a critical threshold.

Like Project 4, this project deliberately keeps most of its logic in native Sheets formulas rather than Make — the summarizing and status math doesn't need automation, only the scheduled check and the alert do.

## Architecture

Two Google Sheets tabs feed the summary: **Activity_Log** and **Error_Log**, both part of the shared BDOS Automation Log used by every prior project. A single Make.com scenario, `BDOS — Health Check (Monitoring)`, reads the resulting **Monitoring_Summary** tab on a schedule and routes to a Telegram alert only when a project is critically stale, spiking in errors, or running anomalously long.

See `diagrams/Project-05-Architecture-Diagram.svg`, `diagrams/Project-05-Workflow-Diagram.svg`, and `diagrams/Project-05-Data-Flow-Diagram.svg` for full visual detail.

## What This Demonstrates

- **Reading shared infrastructure without touching it** — Health Check depends entirely on Activity_Log and Error_Log's existing output. Error Handler was left completely unmodified; Log Activity received one narrow, deliberate edit rather than a rewrite.
- **Per-project thresholds instead of one blanket rule** — Client Intake and Client Onboarding have genuinely different activity rhythms, so each project gets its own staleness window rather than a single threshold that would either cry wolf or miss real problems.
- **Alert design that avoids fatigue** — a warning tier exists and is visible on the summary tab, but only critical conditions page anyone. Not every signal deserves an interruption.
- **Fixing a root cause once it surfaced, not just its symptom** — Timestamp, Details, and Duration (ms) were all arriving quote-wrapped from upstream hand-typed JSON. Since Log Activity was already being edited for the Duration fix, the same quote-stripping logic was applied to every incoming field in that one pass, rather than patched field-by-field as each symptom showed up.
- **Honest scope, documented plainly** — Duration Status reads "No Data" until a real 7-day baseline exists, and the docs say so directly rather than implying the feature is fully live from day one.

## Documentation

| Document | Purpose |
|---|---|
| [BRD](documentation/BRD.md) | Business requirements and objectives |
| [SDD](documentation/SDD.md) | System design and architecture decisions |
| [Data Dictionary](documentation/Data-Dictionary.md) | Every field used, source, and format |
| [Test Plan](documentation/Test-Plan.md) | Test cases and confirmed results |
| [Build Guide](documentation/Build-Guide.md) | Step-by-step build reference, including the full deviations log |
| [Deployment Guide](documentation/Deployment-Guide.md) | Setup instructions written from the tested build |
| [Demo Script](documentation/Demo-Script.md) | Video script and production notes |

## Known Open Items

- Duration (ms) is now calculated correctly within Log Activity itself, but Projects 1–4 still call it as a black box and don't send step-level timing of their own — retrofitting that is Version 2 scope.
- Error_Log likely carries the same quote-wrapping issue Activity_Log had. Monitoring_Summary's helper columns already work around this, but Error Handler itself wasn't edited to fix the underlying cause — deferred alongside the Version 2 retrofit.
- Staleness windows per project are a starting assumption, not derived from real operating data, consistent with the same caveat Project 4 documented for its own thresholds.
- The free-tier, two-active-scenario limit means Error Handler toggles on only for failure-path testing, the same pattern used since Project 3.

## Stack

Google Sheets (native formulas) · Make.com (Schedule, Search Rows, Iterator, Router, Set Variable, Add a Row, Retry) · Telegram Bot API
