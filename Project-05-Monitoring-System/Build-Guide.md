# Build Guide: Project 5 — Automation Monitoring System

**BrightFlow Digital Operations System (BDOS)**

This guide reflects what was actually built, including every deviation from the original SDD. Where the real build diverged from the plan, that's called out explicitly rather than silently folded in — per the same standard every prior BDOS project has followed.

---

## Step 1: Monitoring_Summary Tab

New tab in BDOS Automation Log, built entirely on native Sheets formulas.

1. Static project list in column A (four rows, one per production project).
2. **Last Activity Timestamp (B)** — `MAX(FILTER(...))` against Activity_Log's timestamp column, matched by project.
3. **Status (C)** — per-project warning/critical windows (12h/24h, 3d/7d, 2d/5d, 24h/48h) against `NOW()`.
4. **Errors (24h) (D)** — `COUNTIFS` against Error_Log.
5. **Avg Duration 7d (E)** and **Duration Status (F)** — `AVERAGEIFS` and a 2×-baseline anomaly check against Activity_Log.

### Deviations from plan

- **Column letters were assumed, not confirmed, and assumed wrong twice.** The SDD's Data Dictionary was written against convention, not the live sheet. Duration (ms) was assumed to be in Activity_Log column C; it's actually column H. Error_Log's parsed timestamp was assumed to need a new helper column; it already existed at column J. Both were only caught by asking for the actual header rows outright — worth doing that first on any future project touching an existing sheet, rather than building several steps deep on an assumed layout.
- **Timestamps and durations both arrived quote-wrapped as literal text**, not just displaying as text — `DATEVALUE`/`VALUE` failed outright rather than silently misbehaving. Fixed with `SUBSTITUTE(cell,"""","")` stripping the literal quote character before parsing, wrapped in `ARRAYFORMULA` with an `IF(A2:A="","",...)` guard so blank rows below the data don't throw errors into the whole column.
- **ARRAYFORMULA needed to be entered once**, not pasted into every row manually — a legitimate question during the build, since it wasn't obvious upfront that Sheets ARRAYFORMULA claims the entire column below its anchor cell.
- **A "no matches found" FILTER error** turned out to be a plain text mismatch between the static project-name list in Monitoring_Summary and the actual values in Activity_Log's Project column — not a formula bug. Isolating this took running `COUNTIF` on each condition separately rather than debugging the combined formula directly.
- **AVERAGEIFS threw a divide-by-zero error**, which reads like "no rows matched" but actually meant rows matched fine while zero *numeric* values existed among them — caused by Duration (ms) itself being quote-wrapped text, same root cause as the timestamp issue, requiring its own `Duration_Parsed` helper column.

---

## Step 2: BDOS — Log Activity (edited)

Two changes made to this shared scenario, both scoped narrowly and deliberately, per the architecture decision below.

### Architecture decision: read, don't wrap

Health Check reads Activity_Log and Error_Log after the fact rather than extending the two shared logging scenarios directly. Log Activity is confirmed as a native Google Sheets **Add a Row** module — no raw HTTP/hand-typed JSON body inside Log Activity itself. The quote-wrapping bug traced further upstream, to Projects 1–4's own HTTP modules calling Log Activity's webhook with hand-typed JSON bodies.

Three options were weighed for fixing this:
- **A — fix all four callers now.** Rejected: reopens exactly the "touch four live production scenarios" scope the BRD deferred to Version 2.
- **B — leave Log Activity untouched, patch only in Sheets formulas.** Workable (and already proven in Step 1), but leaves every other future consumer of Activity_Log exposed to the same quote-wrapping.
- **C — fix it in Log Activity's webhook parsing, before Add a Row.** Chosen. Fixes the problem for every consumer, stays inside the one scenario Project 5 already had a reason to touch, and doesn't reopen the four-caller scope question.

### Quote-stripping (Details field fix)

