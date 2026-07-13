# Test Plan
## Project 2: Client Onboarding
### BrightFlow Digital Operations System (BDOS)

---

## 1. Scope

This plan covers the Client Onboarding scenario: trigger, router, AI generation, tier variable, folder creation, sheet write, email send, Telegram alert, and logging. It reuses Project 1's testing constraints, since both scenarios share the same free-tier scenario limit and the same shared infrastructure.

## 2. Test Environment

- Make.com free-tier account, two active scenarios max.
- Test Deals rows in BrightFlow CRM with controlled values (Estimated Value, Category, Company), plus matching test Contacts rows (Name, Email, same Company) so the Search Rows lookup has something to find.
- A test Telegram chat separate from the live coordinator alert channel, to avoid noise during test runs.
- A dedicated test folder in Google Drive, deleted after each test cycle.

## 3. Happy Path Tests

| ID | Scenario | Steps | Expected Result |
|----|----------|-------|------------------|
| HP-1 | Standard-tier deal closes | Set a test Deals row's Stage to Closed Won, Estimated Value below the tier threshold | Contacts lookup finds the matching row by Company, root folder + 4 subfolders created, Onboarding_Status row written with tier "standard," welcome email sent, Telegram alert fired, Activity_Log gets one row per action module |
| HP-2 | Premium-tier deal closes | Same as HP-1, Estimated Value at or above the tier threshold | Same outputs, tier "premium," checklist and email reflect premium-specific content |
| HP-3 | Checklist array renders correctly | Inspect the Onboarding_Status Checklist Items cell after HP-1 or HP-2 | Cell shows a flat comma-separated string, not a raw array; checklist_items is never empty |
| HP-4 | Folder link is valid | Open the Folder Link from the Onboarding_Status row | Link opens the correct client folder with all 4 subfolders present |
| HP-5 | Welcome Email Sent flips to true | Inspect the Onboarding_Status row immediately after row creation, then again after the Outlook module completes | Field starts false at row creation, updates to true only after the Update a Row module runs following a confirmed Outlook send |
| HP-6 | Client name and email come from Contacts, not Deals | Inspect the welcome email recipient and the folder name after HP-1 | Recipient matches the test Contacts row's Email, folder name matches Contacts' Name — not the Company value from Deals |

## 4. Router and Trigger Tests

| ID | Scenario | Steps | Expected Result |
|----|----------|-------|------------------|
| RT-1 | Stage changes to something other than Closed Won | Set a test row's Stage to "Negotiating" | Scenario takes no action, no rows written anywhere |
| RT-2 | Stage changes to Closed Won, then back | Set Closed Won, let the scenario run, then change Stage again | Scenario fires once on the Closed Won transition; the later change doesn't re-trigger onboarding for the same client |
| RT-3 | Multiple rows change close together | Set 2-3 test rows to Closed Won within a short span | Each webhook firing processes independently, each gets its own folder, tracking row, and log entries |
| RT-4 | Contacts lookup finds no match | Set a test Deals row to Closed Won with a Company value that has no matching Contacts row | Search Rows returns empty; error route catches the missing lookup rather than the flow proceeding with blank name/email |

## 5. Edge Case Tests

| ID | Scenario | Steps | Expected Result |
|----|----------|-------|------------------|
| EC-1 | Missing deal value | Closed Won row with no value in Estimated Value | Tier variable falls back to a defined default (standard) instead of erroring |
| EC-2 | Client name with special characters | Matching Contacts row where Name includes an apostrophe or ampersand | Folder creation succeeds without breaking on the special character; verify against Project 1's known issue with unescaped characters in raw HTTP, confirm the native Drive module handles it cleanly |
| EC-3 | Duplicate client name | Two different deals share the same client name | Google Drive auto-suffixes the folder, no collision. Both Onboarding_Status rows carry a Submission Date, so sorting by that column identifies the latest deal |
| EC-4 | AI returns malformed JSON | Force a Gemini response that doesn't match the expected schema | Error route catches it and routes to Error Handler instead of writing a broken Onboarding_Status row |
| EC-5 | AI returns an empty checklist_items array | Force or observe a Gemini run where checklist_items comes back as `[]` | Confirms whether this is a real gap in the prompt reliability; if it happens, tighten the prompt's explicit instruction that checklist_items must never be empty, and re-test rather than treating a single blank run as a mapping bug |

## 6. Error Path Tests

Reuses Project 1's retry pattern, under Make's current directive name: **Retry** (2 attempts, 1 minute apart, Store Incomplete Executions enabled). Make's five error directives are Skip, Retry, Resume, Commit, and Rollback — there's no directive literally called "Break" in the current interface, though Retry is the one that behaves the way earlier BDOS docs described.

| ID | Scenario | Steps | Expected Result |
|----|----------|-------|------------------|
| EP-1 | Google Drive module fails | Temporarily revoke Drive permissions or use an invalid folder ID | Module retries twice at 1-minute intervals, then routes to the error path |
| EP-2 | Error route fires Error Handler | Following EP-1, confirm the error route's HTTP call | Error_Log receives a row, Telegram alert fires to the ops channel |
| EP-3 | Outlook send fails | Use an invalid recipient address in a test row | Same retry-then-error behavior, Error_Log captures the failure with the correct Error Type |
| EP-4 | Search Rows finds no match | Closed Won on a Company value with no matching Contacts row | Error route fires rather than the flow silently continuing with blank client name/email |
| EP-5 | Free-tier scenario toggle | Attempt to test EP-1 through EP-4 with both Log Activity and Error Handler active alongside the onboarding scenario | Confirms the 2-scenario cap; toggle Log Activity off and Error Handler on before running error tests, same workaround as Project 1 |

## 7. Regression Tests Against Project 1

| ID | Scenario | Steps | Expected Result |
|----|----------|-------|------------------|
| RG-1 | Project 1 still runs after Project 2 build | Run a Project 1 test submission after Project 2 is live | Project 1's flow completes unaffected, confirming shared infrastructure changes (if any) didn't break the existing scenario |
| RG-2 | Shared Activity_Log schema holds | Compare Project 2's log rows against Project 1's log rows | Same columns, same format, Duration (ms) still hardcoded to 0 for both projects |

## 8. Exit Criteria

- All Happy Path and Router tests pass without manual intervention.
- All Edge Case tests either pass or produce a documented, deliberate fallback behavior (not a silent failure).
- All Error Path tests confirm retry, logging, and alert behavior matches Project 1's established pattern.
- Regression tests confirm Project 1 remains unaffected.

## 9. Open Items Carried Into Testing

- Confirm the tier threshold value (from the Data Dictionary's open item) before running HP-1 and HP-2, since the dollar amount used in test data depends on it.
