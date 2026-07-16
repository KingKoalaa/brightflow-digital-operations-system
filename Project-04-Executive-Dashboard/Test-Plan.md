# Test Plan
## Project 4: Executive Dashboard

**BrightFlow Digital Operations System (BDOS)**
Status: Draft
Repo path: `Project-04-Executive-Dashboard/documentation/Test-Plan.md`

---

## 1. Test Data Prerequisite

All test cases below assume the test data set drafted during the pre-build audit is in place: four companies (Bramble & Oak, Northline Fitness, Vega Consulting, Coral & Pine) covering all three Deal stages, plus onboarding and task history for at least one completed and one in-progress client. Testing against the original single-client sample would only confirm the formulas run, not that they aggregate correctly across more than one match per category — that distinction is the point of this test plan.

## 2. Dashboard_Summary Formula Tests

| # | Test | Input state | Expected result | Pass criteria |
|---|---|---|---|---|
| T1 | Pipeline value — Open | 1 deal Open at 3200 | Open total = 3200 | Exact match |
| T2 | Pipeline value — Closed Won | 2 deals Closed Won (1500 + 4500) | Closed Won total = 6000 | Exact match |
| T3 | Pipeline value — Lost | 1 deal with Stage "Lost" at 2000 (confirmed real value is "Lost", not "Closed Lost") | Lost total = 2000 | Exact match — confirmed passing during build |
| T4 | Win rate | 2 Won, 1 Lost | Win rate = 66.7% (2 / 3) | Within 0.1% — confirmed passing during build |
| T5 | Active client count | 4 distinct companies in Contacts | Count = 4 | Exact match |
| T6 | Onboarding — In Progress | 2 Bramble & Oak rows, status `"in_progress"` | Count = 2 | Exact match, confirms quoted-string match works |
| T7 | Onboarding — Completed | 1 Coral & Pine row, status `"completed"` | Count = 1 | Exact match |
| T8 | Task completion rate | 7 total tasks, 2 Completed | Rate = 28.6% (2 / 7) | Within 0.1% |
| T9 | Last Refreshed | Any state | Cell shows current timestamp on sheet open/edit | Visually confirmed, not stale on reload |

## 3. Quoted-Field Regression Tests

Directly targets the Project 3-style bug class — confirming quoted fields match correctly rather than silently returning zero.

**Build note:** this turned out to apply more broadly than originally scoped. Onboarding_Status and Meeting_Tasks Timestamp fields were assumed clean at planning time but confirmed quoted during the actual build, requiring the same `replace()` treatment as Onboarding Tier/Status. See Data Dictionary §4 for the corrected full list.

| # | Test | Method | Pass criteria |
|---|---|---|---|
| T10 | Unquoted comparison fails as expected | Temporarily run `COUNTIFS(Onboarding_Status!I:I, "completed")` without escaped quotes | Returns 0 despite real matching rows existing — confirms the quote-escaping fix in T7 is necessary, not cosmetic |
| T11 | Escaped-quote comparison succeeds | Run the production formula from T7 | Returns correct non-zero count |
| T12 | Meeting_Tasks.Status confirmed unquoted | Run `COUNTIFS(Meeting_Tasks!G:G, "Completed")` without escaping | Returns correct count — confirms this field does NOT need the quote-escape treatment, preventing an over-correction bug |

## 4. Chart Tests

| # | Test | Expected result |
|---|---|---|
| T13 | Pipeline by Stage chart | Three bars (Open, Closed Won, Closed Lost) matching T1-T3 values |
| T14 | Task Completion chart | Two segments (Completed, Open) matching T8's underlying counts |
| T15 | Chart live-update | Add a new test Deal row → chart reflects new total without manual chart edit |

## 5. Dashboard Health Check Scenario Tests

**Build note:** T16-T20 below were executed against the real scenario. Clean-state run correctly routed to Not Stale with a Log Activity row recorded; a deliberate backdate of Contacts' Date Added correctly routed to Stale, fired the Error Handler webhook, delivered a Telegram alert, and logged a Warning-status row with real Details text (not a placeholder — the exact failure mode flagged as a Project 2 open item, directly re-verified here). Backdated data was reverted and the Error Handler scenario returned to its off state afterward.

| # | Test | Setup | Expected result |
|---|---|---|---|
| T16 | Clean state — no alert | All four tabs have rows within their staleness threshold | Router routes to "not stale" branch; no Telegram alert; Log Activity records a clean check |
| T17 | Single stale tab — alert fires | Manually backdate Deals' most recent row past 7-day threshold | Router routes to "stale" branch; HTTP call reaches Error Handler; Telegram alert names Deals specifically |
| T18 | Multiple stale tabs | Backdate both Onboarding_Status and Meeting_Tasks past 3-day threshold | Alert identifies both tabs, not just the first one found |
| T19 | Retry behavior on webhook failure | Temporarily disable Error Handler scenario during a stale-triggering test run | Retry fires twice at 1-minute intervals per the confirmed standard; execution marked incomplete via Store Incomplete Executions, not silently dropped |
| T20 | Free-tier scenario toggle | Confirm Error Handler is off during normal operation, only toggled on for T17-T19 | Both scenarios never exceed the 2-active-scenario cap during normal running state |

## 6. Threshold Validation

| # | Test | Purpose |
|---|---|---|
| T21 | 7-day threshold sanity check on Deals/Contacts | Confirm 7 days doesn't produce false alerts given actual deal cadence in test data; adjust in SDD if too tight or too loose |
| T22 | 3-day threshold sanity check on Onboarding_Status/Meeting_Tasks | Same check, given the higher expected update frequency on these tabs |

If either threshold produces a false positive or misses an obviously stale case against realistic test data, flag it back to the SDD for adjustment before deployment — this was called out as an open assumption there, not a settled number.

## 7. Documentation Consistency Check (Pre-Upload)

Before this project is pushed to GitHub: confirm the BRD, SDD, and Data Dictionary all match the actual build guide, not the original plan. This is the exact step that was skipped in Project 3 and caused a near-miss across three documents. Any deviation discovered during T1-T22 — a formula that ended up different from what's written, a threshold that got adjusted, a field that turned out to need different handling — gets patched into all three documents before upload, not left as a known gap.
