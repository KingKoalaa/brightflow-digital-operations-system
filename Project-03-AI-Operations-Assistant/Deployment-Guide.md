# Deployment Guide
## Project 3: AI Operations Assistant

**System:** BrightFlow Digital Operations System (BDOS)
**Status:** Draft
**Version:** 1.0

---

## 1. Prerequisites

- Access to the BDOS Automation Log Google Sheet.
- Access to the BrightFlow CRM Google Sheet (Contacts, Deals).
- A Make.com account with the existing BDOS connections already authorized: Google Sheets, Google Forms, Google Gemini AI, Microsoft 365 Email, Telegram.
- The shared **BDOS — Log Activity** and **BDOS — Error Handler** webhook scenarios, already built and reachable from Projects 1 and 2.
- The BrightFlow coordinator Telegram chat ID, already in use by the existing bot.

## 2. Step 1 — Create the Google Form

1. Create a new Google Form: **BrightFlow Meeting Debrief Intake**.
2. Add the six fields from the Data Dictionary: Account Manager Name, Account Manager Email, Client / Company Name, Meeting Date, Meeting Type (dropdown with the five listed options), Meeting Transcript / Notes.
3. Link the form to a new Google Sheet response destination, or add a Responses tab to the existing BrightFlow CRM sheet. Keep it separate from Contacts and Deals to avoid clutter.
4. Do not mark Meeting Transcript / Notes as required at the form level. The scenario's own Router handles a blank submission; a form-level requirement would block a test of that path.

## 3. Step 2 — Add the Meeting_Tasks Tab

1. Open the BDOS Automation Log sheet.
2. Add a new tab named `Meeting_Tasks`.
3. Add headers exactly as listed in the Data Dictionary: Timestamp, Client, Meeting Date, Task Description, Owner, Due Date, Status.
4. Leave the tab otherwise empty. No add-on installation is needed for this tab, since Project 3 only writes to it; nothing watches it for changes.

## 4. Step 3 — Verify Shared Infrastructure

1. Confirm the Log Activity webhook scenario is reachable: send a test HTTP call and check that a row appears in Activity_Log.
2. Confirm the Error Handler webhook scenario is reachable the same way, checking Error_Log.
3. Confirm the Telegram bot still delivers to the coordinator chat ID with a manual test message.

Do this before building the main scenario. A broken shared component will otherwise look like a Project 3 bug during testing.

## 5. Step 4 — Build the Scenario

Build in this order, testing each module against real sample data before adding the next:

1. **Google Forms — Watch Responses**, pointed at the new form.
2. **Router 1**, filtered on the Meeting Transcript / Notes field being non-empty.
3. **Route B (incomplete)**: Set Variable → HTTP call to Error Handler webhook → Telegram message. Build and test this short branch first since it's simple and confirms the shared webhooks work inside this new scenario.
4. **Route A**: Google Sheets **Search Rows** on Contacts, filtered on Company.
5. **Router 2**, filtered on Search Rows returning at least one row.
6. **Route B (not found)**: same pattern as step 3, different message text.
7. **Route A (found)**: Set Variable module resolving the eight pre-AI variables listed in the Data Dictionary.
8. **Google Gemini AI** module. Paste the System Instructions and prompt template from the SDD. Never leave System Instructions empty.
9. Test the Gemini module alone against two or three sample transcripts before wiring anything downstream. Confirm `Result` returns clean parsed JSON with no markdown fences.
10. **Set Variable** module resolving the four post-AI variables.
11. **Iterator** over `ActionItems`, followed by **Add a Row** into Meeting_Tasks inside the iterator.
12. **Microsoft 365 Email — Send an Email**, using the resolved contact and AI-drafted fields.
13. **Telegram — Send a Text Message**, coordinator alert.
14. Six **HTTP calls to the Log Activity webhook**, placed after each corresponding module per the Data Dictionary's log-point table.

## 6. Step 5 — Configure Retry

1. On the Gemini AI module, add an error handler with the **Retry** directive: 2 attempts, 1 minute apart.
2. On the Outlook Send Email module, add the same Retry configuration.
3. In scenario settings, enable **Store Incomplete Executions**.
4. On each Retry's error route, add an HTTP call to the Error Handler webhook, so a final failure still produces an Error_Log row and doesn't fail silently.

## 7. Step 6 — Connections Checklist

Confirm each of these connections is authorized and selected in its respective module before running any test:

- Google Forms (read)
- Google Sheets (read on Contacts; write on Meeting_Tasks, Activity_Log via webhook, Error_Log via webhook)
- Google Gemini AI
- Microsoft 365 Email (Outlook)
- Telegram Bot API

## 8. Step 7 — Testing Sequence Under the Free-Tier Cap

Make's free plan allows two active scenarios at once. Test in this order to stay within that limit:

1. Activate the Project 3 main scenario and the Log Activity webhook scenario. Run the happy-path test cases (TC-01 through TC-04) from the Test Plan.
2. Deactivate Log Activity, activate the Error Handler webhook scenario alongside Project 3. Run the error path test cases (TC-08 through TC-11).
3. Deactivate Error Handler once those pass. Reactivate Log Activity for the remaining logging and regression test cases (TC-12 through TC-14).
4. After Project 3 passes every test case, return the shared scenarios to whatever activation state Projects 1 and 2 need for their own ongoing use.

## 9. Go-Live Checklist

- [ ] Google Form live and accepting responses.
- [ ] Meeting_Tasks tab created with correct headers.
- [ ] All modules built and individually tested against sample data.
- [ ] Retry and Store Incomplete Executions configured on both wrapped modules.
- [ ] All 14 Test Plan cases pass.
- [ ] Regression check (TC-14) confirms Projects 1 and 2 still run correctly.
- [ ] Project 3 scenario set to Active.

## 10. Rollback

If a defect surfaces after go-live, deactivate the Project 3 scenario. This stops new form submissions from being processed but does not affect the shared Log Activity, Error Handler, or Telegram infrastructure, which Projects 1 and 2 continue to use independently. Fix the issue against a copy of the scenario before reactivating the original.

## 11. Post-Deployment Monitoring

Check Error_Log weekly for "Missing Transcript" or "Contact Not Found" entries. A recurring pattern in either usually points to a form-usage issue (account managers skipping the transcript field) or a Contacts sheet gap (a client added to Deals but never added to Contacts), not a scenario defect.
