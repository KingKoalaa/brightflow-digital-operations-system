# System Design Document
## Project 3: AI Operations Assistant

**System:** BrightFlow Digital Operations System (BDOS)
**Status:** As-built
**Version:** 1.1

---

## 1. Architecture Overview

One Make.com scenario, triggered by a Google Form submission, runs the full pipeline: pull the client's contact record, send the transcript to Gemini for summarization and task extraction, structure the response, write tasks to a tracker, send a follow-up email, and alert the coordinator. Two error paths break off early: a missing transcript, and a client with no matching Contacts row.

```
Google Forms (Watch Responses)
        │
        ▼
   Router: Transcript present?
    │              │
   No             Yes
    │              ▼
    │        Search Rows (Contacts, by Company)
    │              │
    │       Router: Contact found?
    │        │              │
    │       No             Yes
    │        │              ▼
    │        │        Set Variable (resolve chips)
    │        │              │
    │        │              ▼
    │        │        Gemini AI (summary + tasks + email draft, raw text)
    │        │              │
    │        │              ▼
    │        │        Parse JSON (structures the raw text response)
    │        │              │
    │        │              ▼
    │        │        Set Variable (resolve Parse JSON fields)
    │        │              │
    │        │              ▼
    │        │        Iterator (action_items)
    │        │              │
    │        │              ▼
    │        │        Add Row → Meeting_Tasks
    │        │              │
    │        │              ▼
    │        │        Array Aggregator (closes the loop, feeds item count)
    │        │              │
    │        │              ▼
    │        │        Outlook: Send follow-up email
    │        │              │
    │        │              ▼
    │        │        Telegram: coordinator alert
    │        │              │
    ▼        ▼              ▼
  Error_Log + Telegram flag         Activity_Log (per module)
```

## 2. Trigger: Google Forms

New form: **BrightFlow Meeting Debrief Intake**

| Field | Type | Notes |
|-------|------|-------|
| Account Manager Name | Short answer | |
| Account Manager Email | Short answer | Used for cc on the follow-up email |
| Client / Company Name | Dropdown | Sourced from the Contacts sheet; see Section 15 for how the dropdown stays populated |
| Meeting Date | Date | |
| Meeting Type | Dropdown | Check-in, Kickoff, Escalation, Renewal, Other |
| Meeting Transcript / Notes | Paragraph | Pasted text; the field checked for the incomplete-path Router |

