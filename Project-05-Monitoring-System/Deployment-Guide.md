# Deployment Guide — Project 5: Automation Monitoring System

## 1. Prerequisites

- Access to BDOS Automation Log Google Sheet, with edit rights to add the Monitoring_Summary tab and helper columns in Activity_Log.
- Existing Telegram bot and coordinator chat ID from Projects 1–4.
- Make.com account with the two-active-scenario free-tier limit still in effect.
- Existing BDOS — Log Activity and BDOS — Error Handler scenarios, live. Error Handler stays fully unmodified; Log Activity receives this deployment's two edits.

## 2. Deployment Sequence

1. **Add Monitoring_Summary tab** to BDOS Automation Log. Build formulas per the Data Dictionary. Confirm actual column layout in Activity_Log and Error_Log against real headers before writing any formula — column letters do not necessarily match documentation convention.
2. **Add helper columns** in Activity_Log: `Timestamp_Parsed` (column J) and `Duration_Parsed` (column K), both `ARRAYFORMULA`-based, stripping quote-wrapped text before parsing. Confirm Error_Log's own `Timestamp_Parsed` (column J) already exists before adding a redundant one.
3. **Edit BDOS — Log Activity**, in this order:
   - Fix the Timestamp field directly in the Add a Row module's template — remove literal quote characters from the hand-typed format string.
   - Add a **Set multiple variables** module immediately after the webhook trigger, stripping quote characters from every other incoming field (Project, Scenario, Module, Status, Record ID, Details, Execution ID) via `replace({{field}}; "\""; "")`.
   - Add a `start_time` Set Variable at scenario entry, mapped to Make's `now` function (confirm it resolves as an actual function chip, not typed text).
   - Add a `calculated_duration` Set Variable immediately before Add a Row, using `parseDate` on both sides of the subtraction to guarantee true date objects before the math runs — Make's raw date subtraction was unreliable once a value had already round-tripped through a variable as a formatted string.
   - Update Add a Row's Duration (ms) mapping to `calculated_duration`, and Details to the corresponding cleaned variable.
   - Test with a single manual execution before touching anything else — this scenario is shared infrastructure all four production projects depend on.
4. **Build BDOS — Health Check (Monitoring)** as a new scenario:
   - Scheduled trigger, 30-minute interval.
   - Search Rows against Monitoring_Summary (all 4 project rows).
   - Iterator, one row per project.
   - Router: three branches — Critical Stale (Status = Critical), Error Spike (Errors 24h > 3), Duration Anomaly (Duration Status = Anomaly).
   - Telegram — Send a Message on each branch, naming the specific project and specific value that crossed the threshold.
   - Add a Row (self-log), placed immediately after Search Rows — before the Iterator — so it fires exactly once per cycle regardless of Router outcome.
   - Retry directive: 2 attempts, 1 minute apart, Store Incomplete Executions enabled, routed to Error Handler on exhaustion.

## 3. Free-Tier Scenario Management

With Health Check added, BrightFlow has three scenarios (Log Activity, Health Check, Error Handler) competing for two active slots.

- **Keep active by default:** BDOS — Log Activity (called constantly by all four production scenarios) and BDOS — Health Check (needs its own schedule).
- **Toggle on for testing only:** BDOS — Error Handler, activated during failure-path tests, same pattern as Projects 1–4.
- State this limitation plainly in the project README — it's a real constraint of building on the free tier.

## 4. Testing Checklist

Run all 12 test cases from the Test Plan, in this order: TC-01 and TC-02 first (Log Activity changes, since everything downstream depends on Duration and Details being correct), then TC-11 (timestamp parsing) before any threshold-based test, since a parsing bug would produce false results in TC-03 through TC-08.

## 5. Rollback Plan

- Log Activity changes: export the pre-edit scenario blueprint before editing, so the Duration/Details/Timestamp changes can be reverted without touching any of the four production scenarios that call it.
- Health Check: fully additive, disable the scenario to roll back with zero impact on existing infrastructure.
- Monitoring_Summary and its Activity_Log helper columns: additive only, safe to delete without affecting any existing scenario.
