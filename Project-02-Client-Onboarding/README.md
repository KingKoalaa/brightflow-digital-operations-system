# Project 2: Client Onboarding

Part of the [BrightFlow Digital Operations System (BDOS)](../README.md) — a five-project Make.com automation portfolio simulating a fictional digital agency, built to demonstrate real operations thinking rather than isolated demos.

**Demo video:** [youtu.be/Yjv7kQwoodc](https://youtu.be/Yjv7kQwoodc)

---

## What problem does this solve?

When BrightFlow Digital closes a deal, someone still has to set the client up by hand: create a folder, write a welcome email, build a checklist, and log it somewhere the team can track. That takes the coordinator two to three hours, and it looks a little different every time depending on who's doing it and what they remember. With eight to ten active clients and new deals closing regularly, that inconsistency shows up as slower kickoffs and the occasional missed step.

## Why it matters

A coordinator's time is worth more spent on judgment calls than repetitive setup work. And a client's first impression of an agency often comes from how organized the kickoff feels — a folder that's missing a piece, or a welcome email that goes out a day late, undercuts the pitch before the work even starts. Standardizing the sequence removes both problems at once: faster kickoffs, and the same quality bar regardless of who's on shift when the deal closes.

## What it connects to

This project picks up exactly where [Project 1: Client Intake & Qualification](../Project-01-Client-Intake/README.md) leaves off. Project 1 writes qualified leads into the Deals and Contacts sheets in BrightFlow CRM. Project 2 watches that same Deals sheet for a Stage change to "Closed Won," then does the rest — no separate intake point, no duplicate data entry.

It also reuses BDOS's shared infrastructure unchanged: the **Log Activity** and **Error Handler** scenarios, the **Activity_Log** and **Error_Log** sheets, and the Telegram bot, all built in Project 1.

## How it works

1. A coordinator changes a deal's Stage to "Closed Won" in BrightFlow CRM.
2. A webhook-based Watch Changes trigger picks up that edit instantly — no polling.
3. A router filters for Closed Won specifically; anything else passes through with no action.
4. A Search Rows lookup finds the matching Contacts row by Company, since Deals itself carries no client name or email.
5. Google Gemini AI generates a personalized welcome email and a setup checklist, scaled to the deal's service type and value.
6. A Set Variable module flags the client as "standard" or "premium" tier based on deal value.
7. Google Drive creates a client folder with a fixed four-subfolder structure: Contracts, Deliverables, Communication, Assets.
8. A new row goes into an Onboarding_Status tracking sheet.
9. Microsoft 365 (Outlook) sends the welcome email.
10. A follow-up sheet update confirms the email actually sent.
11. Telegram alerts the coordinator that the new client is ready, with a link to the folder and checklist.

Full technical detail lives in the [SDD](SDD-Project-2-Client-Onboarding.md), [Data Dictionary](Data-Dictionary-Project-2-Client-Onboarding.md), and [Deployment Guide](Deployment-Guide-Project-2-Client-Onboarding.md).

## What AI does

Google Gemini AI (native Make module, `gemini-2.5-flash-lite`) generates two things per client: a warm, personalized welcome email and a checklist of four to eight setup tasks specific to that client's service type. The prompt explicitly keeps these separate — the email stays a short, warm confirmation, and every actionable task lives only in the checklist, so neither field duplicates the other. Gemini's native module returns this output already parsed as JSON; no separate parsing step is needed.

## How reliability is handled

Every action module — the contact lookup, AI generation, folder creation, sheet writes, email send, and Telegram alert — logs to the shared Activity_Log and carries Make's **Retry** error directive: two attempts, one minute apart, with incomplete executions stored so nothing silently vanishes. If a step still fails after retrying, it routes to the shared Error Handler, which logs the failure with its exact error type and alerts the team over Telegram immediately.

Welcome Email Sent in the tracking sheet only ever flips to true after a real, confirmed send — never optimistically at row creation — so the tracker reflects what actually happened, not what was expected to happen.

## What business value it creates

- Setup time drops from two to three hours of manual work down to a single Stage change and a few minutes of automated processing.
- Every client gets the same folder structure and checklist rigor, regardless of who's coordinating that day.
- Checklist depth and email content scale automatically to deal size, so a premium client gets a noticeably different onboarding experience without anyone building a second manual process for it.
- The coordinator gets a single tracking sheet to check onboarding status across every client, instead of holding it in memory or a scattered personal doc.

## Known Open Items

- Deal Reference in Onboarding_Status uses the client's Company name, since BrightFlow CRM's Deals sheet has no dedicated deal ID column. Worth revisiting if the CRM grows.
- Duration (ms) in Activity_Log remains hardcoded to 0 across every BDOS project so far; real timing data is a natural fit for Project 5 (Monitoring).

## Repo Contents

```
Project-02-Client-Onboarding/
├── BRD-Project-2-Client-Onboarding.md
├── SDD-Project-2-Client-Onboarding.md
├── Data-Dictionary-Project-2-Client-Onboarding.md
├── Test-Plan-Project-2-Client-Onboarding.md
├── Deployment-Guide-Project-2-Client-Onboarding.md
├── Build-Guide-Project-2-Client-Onboarding.md
├── Demo-Script-Project-2-Client-Onboarding.md
├── diagrams/
│   ├── Project-2-Workflow-Diagram.svg
│   ├── Project-2-Architecture-Diagram.svg
│   └── Project-2-Data-Flow-Diagram.svg
└── README.md
```
