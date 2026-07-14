# Data Dictionary
## Project 3: AI Operations Assistant

**System:** BrightFlow Digital Operations System (BDOS)
**Status:** As-built
**Version:** 1.1

---

## 1. Overview

This document defines every field the scenario reads, writes, or passes between modules: the intake form, the new Meeting_Tasks tab, the Gemini AI request and response contract, the shared logging tabs, and the outbound Telegram and Outlook messages.

## 2. Google Form: BrightFlow Meeting Debrief Intake

| Field | Type | Required | Example | Notes |
|-------|------|----------|---------|-------|
| Account Manager Name | Short answer | Yes | Maria Santos | Used in the cc'd email and in alert messages |
| Account Manager Email | Short answer | Yes | maria@brightflowdigital.com | Cc recipient on the follow-up email |
| Client / Company Name | Dropdown | Yes | Everest Outdoor Co. | Sourced from the Contacts sheet via a manually-run Apps Script, not a live sync; see SDD Section 15 |
| Meeting Date | Date | Yes | 2026-07-14 | |
| Meeting Type | Dropdown | Yes | Check-in \| Kickoff \| Escalation \| Renewal \| Other | |
| Meeting Transcript / Notes | Paragraph | No* | (pasted transcript text) | *Not marked required at the form level; the scenario's own Router checks for a blank value and routes to the incomplete path |

## 3. Contacts Sheet (Existing — Referenced Only)

| Field | Type | Used For |
|-------|------|----------|
| Company | Text | Join key, matched against Client / Company Name |
| Contact Name | Text | Referenced in the follow-up email context |
| Contact Email | Text | To: address on the follow-up email |

Project 3 reads this sheet through Search Rows. It does not write to it.

## 4. Meeting_Tasks Sheet (New Tab — BDOS Automation Log)

| Column | Type | Source | Example |
|--------|------|--------|---------|
| Timestamp | Datetime | Scenario execution time | 2026-07-14 15:32:00 |
| Client | Text | `ClientCompany` variable | Everest Outdoor Co. |
| Meeting Date | Date | `MeetingDate` variable | 2026-07-14 |
| Task Description | Text | Iterator item → `task` | Send updated proposal with revised pricing |
| Owner | Text | Iterator item → `owner` | Maria Santos |
| Due Date | Date | Iterator item → `due_date` | 2026-07-18 |
| Status | Text | Fixed value | Open |

One row per action item, written inside the Iterator.

## 5. Gemini AI — Request Variables

Resolved via the pre-AI Set multiple variables module (SDD Section 5), passed into the prompt:

| Variable | Type | Source |
|----------|------|--------|
| `TranscriptText` | Text | Form: Meeting Transcript / Notes |
| `ClientCompany` | Text | Form: Client / Company Name |
| `MeetingDate` | Date | Form: Meeting Date |
| `MeetingType` | Text | Form: Meeting Type |
| `AccountManagerName` | Text | Form: Account Manager Name |
| `AccountManagerEmail` | Text | Form: Account Manager Email |
| `ContactName` | Text | Search Rows: Contact Name |
| `ContactEmail` | Text | Search Rows: Contact Email |

## 6. Gemini AI — Raw Response Shape

**This module version does not return pre-parsed JSON**, unlike Project 2's Gemini module. It returns a single raw text string nested under `Candidates → Content → Parts → Text`, which contains JSON-shaped content as plain text, not as a navigable object. This raw string is the input to the Parse JSON module (Section 7 below), not something referenced directly by any other downstream module.

## 7. Gemini AI — Parsed Response Contract (via Parse JSON)

The Parse JSON module (SDD Section 6a) structures the raw text above into these fields:

| Field | Type | Constraints | Example |
|-------|------|-------------|---------|
| `meeting_summary` | String | 2-3 sentences | "The team reviewed Q3 campaign performance and agreed to shift budget toward paid social. The client raised concerns about creative turnaround time." |
| `key_decisions` | Array of strings | 0 or more | ["Shift 20% of budget from search to paid social", "Bi-weekly creative review calls starting next month"] |
| `action_items` | Array of objects | 0 or more; each object has `task`, `owner`, `due_date` | See below |
| `action_items[].task` | String | Specific, not vague | "Send updated proposal with revised pricing" |
| `action_items[].owner` | String | A name mentioned in the transcript, or the account manager if unclear | "Maria Santos" |
| `action_items[].due_date` | String (date) | `YYYY-MM-DD` | "2026-07-18" |
| `follow_up_email_subject` | String | Under 80 characters | "Recap: Everest Outdoor Co. Strategy Check-In" |
| `follow_up_email_body` | String | Full email body, client-facing tone, uses `\n` line breaks | (full paragraph text) |

## 8. Post-AI Resolved Variables

Resolved via the second Set multiple variables module (SDD Section 7), reading from Parse JSON's output, not directly from Gemini:

| Variable | Type | Source |
|----------|------|--------|
| `MeetingSummary` | Text | Parse JSON output: `meeting_summary` |
| `ActionItems` | Array | Parse JSON output: `action_items` |
| `FollowUpSubject` | Text | Parse JSON output: `follow_up_email_subject` |
| `FollowUpBody` | Text | Parse JSON output: `follow_up_email_body` |

## 9. Activity_Log Entries (Project 3)

Fixed values for this project's rows in the shared Activity_Log tab:

- **Project**: "Project 3"
- **Scenario**: "AI Operations Assistant"

| Module (log point) | Status values | Details example |
|---------------------|----------------|------------------|
| Form response received | Success | "Meeting Debrief received for Everest Outdoor Co." |
| Contact lookup | Success, Not Found | "Contact matched: Maria Chen, maria.chen@everestoutdoor.com" |
| Gemini AI call (via Parse JSON) | Success, Failed | "Summary and 3 action items generated" |
| Meeting_Tasks rows written | Success | "3 rows written to Meeting_Tasks" |
| Follow-up email sent | Success, Failed | "Sent to maria.chen@everestoutdoor.com, cc maria@brightflowdigital.com" |
| Telegram alert sent | Success | "Coordinator notified: Everest Outdoor Co., 3 action items" |

## 10. Error_Log Entries (Project 3)

| Error Type | Trigger | Resolution field example |
|------------|---------|---------------------------|
| Missing Transcript | Router 1, blank transcript field | "Awaiting resubmission with transcript" |
| Contact Not Found | Router 2, Search Rows returns 0 rows | "Confirm Company spelling matches Contacts sheet" |
| Gemini API Failure | Retry exhausted on the Gemini module | "Retried twice, failed; check Gemini quota/API status" |
| Email Send Failure | Retry exhausted on the Outlook module | "Retried twice, failed; check Outlook connection" |

## 11. Telegram Message Formats

| Scenario path | Message template |
|----------------|-------------------|
| Meeting processed | "Meeting processed: [ClientCompany] ([MeetingType], [MeetingDate]). [count] action item(s) logged. Follow-up sent to [ContactEmail]." |
| Missing transcript | "⚠️ Meeting Debrief for [ClientCompany] submitted by [AccountManagerName] has no transcript. Please resubmit." |
| Contact not found | "⚠️ No Contacts match for [ClientCompany] (submitted by [AccountManagerName]). Check the Contacts sheet." |

## 12. Outlook Email Fields

| Field | Value |
|-------|-------|
| To | `ContactEmail` |
| CC | `AccountManagerEmail` |
| Subject | `FollowUpSubject` |
| Body | `FollowUpBody`, sent as Text content type, not HTML, so Gemini's `\n` line breaks render correctly |
