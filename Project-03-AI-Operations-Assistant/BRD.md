# Business Requirements Document
## Project 3: AI Operations Assistant

**System:** BrightFlow Digital Operations System (BDOS)
**Status:** Draft
**Version:** 1.0

---

## 1. Business Problem

BrightFlow Digital's account managers run client meetings, then spend time after each one writing summaries, drafting follow-up emails, and tracking action items by hand. Across 8-10 active clients, this work repeats every week and pulls account managers away from billable client work.

The Company Profile identifies this gap directly: meeting summaries and follow-ups consume account manager time that should go toward revenue-generating tasks.

## 2. Business Objective

Automate the post-meeting workflow. An account manager pastes a transcript into a form. The system reads it, writes a summary, drafts a client-facing follow-up email, logs action items to a tracker, and notifies the team, without the account manager writing any of it by hand.

## 3. Success Criteria

- An account manager submits a transcript and receives a drafted follow-up email and a logged task list within minutes, with no manual summarization.
- Every action item mentioned in a transcript lands in the task tracker with an owner and a due date.
- The coordinator gets a Telegram alert for every meeting processed, so nothing falls through unnoticed.
- Missing or malformed transcripts get flagged, not silently dropped.

## 4. Scope

### In Scope
- A Google Form intake for meeting transcripts, submitted manually by an account manager after a meeting.
- AI-generated meeting summary, key decisions, and action items from the transcript text.
- A client-facing follow-up email, sent via Outlook, drafted from the summary.
- Action items written to a new task tracker sheet, one row per item.
- A Telegram alert to the coordinator confirming the meeting was processed.
- Logging every step to the existing BDOS Automation Log.
- Error handling for missing transcripts and failed AI or email calls.

### Out of Scope
- Automatic transcription from audio or video (the account manager provides text).
- Real-time meeting bots or calendar integrations.
- Task tracker features beyond logging (no reminders, no status automation, no recurring tasks).
- Editing or approving the AI-drafted email before it sends. Project 3 sends directly; a review step is a candidate for a later project.

## 5. Stakeholders

- **Account Managers**: submit transcripts, receive drafted emails and logged tasks in their name.
- **Operations Coordinator**: receives Telegram alerts, monitors the Error_Log for failures.
- **Clients**: receive the follow-up email as the named recipient.

## 6. Functional Requirements

| ID | Requirement |
|----|-------------|
| FR-1 | The system accepts a new Google Form response containing account manager name and email, client/company name, meeting date, meeting type, and a pasted transcript. |
| FR-2 | The system checks the transcript field for content. A blank transcript routes to an incomplete path instead of the AI call. |
| FR-3 | The system looks up the client's contact name and email from the Contacts sheet, matched by company name. |
| FR-4 | The system sends the transcript to Gemini AI and receives back a structured result: a meeting summary, key decisions, and a list of action items, each with a task description, an owner, and a due date. |
| FR-5 | The system writes one row per action item to a new Meeting_Tasks tracker, including client name, meeting date, task, owner, due date, and status. |
| FR-6 | The system sends a follow-up email to the client's contact via Outlook, cc'ing the account manager, containing the AI-drafted recap. |
| FR-7 | The system sends a Telegram message to the coordinator confirming the meeting was processed, naming the client and the number of action items logged. |
| FR-8 | The system logs every module's execution (form received, contact lookup, AI call, task rows written, email sent, Telegram sent) to Activity_Log. |
| FR-9 | On the incomplete-transcript path, the system logs the issue to Error_Log and alerts the coordinator via Telegram instead of proceeding. |
| FR-10 | On a failed AI or email call, the system retries twice, one minute apart, and logs the failure to Error_Log via the shared Error Handler webhook if both attempts fail. |

## 7. Non-Functional Requirements

- Uses Microsoft 365 Email (Outlook) for outbound mail, per the BDOS standing decision for Project 2 onward.
- Reuses the existing BDOS Automation Log, Log Activity webhook, Error Handler webhook, and Telegram bot. No new shared infrastructure.
- Runs within Make's free-tier limit of two active scenarios; testing is scheduled around that constraint.

## 8. Assumptions

- Account managers paste transcripts manually; no live transcription exists in this simulated agency.
- Every client submitted through the form already has a matching row in the Contacts and Deals sheets.
- A transcript, even an informal one, contains enough detail for Gemini to extract real action items.

## 9. Dependencies

- BrightFlow CRM: Contacts sheet, for the company-to-contact join.
- BDOS Automation Log: existing Activity_Log and Error_Log tabs, plus a new Meeting_Tasks tab.
- Existing Log Activity and Error Handler webhook scenarios.
- Existing Telegram bot and coordinator chat ID.

## 10. Risks

| Risk | Mitigation |
|------|------------|
| A transcript names a client not yet in Contacts, and Search Rows returns nothing. | Route to an error path when no matching contact is found; log and alert instead of sending an email with blank fields. |
| Gemini returns action items in a shape the tracker can't parse. | Prompt Gemini for a fixed JSON shape with a concrete example, per the pattern confirmed in Projects 1 and 2. |
| An account manager pastes a transcript with inconsistent client-name spelling, breaking the Company match. | Match on a normalized field, or fall back to `contains()` matching if exact match proves too fragile, per the pattern from Project 2. |
