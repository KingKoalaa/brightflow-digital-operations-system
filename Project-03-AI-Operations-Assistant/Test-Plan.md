# Test Plan
## Project 3: AI Operations Assistant

**System:** BrightFlow Digital Operations System (BDOS)
**Status:** As-built
**Version:** 1.1

---

## 1. Objective

Verify that a submitted transcript produces a correct summary, a correct task list, a sent follow-up email, and a coordinator alert, and that both failure paths (missing transcript, unmatched client) stop the pipeline cleanly and alert the right person instead of failing silently.

## 2. Test Environment & Prerequisites

- Meeting_Tasks tab created in the BDOS Automation Log sheet, empty, with headers matching the Data Dictionary.
- At least three test rows in the Contacts sheet, with Company values that exactly match test form submissions, to support the happy path.
- One Company value deliberately absent from Contacts, to support the not-found path.
- Free-tier scenario limit (two active): the main Project 3 scenario and the shared Log Activity webhook stay active throughout testing. The shared Error Handler webhook scenario activates only for the test cases in Section 5, then deactivates again.
- Three to five sample transcripts prepared in advance, varying in length and in number of implied action items, including one with zero clear action items and one with five or more.

## 3. Happy Path Test Cases

| ID | Description | Steps | Expected Result |
|----|-------------|-------|------------------|
| TC-01 | Full pipeline, standard transcript | Submit form with a valid Company match and a transcript containing 2-3 clear action items | Gemini returns a raw text response, Parse JSON structures it into a summary, decisions, and action items; Meeting_Tasks gets one row per item; follow-up email sends to the contact, cc'd to the account manager; Telegram alert names the client and the correct item count; six Activity_Log rows are written |
| TC-02 | Zero action items | Submit a transcript that is purely informational, with no assigned tasks | Parse JSON's `action_items` returns an empty array; the Iterator writes zero Meeting_Tasks rows; the Telegram message reports "0 action item(s)"; the pipeline still completes and sends the follow-up email |
| TC-03 | High action-item count | Submit a transcript listing 6+ distinct tasks with different owners | All 6+ rows write to Meeting_Tasks with correct task, owner, and due date per row; Activity_Log's Details field for the task-write step reports the correct row count |
| TC-04 | Multiple submissions, same client, different dates | Submit two form responses for the same Company on two different Meeting Dates | Each submission processes independently; Meeting_Tasks rows carry the correct Meeting Date per submission with no cross-contamination between the two runs |

## 4. Data Integrity Test Cases

| ID | Description | Steps | Expected Result |
|----|-------------|-------|------------------|
| TC-05 | Transcript with special characters | Submit a transcript containing quotation marks, line breaks, and an em dash | The pre-AI Set multiple variables module resolves the transcript cleanly; the Gemini prompt receives it intact; no formula errors downstream |
| TC-06 | Gemini raw output and Parse JSON fence check | Submit a normal transcript, inspect Gemini's raw `Text` output, then inspect the Parse JSON module's output on the same execution | Gemini's raw output is a text string containing JSON-shaped content with no surrounding markdown fences; Parse JSON successfully structures it into an object with `action_items` as Array-of-Collection and `key_decisions` as Array-of-Text. If fences appear in the raw text, the System Instructions wording needs strengthening; if Parse JSON errors despite clean input, the Data Structure schema needs regenerating from a fresh sample |
| TC-07 | Company name mismatch by case or spacing | Submit a form where Client / Company Name has a trailing space or different capitalization from the Contacts sheet value | Since Client / Company Name is now a dropdown sourced from Contacts (not free text), this mismatch can't occur through the real form. Test by manually editing a test bundle's Company value via Run this module only, confirming Search Rows still fails cleanly and routes to the not-found path rather than erroring |

## 5. Error Path Test Cases

| ID | Description | Steps | Expected Result |
|----|-------------|-------|------------------|
| TC-08 | Missing transcript | Submit a form with the Meeting Transcript / Notes field left blank | Router 1 sends the run to the incomplete path; Error_Log gets a "Missing Transcript" row; the coordinator receives a Telegram flag naming the client and account manager; no Gemini call, no email, no Meeting_Tasks rows |
| TC-09 | Client not found | Manually edit a test bundle's Company value to one absent from Contacts, per TC-07's note, since the live dropdown prevents this through normal submission | Router 2 sends the run to the not-found path; Error_Log gets a "Contact Not Found" row; the coordinator receives a Telegram alert naming the client; no email sends |
| TC-10 | Gemini call failure | Temporarily break the Gemini connection (invalid API key or model name) and submit a valid form | Retry fires twice, one minute apart; after both attempts fail, an Error_Log row logs "Gemini API Failure" via the Error Handler webhook; no partial email or task rows are created from an incomplete AI response |
| TC-11 | Outlook send failure | Temporarily break the Outlook connection and submit a valid form | Retry fires twice on the Send Email module; after both attempts fail, an Error_Log row logs "Email Send Failure"; Meeting_Tasks rows still exist from the step before the failure, since they wrote before the email step ran |

## 6. Logging & Alerting Verification

| ID | Description | Steps | Expected Result |
|----|-------------|-------|------------------|
| TC-12 | Activity_Log field accuracy | Run TC-01, then inspect all six resulting Activity_Log rows | Every row has Project = "Project 3" and Scenario = "AI Operations Assistant"; Details fields match the formats in the Data Dictionary |
| TC-13 | Telegram message formats | Run TC-01, TC-08, and TC-09 in sequence | Each produces the correct message template from the Data Dictionary, with the right variables substituted in |

## 7. Regression Check

| ID | Description | Steps | Expected Result |
|----|-------------|-------|------------------|
| TC-14 | Shared infrastructure unaffected | After Project 3 testing, run one Project 1 and one Project 2 submission through their existing scenarios | Both complete normally; their Activity_Log and Error_Log rows still carry their own correct Project values, confirming Project 3's changes didn't affect the shared Log Activity or Error Handler webhooks |

## 8. Sign-Off Criteria

- All happy path and data integrity test cases pass.
- Both error paths stop the pipeline before any email or task rows are created, and both alert the coordinator correctly.
- Retry and error logging behave correctly on both wrapped modules.
- Project 1 and Project 2 continue to run correctly after Project 3 is built and tested.
