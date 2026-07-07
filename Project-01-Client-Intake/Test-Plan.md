# Test Plan
## Project 1: Client Intake & Qualification

**System:** BrightFlow Digital Operations System (BDOS)
**Version:** 1.0
**Date:** July 2026

---

## 1. Test Cases

| # | Test Case | Steps | Expected Result | Status |
|---|---|---|---|---|
| 1 | Complete submission, single service | Submit form with all required fields, one checkbox selected | Router sends to Complete branch. Gemini returns one category. Contacts and Deals rows created. Email sent. Telegram alert fires. Four Activity_Log rows written. | Passed |
| 2 | Complete submission, multiple services | Submit form with two or more checkboxes selected | Gemini returns an array of categories, joined into one comma-separated string across Contacts, Deals, email, and Telegram | Passed |
| 3 | Incomplete submission | Submit form with "Tell us about your project" left blank | Router sends to Incomplete branch. Telegram alerts the ops coordinator. No Gemini call, no CRM rows. | Passed |
| 4 | High score routing | Submit a lead with strong budget fit and urgent timeline | `priority_tag` variable resolves to the flag text. Telegram message shows the flag. | Passed |
| 5 | Low score routing | Submit a lead with weak budget fit or vague timeline | `priority_tag` resolves to an empty string. Lead still completes the full flow: Contacts, Deals, email, Telegram, all four logs. | Passed |
| 6 | Forced AI failure | Revoke or corrupt the Gemini API key, submit a lead | Break retries twice at 1-minute intervals. On third failure, HTTP call fires to the Error Handler webhook. Error_Log row written. Telegram alert sent. | Passed |

---

## 2. Failure Cases

| Scenario | Cause | System Behavior |
|---|---|---|
| Gemini API key invalid or expired | Auth Failure | Two retries, then escalation via Error_Log and Telegram, per Test Case 6 |
| Gemini returns malformed JSON | Bad Data | Same retry and escalation path. Observed once during testing: a stray unrequested field leaked into the Category output. Root cause not fully resolved; flagged for prompt tightening. |
| Gmail send fails | API Timeout or Auth Failure | Contacts and Deals rows already exist by this point in the flow, so the lead record survives even if the reply email fails. Error escalates independently. |
| Telegram send fails | API Timeout | Logged but non-blocking. A missed notification is recoverable by checking the Sheet directly. |
| Sheets write fails | API Timeout or rate limit | Same two-retry pattern applies. Not yet tested with a forced failure; recommend running before this project ships. |

---

## 3. Edge Cases

| Case | Handling |
|---|---|
| Lead checks zero service boxes but writes a clear project description | Gemini reads intent from the paragraph field, not only the checkboxes, since the category schema draws from the full submission context. Not yet tested directly; recommend one submission with the checkbox left blank to confirm. |
| Lead's project description contains a quote mark or line break | Handled by the Gemini module's native chip-based field insertion, which sidesteps the manual JSON-escaping failures seen in the earlier raw HTTP build. Confirmed working across all test submissions to date. |
| Score exactly at the threshold (5) | `if(16.Result.score >= 5; ...)` uses greater-than-or-equal, so a score of exactly 5 receives the priority flag. Confirmed by formula logic, not yet confirmed by a live test at that exact score. |
| Duplicate company name submitted twice | No deduplication logic exists. Two submissions from "Casper's Domaine" create two separate Contacts and Deals rows. Acceptable for this phase, since BrightFlow's actual process would treat a second inquiry as a new touchpoint, but worth flagging if it becomes a data quality issue at higher volume. |

---

## 4. Recovery Testing

**Scenario:** Gemini API key intentionally invalidated to simulate an outage.

**Steps taken:**
1. Revoked the working API key in the Gemini module's connection.
2. Submitted a test lead through the live form.
3. Observed two retries at 1-minute intervals via the Break directive.
4. Confirmed the HTTP call inside the error route fired after the second retry failed.
5. Confirmed a new row appeared in `Error_Log` with Error Type "Auth Failure," Retry Count 2, Resolution "Escalated."
6. Confirmed a Telegram alert arrived with matching details.
7. Reconnected the valid API key.
8. Resubmitted a test lead to confirm normal operation resumed.

**Result:** Full recovery cycle confirmed working end to end, including detection, retry, escalation, and manual recovery.

**Not yet tested:** A true partial outage, where Gemini succeeds on the first retry rather than failing all three attempts. This would confirm the system doesn't escalate unnecessarily on a brief, self-resolving hiccup. Recommend running before Project 1 ships, since it's the more common real-world failure mode compared to a fully dead API key.

---

## 5. Outstanding Items Before Sign-Off

- Confirm Sheets write failure path with a forced test (Section 2).
- Confirm zero-checkbox, description-only submission routes correctly (Section 3).
- Confirm exact-threshold score (5) triggers the priority flag in a live run (Section 3).
- Run one self-resolving retry test to confirm no unnecessary escalation (Section 4).