Trigger module: **Watch Responses**, same as Project 1. No add-on required (unlike Project 2's Watch Changes, which needed the Make for Google Sheets add-on since it watches an existing sheet rather than a form).

**Note:** a form field left blank on the sample submission Make last saw does not generate a mappable chip. Submit one test response with every field filled, including the transcript, to force every chip to appear before mapping. Once mapped, a chip is bound to the question itself and correctly resolves to empty on a genuinely blank future submission.

## 3. Router 1 — Transcript Completeness

Filter on Route A: Meeting Transcript / Notes chip **Exists**.
Filter on Route B: Meeting Transcript / Notes chip **Does not exist** — the exact inverse, so no submission falls through neither branch.

**Route B — Incomplete path:**
1. Set Variable: build a short error description ("Transcript missing for [Client] submitted by [Account Manager Name]").
2. HTTP call to the shared Error Handler webhook, logging Error Type = "Missing Transcript".
3. Telegram message to the coordinator flagging the incomplete submission by client and account manager name.

No AI call, no email, no task rows are created on this path.

## 4. Contact Lookup

**Search Rows** on the Contacts sheet (BrightFlow CRM), filtered where Company equals the form's Client/Company Name chip, mapped directly into the filter field (a direct field mapping, not a formula, so the raw chip is safe to use here per the chip-resolution lesson from Project 1).

**Router 2 — Contact Found?**
Route A: at least one row returned.
Route B (else): no matching contact.

**Route B — Contact not found path:**
1. Set Variable: build a description ("No Contacts match found for Company: [Client/Company Name]").
2. HTTP call to Error Handler webhook, Error Type = "Contact Not Found".
3. Telegram alert to the coordinator, naming the client and the account manager, asking them to confirm the Contacts sheet.

This mirrors the incomplete-transcript path so both failure modes get the same treatment: log, alert, stop.

**Note:** with the Client / Company Name dropdown now sourced directly from Contacts (Section 15), this branch is a defensive fallback, not an expected everyday path — a client can only be selected on the form if they already exist in Contacts. It guards against a stale dropdown, for example if a client is edited or removed from Contacts after the last manual dropdown refresh.

## 5. Variable Resolution (Pre-AI)

Before the Gemini call, one **Set multiple variables** module resolves every chip that will later be used inside a formula or iterator, each into its own named row:

- `TranscriptText` — the raw transcript chip
- `ClientCompany`, `MeetingDate`, `MeetingType`, `AccountManagerName`, `AccountManagerEmail` — from the form
- `ContactName`, `ContactEmail` — from the Search Rows result

This follows the Project 1 lesson directly: a chip mapped straight into a field flattens correctly, but the same chip referenced inside a downstream formula evaluates its raw type instead. Resolving everything into variables up front means every later module reads a clean, already-flattened value.

## 6. Gemini AI Call

Native Google Gemini AI module (model: gemini-2.5-flash-lite), not a raw HTTP call, per the pattern confirmed across Projects 1 and 2.

**System Instructions** (filled, never left empty — an empty item throws a `required oneof field 'data'` error):

> You are an operations assistant for a digital marketing agency. You read client meeting transcripts and produce a structured summary, decisions, action items, and a follow-up email. Return only a JSON object. Do not wrap it in markdown code fences. Do not include any text before or after the JSON.

**Prompt** (built from the resolved variables):

> Meeting transcript for [ClientCompany], meeting type [MeetingType], held [MeetingDate]:
>
> [TranscriptText]
>
> Return a JSON object in exactly this shape:
> ```
> {
>   "meeting_summary": "2-3 sentence summary of the meeting",
>   "key_decisions": ["decision one", "decision two"],
>   "action_items": [
>     {"task": "specific task description", "owner": "person responsible", "due_date": "YYYY-MM-DD"}
>   ],
>   "follow_up_email_subject": "subject line for the client email",
>   "follow_up_email_body": "full email body, professional tone, addressed to the client"
> }
> ```

**Deviation from Projects 1 and 2:** this module version does not return pre-parsed JSON under a `Result` field. It returns a single raw text string nested under `Candidates → Content → Parts → Text`, containing the JSON-shaped output as text, not as a navigable object. The fence prohibition in the System Instructions still matters, since the Parse JSON module below fails outright if the text arrives wrapped in markdown code fences.

## 6a. Parse JSON

Not part of the original design; added once Section 6's actual output shape became clear during the build.

1. Add **JSON → Parse JSON** immediately after the Gemini module.
2. Map the source field to Gemini's `Text` output chip (`Candidates → Content → Parts → Text`).
3. For Data Structure, generate the schema from a real sample response rather than hand-building it: paste one actual Gemini output, copied from a test execution, into Make's schema generator.
4. Confirm the generated structure sets `action_items` to Array-of-Collection with `task`, `owner`, `due_date` sub-fields, and `key_decisions` to Array-of-Text.
5. Every downstream module references Parse JSON's output, not Gemini's raw output directly.

## 7. Variable Resolution (Post-AI)

One **Set multiple variables** module resolves the Parse JSON module's `meeting_summary`, `action_items`, `follow_up_email_subject`, and `follow_up_email_body` fields into their own named variables before the Iterator and the Outlook module reference them. Same reasoning as Section 5: resolve first, reference the resolved variable everywhere downstream.

## 8. Task Tracker Write

**Iterator** over the resolved `ActionItems` array.

Inside the iterator, **Add a Row** to the new **Meeting_Tasks** tab in the BDOS Automation Log sheet:

| Column | Source |
|--------|--------|
| Timestamp | Current date/time |
| Client | `ClientCompany` |
| Meeting Date | `MeetingDate` |
| Task Description | Iterator item → `task` |
| Owner | Iterator item → `owner` |
| Due Date | Iterator item → `due_date` |
| Status | Fixed value: "Open" |

## 9. Closing the Iterator Loop

An **Array Aggregator** runs immediately after the Add a Row module, source module set to the Iterator, so any module that should run once per meeting (not once per action item) sits after this point rather than inside the loop. Target structure is set to **Custom**, not one of Make's suggested downstream-module presets, since those reshape the aggregation to match that specific module's input format rather than producing a general-purpose array. One field is mapped under Custom (e.g. Task Description) purely so the aggregator has something to collect.

The aggregator does not expose a simple count field on its own. The action-item count used in Section 11's Telegram message is derived by wrapping the aggregator's array output in Make's `length()` function via the formula panel.

## 10. Follow-Up Email

**Microsoft 365 Email — Send an Email** (Outlook connection, per the standing Project 2-onward decision), placed after the Array Aggregator so it runs once per meeting, not once per action item.

- To: `ContactEmail`
- CC: `AccountManagerEmail`
- Subject: `FollowUpSubject`
- Body: `FollowUpBody`
- **Body content type: Text, not HTML.** Gemini's generated email body uses raw `\n` line breaks. HTML mode ignores these and renders the email as one dense paragraph; Text mode respects them.

No approval step. The account manager receives a copy via cc but the email sends automatically, per the BRD's scoped decision.

## 11. Coordinator Notification

**Telegram — Send a Text Message**, same bot and chat ID as Projects 1 and 2:

> Meeting processed: [ClientCompany] ([MeetingType], [MeetingDate]). [count] action item(s) logged. Follow-up sent to [ContactEmail].

`[count]` resolves via `length()` on the aggregated action items array, per Section 9.

## 12. Logging

Six HTTP calls to the shared **BDOS — Log Activity** webhook, one per major step, added and tested one at a time during the build:

| Log Point | Module | Status logged |
|-----------|--------|----------------|
| 1 | Form response received | Success |
| 2 | Contact lookup (Search Rows) | Success / Not Found |
| 3 | Gemini AI call, structured via Parse JSON | Success / Failed |
| 4 | Meeting_Tasks rows written (post Array Aggregator) | Success, with row count in Details |
| 5 | Follow-up email sent | Success / Failed |
| 6 | Telegram alert sent | Success |

The two error paths (missing transcript, contact not found) log to **Error_Log** instead, via the shared Error Handler webhook, not to Activity_Log.

## 13. Error Handling

**Retry** (2 attempts, 1 minute apart, Store Incomplete Executions enabled at the scenario level) wraps:
- The Gemini AI module
- The Outlook Send Email module

Each Retry error route pairs with an HTTP call to the Error Handler webhook, since Retry alone doesn't alert anyone. Search Rows is not wrapped in Retry; a missing contact is treated as an expected branch (Router 2), not a transient failure.

## 14. Sequential Processing

Not enabled for this scenario. Project 2 needed it because near-simultaneous Deal closures could create Drive folders with crossed parent references. Project 3's writes are Meeting_Tasks rows keyed by an independent submission each time, with no shared resource at risk of a race condition.

## 15. Client Dropdown Sync

The Client / Company Name field is a dropdown, intended to be auto-populated from the Contacts sheet via the Form Ranger add-on. Form Ranger's setup did not complete (the Google Workspace Marketplace returned "Item not available"), so the dropdown is populated instead by a small Apps Script (`updateCompanyDropdown()`) living in the form's response spreadsheet, which reads the Company column from Contacts and calls `setChoiceValues()` on the dropdown question. This runs manually, re-triggered by hand whenever a new client is added to Contacts, rather than on an automatic trigger; at BrightFlow's current 8-10 client volume, a manual refresh was judged simpler than maintaining a watcher for a low-frequency event.

## 16. Free-Tier Planning

This scenario is the second active scenario during Project 3 testing, alongside the shared Log Activity webhook scenario. The Error Handler webhook scenario activates only when testing the two error paths, then deactivates again, consistent with how Projects 1 and 2 managed the two-scenario cap.