Added a **Set multiple variables** module immediately after the webhook trigger, stripping literal quote characters (`replace({{1.fieldname}}; "\""; "")`) from every incoming field before Add a Row. Timestamp was excluded from this — it turned out to be hand-typed directly into Add a Row's own field template (`"YYYY-MM-DD HH:mm:ss"`, quotes included as literal characters), so that one was fixed by simply deleting the quote marks from the template itself, not through a variable.

**Explicitly out of scope:** Error Handler was left untouched. It likely has the same underlying issue, but opening it up wasn't part of what this project needed to touch, and the Sheets-side helper columns already work around it.

### Duration (ms) — real calculation

This went through several wrong turns before landing on a working formula, all worth recording so the next project doesn't repeat them:

1. **First attempt** assumed Sheets-style date math (subtracting dates gives a fraction of a day), using a `×86,400,000` multiplier. Wrong for Make — Make's date subtraction behaves differently, and this was corrected mid-build.
2. **A theorized "variable type" setting** (Text vs. Date) on the Set Variable module was suggested as a fix — this setting doesn't exist in Make's UI at all. Confirmed directly and dropped.
3. **The real issue:** `start_time`, though correctly mapped to Make's `now` function chip, was being read back downstream as a formatted display string (e.g., `"July 17, 2026 1:23 PM"`), not a live date object — because whatever consumed it further downstream was already treating it as text.
4. **`formatDate()` on the raw value threw `'not a valid date'`** — confirming the value was already a string, not a date, by the time it reached that function.
5. **Fix:** `parseDate()` re-parses that string back into an actual date, using a format pattern matching Make's own display format for that value, before any subtraction happens.
6. **A stray incorrect reference to a differently-named variable** (`start_date` vs. `start_time`) surfaced during formula testing — worth double-checking variable names match exactly rather than assuming, especially when copy-pasting a formula between test attempts.

**Final working formula**, tested in isolation returning a real positive millisecond value:
```
parseDate(now; "YYYY-MM-DDThh:mm:ss") - parseDate(start_time; "YYYY-MM-DDThh:mm:ss")
```
Confirmed producing a real number (no longer `NaN`) once the variable reference and format pattern were correctly aligned to what Make actually stores.

### Testing note

Duration (ms) values during Test Plan execution (TC-01, TC-08) may need to be manually seeded into Activity_Log rows for realistic test scenarios, since the real calculation only reflects Log Activity's own brief internal processing time, not the calling project's actual step duration — flagged in the SDD and BRD as a Version 2 item, not something this project's calculation is meant to capture.

---

## Step 3: BDOS — Health Check (Monitoring)

New scenario. Schedule (30-minute interval) → Search Rows (Monitoring_Summary) → Iterator → Router (3 filtered branches: Critical Stale, Error Spike, Duration Anomaly) → Telegram alert per branch. Self-log write to Activity_Log placed immediately after Search Rows, before the Iterator, so it fires exactly once per cycle regardless of Router outcome. Scenario-level Retry (2 attempts, 1 minute apart), Store Incomplete Executions enabled, failure path routed to the shared Error Handler.

No significant deviations from the SDD at this step — the groundwork from Steps 1 and 2 meant the scenario itself came together as designed.

---

## Summary of Deviations from the Original SDD

| Area | Planned | Actually built |
|---|---|---|
| Duration (ms) retrofit | Considered in-scope for calculation across the board | Log Activity's own calculation fixed; Projects 1–4's callers deferred to Version 2 |
| Details field | Not originally in Project 5's scope | Folded in once Log Activity was already being touched |
| Error Handler | Ambiguous in early SDD drafts | Explicitly confirmed out of scope, left unmodified |
| Column references | Assumed from Data Dictionary convention | Corrected against actual sheet headers (Duration in H, not C; Error_Log's parsed timestamp already at J) |
| Duration formula | Sheets-style day-fraction math assumed | Required `parseDate` + Make's actual date-handling behavior, several iterations to land correctly |
