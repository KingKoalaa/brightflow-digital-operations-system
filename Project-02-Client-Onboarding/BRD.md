# Business Requirements Document
## Project 2: Client Onboarding
### BrightFlow Digital Operations System (BDOS)

---

## 1. Problem Statement

BrightFlow Digital's coordinator spends 2-3 hours setting up each new client by hand: creating a folder, writing a welcome email, building a checklist, and updating a tracker. The process changes slightly every time depending on who remembers which steps. With 8-10 active clients and new deals closing regularly, that inconsistency shows up in slower kickoffs and occasional missed steps like a folder that never gets shared or a checklist item nobody tracks.

Project 1 already qualifies leads and writes them to the Deals sheet with a priority tag. The gap sits right after that: once a deal moves to Closed Won, nothing automated happens. The coordinator starts from a blank slate every time.

## 2. Business Objectives

- Cut onboarding setup time from 2-3 hours to under 15 minutes of coordinator review.
- Standardize the setup sequence so every client gets the same folder structure, checklist, and welcome email regardless of who closed the deal.
- Give the coordinator one place to see onboarding status per client instead of tracking it in their head or a scattered doc.
- Scale the checklist to deal size. An $8K client and a $2K client need different setup depth, and the system should reflect that automatically.

## 3. Scope

### In Scope

- Trigger on a stage change in the existing Deals sheet (Closed Won).
- A lookup on the Contacts sheet, joined by Company, to pull the client name and email Deals itself doesn't carry.
- AI-generated welcome email and setup checklist, personalized from the joined Contacts and Deals data.
- Client folder creation in Google Drive with a consistent subfolder structure.
- A new Onboarding_Status tracking tab.
- Reuse of the shared Log Activity and Error Handler scenarios, unchanged.

### Out of Scope

- Contract generation or e-signature. BrightFlow handles that manually before marking a deal Closed Won.
- Payment or invoicing setup.
- Anything covered by Project 3 (AI Operations Assistant) or Project 5 (Monitoring).

## 4. Trigger Condition

A Watch Changes module — a webhook-based Instant trigger, not a polling one — on the Deals sheet's **Stage** column in BrightFlow CRM detects a change to "Closed Won." (Deals has no Status column; Stage is the field that carries this value.) This keeps Project 2 connected to Project 1's output instead of introducing a second intake point. The coordinator's only manual action is updating that one cell.

## 5. Functional Requirements

| ID | Requirement |
|----|-------------|
| FR-1 | System detects a Deals row changing Stage to Closed Won and starts the onboarding flow. |
| FR-2 | System routes on Stage the same way Project 1 routes on submission completeness: a clear branch for Closed Won, everything else falls through untouched. |
| FR-3 | System looks up the matching Contacts row by Company to retrieve the client's name and email, since Deals doesn't carry contact details directly. |
| FR-4 | System generates a welcome email and setup checklist via a native AI module, using the joined Contacts and Deals fields as input. |
| FR-5 | System sets an onboarding-complexity flag based on deal value, using Set Variable with if/else rather than a Filter, so every client continues through the flow while carrying the right flag. |
| FR-6 | System creates a Google Drive folder for the client with a standard subfolder structure. |
| FR-7 | System writes a new row to Onboarding_Status with client name, deal reference, submission date, checklist items, and completion state. |
| FR-8 | System sends the welcome email via Microsoft 365 Email (Outlook) using one flexible template that adapts to the complexity flag, not several rigid templates. |
| FR-9 | System updates the Onboarding_Status row's Welcome Email Sent field to true once the email module confirms delivery. |
| FR-10 | System sends a Telegram notification to the coordinator confirming the new client is ready, with a link to the folder and checklist. |
| FR-11 | System logs each action module to the shared Activity_Log via the existing Log Activity webhook. |
| FR-12 | System routes any failure to the existing Error Handler webhook, following the same Retry-based pattern as Project 1. |

## 6. Data Sources

- **Deals sheet** (BrightFlow CRM): Company, Stage, Estimated Value, Category, Score, Date Opened. Stage drives the trigger; Estimated Value drives the tier flag; Category is used as the service type; Company is the join key to Contacts.
- **Contacts sheet** (BrightFlow CRM): Name, Email, Company, Category, Score, Date Added. Looked up via Company match; supplies the client's actual name and email for the welcome message and folder naming.
- **BrightFlow Company Profile**: service tiers and standard onboarding steps per tier, used to shape the AI-generated checklist.

## 7. Success Criteria

- A deal marked Closed Won produces a populated client folder, a sent welcome email, and a tracked checklist row within a few minutes, with no coordinator input beyond the status change.
- The checklist depth visibly differs between a low-value and high-value client.
- Every action module writes to Activity_Log, and a forced failure writes to Error_Log and fires a Telegram alert, matching Project 1's reliability bar.

## 8. Constraints Carried from Project 1

- Free-tier cap of two active scenarios. Testing the error path requires toggling Log Activity off and Error Handler on, same as Project 1.
- Retry pattern: Make's **Retry** error directive (the current name for what Project 1's docs called Break), 2 attempts, 1 minute apart, Store Incomplete Executions enabled.
- Native AI modules only. No raw HTTP with hand-built JSON bodies.
- Confirm current Gemini model availability at build time; `gemini-2.5-flash-lite` was current as of Project 1 but Google's lineup shifts.
- Watch Changes requires the "Make for Google Sheets" add-on installed in BrightFlow CRM, with the generated webhook URL pasted into the add-on's settings, since Google Sheets has no native webhook of its own.

## 9. Open Items

- Duration (ms) in Activity_Log remains hardcoded to 0 in Project 1 and Project 2 alike. Project 5 (Monitoring) will need this working eventually.
- Onboarding tier dollar threshold (standard vs. premium) needs confirming against the Company Profile's actual pricing tiers before the number is finalized in the Set Variable formula.
