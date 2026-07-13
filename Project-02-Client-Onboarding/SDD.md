# System Design Document
## Project 2: Client Onboarding
### BrightFlow Digital Operations System (BDOS)

---

## 1. Overview

This document specifies the Make.com scenario that runs Project 2. A coordinator changes a deal's Stage to Closed Won in the Deals sheet. The scenario looks up the matching contact, builds the client's Drive folder, generates a welcome email and checklist, writes an onboarding tracking row, sends the email and a Telegram alert, confirms the send back to the tracking row, and logs every step to the shared infrastructure from Project 1.

## 2. Scenario Flow

```
Google Sheets (Watch Changes: Deals, BrightFlow CRM) 
  → Router: Stage = Closed Won / Stage = anything else
      [anything else: end, no action]
      [Closed Won:
        → Google Sheets Search Rows (Contacts, BrightFlow CRM, matched by Company)
        → Google Gemini AI (Generate a Response): welcome email + checklist
        → Set Variable (onboarding_tier, if/else on deal value)
        → Google Drive: Create Folder (client name)
        → Google Drive: Create Folder x4 (subfolders, fixed structure)
        → Google Sheets Add Row (Onboarding_Status, BDOS Automation Log)
        → Microsoft 365 Email (Outlook) Send Email (welcome template)
        → Google Sheets Update a Row (Onboarding_Status: set Welcome Email Sent to true)
        → Telegram Send Message (coordinator alert)
        → HTTP call to Log Activity (one after each action module above)
      ]
```

## 3. Trigger

**Module:** Google Sheets — Watch Changes
**Spreadsheet:** BrightFlow CRM (the same file Project 1 writes Deals and Contacts rows to; separate from BDOS Automation Log, which holds Activity_Log, Error_Log, and Onboarding_Status)
**Sheet:** Deals (from Project 1)
**Watch column:** Stage (Deals has no separate Status column; Stage carries this value)
**Fires on:** Stage changes to "Closed Won"

Watch Changes is a webhook-based Instant trigger that fires on a cell update, unlike Watch New Rows which only fires on a newly added row. Since this scenario needs to catch a stage change on an existing Deals row rather than a new one, Watch Changes is the correct module. Being webhook-based, it fires as soon as the change happens rather than on a polling schedule, which gets the coordinator's update processed immediately instead of waiting on an interval.

Watch Changes relies on Google Sheets calling out to Make, which Sheets doesn't do natively. The "Make for Google Sheets" add-on must be installed in BrightFlow CRM (Extensions → Add-ons), with the webhook URL Make generates for this module pasted into the add-on's settings panel, pointed at the Deals sheet's Stage column.

## 4. Router Logic

Two branches on the Stage field:

- **Closed Won** — proceeds through the full onboarding flow below.
- **Anything else** — the row passes through with no action. This mirrors Project 1's Complete/Incomplete router: one condition gets the full treatment, everything else falls through cleanly instead of erroring.

## 5. Contact Lookup

**Module:** Google Sheets — Search Rows
**Spreadsheet:** BrightFlow CRM
**Sheet:** Contacts
**Filter:** Company equals the Company value from the Watch Changes trigger output

Deals carries no client name or email field directly — its columns are Company, Stage, Estimated Value, Category, Score, and Date Opened. Contacts holds the actual Name and Email fields, joined back to Deals via the shared Company field. This module runs immediately after the router, before AI generation, so every downstream module (email, folder naming, Telegram) can reference the looked-up Name and Email instead of Company.

## 6. AI Content Generation

**Module:** Google Gemini AI — Generate a Response
**Model:** `gemini-2.5-flash-lite` (confirm current availability at build time; Google's lineup shifted between Project 1's planning and build)

**Prompt inputs:** client name and email (from the Contacts lookup), service type (Deals → Category), deal value (Deals → Estimated Value), and the standard onboarding steps for that service tier, pasted directly into the prompt text from the BrightFlow Company Profile.

**Prompt requests strict JSON output** with two fields:
- `welcome_email_body`: a warm welcome message only, 3-4 short paragraphs, with `<br><br>` between paragraphs since the email renders as HTML. Must not contain checklist or step-by-step content.
- `checklist_items`: an array of 4-8 short, actionable setup task strings specific to the client's service type. Must never come back empty.

No separate JSON parse module needed. Google's native Gemini module returns already-parsed output directly under `Result`, for example `9.Result.welcome_email_body` and `9.Result.checklist_items`, following the pattern Project 1 established. A JSON module (Parse JSON) was tried during the build and removed once this was confirmed working; it adds an unnecessary step since Gemini's native module already does the parsing.

## 7. Onboarding Tier Variable

