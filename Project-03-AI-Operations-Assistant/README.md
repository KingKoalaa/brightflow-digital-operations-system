# Project 3: AI Operations Assistant

Part of the [BrightFlow Digital Operations System (BDOS)](../README.md) — a five-project Make.com automation portfolio simulating a fictional digital agency, built to demonstrate real operations thinking rather than isolated demos.

**Demo video:** [youtu.be/iFHS0RW4fac](https://youtu.be/iFHS0RW4fac)

---

## What problem does this solve?

BrightFlow's account managers run client meetings, then spend time after every one of them writing a summary, drafting a follow-up email, and tracking whatever action items came up. Across eight to ten active clients and fifteen to twenty meetings a month, that's a recurring drag on people who should be spending that time on billable client work. Half the time, the follow-up goes out a day late or not at all.

## Why it matters

A meeting that doesn't get a same-day follow-up starts to feel like it didn't happen, from the client's side. And an action item that only lives in someone's memory is an action item that's one busy afternoon away from being missed. Automating the write-up doesn't just save time, it makes the follow-through more reliable than a human doing it manually after a full day of calls.

## What it connects to

This project reads from the same **BrightFlow CRM Contacts** sheet that [Project 1: Client Intake & Qualification](../Project-01-Client-Intake/README.md) writes to and [Project 2: Client Onboarding](../Project-02-Client-Onboarding/README.md) already relies on — a client has to exist in Contacts before a meeting debrief about them can be processed. The intake form's Client / Company Name field is a dropdown synced from that same sheet, so a meeting can only be logged against a real, known client.

It also reuses BDOS's shared infrastructure unchanged: the **Log Activity** and **Error Handler** scenarios, the **Activity_Log** and **Error_Log** sheets, and the Telegram bot, all built in Project 1.

## How it works

1. An account manager submits the **BrightFlow Meeting Debrief Intake** form: their name and email, the client (selected from a dropdown), meeting date and type, and a pasted transcript.
2. A router checks the transcript field. A blank submission routes to an error path instead of the AI call.
3. A Search Rows lookup finds the matching Contacts row by Company, resolving the client's real contact name and email.
4. A second router confirms a contact was actually found before continuing.
5. Google Gemini AI reads the transcript and returns a meeting summary, key decisions, a list of action items with owners and due dates, and a drafted follow-up email.
6. A Parse JSON module structures Gemini's response into individually addressable fields.
7. An Iterator writes one row per action item into a new Meeting_Tasks tracker.
8. An Array Aggregator closes the loop and produces an action-item count for the alert message.
9. Microsoft 365 (Outlook) sends the follow-up email to the client, cc'd to the account manager.
10. Telegram alerts the coordinator that the meeting was processed, naming the client and how many action items were logged.

Full technical detail lives in the [SDD](SDD-Project-3-AI-Operations-Assistant.md), [Data Dictionary](Data-Dictionary-Project-3-AI-Operations-Assistant.md), and [Deployment Guide](Deployment-Guide-Project-3-AI-Operations-Assistant.md).

## What AI does

Google Gemini AI (native Make module, `gemini-2.5-flash-lite`) reads the full transcript in one call and returns five fields: a short summary, a list of key decisions, a structured list of action items (each with a task, an owner, and a due date), and a client-facing follow-up email subject and body. Unlike Project 2's Gemini module, this build's module returns the reply as a single raw text string rather than pre-parsed JSON, so a dedicated Parse JSON module sits right after it to structure the response before anything downstream touches it — a real deviation from the Project 1/2 pattern, driven by a different module version in Make's current UI, not a design choice.

## How reliability is handled

Two failure modes get their own dedicated path rather than being treated as generic errors: a blank transcript, and a client with no matching Contacts row (which shouldn't happen given the dropdown, but is handled defensively in case the dropdown goes stale). Both log to Error_Log and alert the coordinator by name immediately, before any AI call or email attempt.

The Gemini AI and Outlook modules both carry Make's **Retry** directive — two attempts, one minute apart, with incomplete executions stored — and fall through to the shared Error Handler webhook if both attempts fail. Every successful run writes six entries to Activity_Log, one per major step, so a completed meeting is always traceable end to end.

## What business value it creates

- A twenty-to-thirty-minute manual write-up per meeting drops to the time it takes to paste a transcript in.
- Every action item gets tracked the same way regardless of which account manager ran the meeting or how busy their day was.
- Follow-up emails go out same-day, consistently, instead of depending on someone finding a free half hour.
- The coordinator gets visibility into every meeting processed without asking account managers for status updates.

## Known Open Items

- The Client / Company Name dropdown is populated by a manually-run Apps Script, not an automatic sync. A new client added to Contacts won't appear in the form until someone runs the script once. Documented as an accepted tradeoff at BrightFlow's current client volume, not a defect.
- The AI-drafted follow-up email sends with no human review step. Worth a second look if a future client ever needs approval before outbound communication.
- Duration (ms) in Activity_Log remains hardcoded to 0 across every BDOS project so far; real timing data is a natural fit for Project 5 (Monitoring).

## Repo Contents

```
Project-03-AI-Operations-Assistant/
├── BRD-Project-3-AI-Operations-Assistant.md
├── SDD-Project-3-AI-Operations-Assistant.md
├── Data-Dictionary-Project-3-AI-Operations-Assistant.md
├── Test-Plan-Project-3-AI-Operations-Assistant.md
├── Deployment-Guide-Project-3-AI-Operations-Assistant.md
├── Build-Guide-Project-3-AI-Operations-Assistant.md
├── Demo-Script-Project-3-AI-Operations-Assistant.md
├── Demo-Form-Answers-Project-3-AI-Operations-Assistant.md
├── diagrams/
│   ├── Project-3-Workflow-Diagram.svg
│   ├── Project-3-Architecture-Diagram.svg
│   ├── Project-3-Data-Flow-Diagram.svg
│   ├── Project-3-Title-Card-Opening.svg
│   └── Project-3-Title-Card-Closing.svg
└── README.md
```
