# Test Plan — Project 5: Automation Monitoring System

## 1. Test Scope

Covers the Health Check scenario, the modifications to Log Activity (Duration ms calculation, Details field fix, Timestamp template fix), and the Monitoring_Summary tab's formulas. Does not re-test Projects 1–4's own logic — only their interaction with the modified shared scenario.

## 2. Test Cases

| ID | Scenario | Steps | Expected Result |
|---|---|---|---|
| TC-01 | Duration (ms) populates correctly | Trigger Log Activity directly (webhook test or a real caller) | Duration (ms) in Activity_Log is a real, small positive number reflecting Log Activity's own processing time, not 0 |
| TC-02 | Details field carries real value | Trigger a call to Log Activity with a specific detail string | Details column shows the actual passed value, with no quote characters |
| TC-03 | Stale detection — Project 1 (12h/24h window) | Withhold Project 1 activity past 12h | Monitoring_Summary shows Warning status; no Telegram alert (warning tier is summary-only, confirmed by design) |
| TC-04 | Stale detection — Project 1, critical | Withhold Project 1 activity past 24h | Status flips to Critical; Telegram alert sent naming Project 1 and the specific threshold crossed |
| TC-05 | Stale detection — Project 2 (3d/7d window) | Withhold Project 2 activity past 7 days | Critical alert sent, correct project named |
| TC-06 | Error-rate spike | Force 4+ errors into Error_Log for one project within 24h | Telegram alert sent, type "Error Spike," correct project and count named |
| TC-07 | Error-rate under threshold | Log 2 errors for one project within 24h | No alert sent |
| TC-08 | Duration anomaly | Manually seed Activity_Log with a baseline set of Duration values, then one run at 2x+ that baseline | Monitoring_Summary flags Duration Status as Anomaly; Telegram alert sent, type "Duration Anomaly," naming the project and how far above baseline |
| TC-09 | Health Check self-logging | Let Health Check run on schedule | A row appears in Activity_Log confirming the health check itself ran, regardless of whether any branch fired |
| TC-10 | Health Check scenario failure | Force the Health Check scenario itself to error (e.g., malformed Search Rows filter) | Retry fires per the 2-attempt/1-minute pattern; on exhaustion, Error Handler catches it and alerts, same as any other project |
| TC-11 | Timestamp parsing reliability | Inspect Activity_Log and Error_Log timestamp fields as read by Health Check | Confirms the parse → clean → convert-to-date chain produces correct comparisons, not silently wrong ones |
| TC-12 | Free-tier scenario limit | Attempt to run Health Check, Log Activity, and Error Handler as simultaneously active | Confirms which combination is safe within the two-scenario cap; documents the actual toggle sequence needed for a real demo |

## 3. Notes on Test Data

Duration (ms) values needed for TC-01 and TC-08 may require manual seeding into Activity_Log rows, since Log Activity's real calculation only reflects its own brief internal processing — not a calling project's actual step duration. A believable baseline plus one deliberately inflated row is sufficient to exercise the Duration Status anomaly logic without waiting on real production data.

## 4. Resolved Design Questions Reflected in This Plan

- Warning-tier staleness is summary-only, confirmed in TC-03: visible in Monitoring_Summary, no Telegram alert.
- Duration anomalies do alert via Telegram, confirmed in TC-08, consistent with critical staleness and error-rate spikes.