**Module:** Set Variable
**Variable name:** `onboarding_tier`
**Logic:** if/else on deal value (Deals → Estimated Value) — for example, below $4K sets "standard," $4K and above sets "premium"

A Filter would block lower-value deals from continuing. The variable pattern lets every client proceed through the same flow while carrying a flag that later modules (checklist length, email tone) can reference. Exact dollar threshold to confirm against the Company Profile's pricing tiers before build.

## 8. Folder Structure

Fixed structure for every client, regardless of tier. One root folder per client, four subfolders:

```
[Client Name]/
  Contracts/
  Deliverables/
  Communication/
  Assets/
```

Fixed rather than tier-dependent, since a thin structure is easy for the coordinator to build out manually if a client needs more, while a variable structure risks folders landing in inconsistent places across clients. Consistency here matters more than customization; the checklist and email content carry the tier-based personalization instead.

**Modules:** Google Drive — Create a Folder (root, named from the Contacts lookup's Name field, parented under the `BrightFlow Clients` folder), then four more Create a Folder calls scoped to the root folder's ID.

## 9. Onboarding Status Tracking

**New sheet tab:** `Onboarding_Status`, in the BDOS Automation Log spreadsheet (a separate file from BrightFlow CRM)

| Column | Description |
|--------|-------------|
| Timestamp | Row creation time |
| Client Name | From the Contacts lookup |
| Submission Date | Date the deal's Stage moved to Closed Won |
| Deal Reference | Company name (Deals has no dedicated ID column; Company stands in for it) |
| Onboarding Tier | standard / premium |
| Checklist Items | Joined string from the AI's checklist array |
| Folder Link | Root Drive folder URL |
| Welcome Email Sent | Boolean, false at row creation, updated to true after the email module confirms send |
| Status | in_progress / complete |

**Module:** Google Sheets — Add a Row

Checklist items array gets joined with `join(9.Result.checklist_items; ", ")` before writing, same pattern Project 1 uses for multi-value fields in Sheets and messages. Since Company names can repeat across different clients, Submission Date lets the coordinator sort Onboarding_Status to find the most recent row for a repeated name; Drive itself auto-suffixes any duplicate folder name, so no collision handling is needed there.

## 10. Welcome Email

**Module:** Microsoft 365 Email (Outlook) — Send an Email
**Template:** one flexible template, populated with the AI-generated body and adjusted by `onboarding_tier` (for example, premium clients get an added line about a dedicated kickoff call). Consolidating into one template avoids the four-template sprawl Project 1 corrected for.

Recipient is mapped from the Contacts lookup's Email field, since Deals carries no email address.

## 11. Confirming Send

**Module:** Google Sheets — Update a Row
**Sheet:** Onboarding_Status
**Row number:** mapped from the row number returned by the Add a Row module in Section 9
**Field updated:** Welcome Email Sent → true

This module sits immediately after the Outlook send module. Since it only runs once the send succeeds (and won't run at all if the Outlook module errors and its Retry directive fires instead), Welcome Email Sent only ever flips to true on a confirmed delivery, never optimistically at row-creation time.

## 12. Coordinator Notification

**Module:** Telegram — Send a Message
**Content:** client name (from the Contacts lookup), onboarding tier, and a link to the Drive folder and Onboarding_Status row.

Reuses the Telegram bot built in Project 1. No new bot setup needed.

## 13. Logging and Error Handling

Every action module (contact lookup, AI generation, folder creation, sheet writes, email send, Telegram send) pairs with an HTTP call to the shared Log Activity webhook, matching Project 1's one-log-per-action pattern.

Error handling reuses Project 1's retry pattern, under its current name in Make's interface: the **Retry** error directive (Make's five directives are Skip, Retry, Resume, Commit, and Rollback — there is no directive literally named "Break" in the current UI, though it behaves exactly as Project 1's docs described). Configure 2 retry attempts, 1 minute apart, with Store Incomplete Executions enabled at the scenario level, paired with an HTTP call to the Error Handler webhook inside the error route.

**Free-tier note:** testing the error path requires toggling Log Activity off and Error Handler on, same constraint as Project 1, since Make's free plan caps active scenarios at two.

## 14. Known Deviations to Watch

- Confirm `gemini-2.5-flash-lite` is still current before build; re-check Google's model lineup the same way Project 1 did.
- Confirm the deal-value threshold for `onboarding_tier` against the Company Profile before finalizing the Set Variable logic.
- Duration (ms) in Activity_Log stays hardcoded to 0, consistent with Project 1. Not wired to real timing in this project either.
- Email provider is Microsoft 365 (Outlook) for this project onward, not Gmail. Project 1 keeps its existing Gmail module unchanged.
