# Deployment Guide
## Project 2: Client Onboarding
### BrightFlow Digital Operations System (BDOS)

---

## 1. Prerequisites

Confirm these before touching Make.com:

- Google account with access to the Deals and Contacts tabs in BrightFlow CRM, and the Onboarding_Status tab in the BDOS Automation Log spreadsheet. These are two separate spreadsheet files.
- The "Make for Google Sheets" add-on installed in BrightFlow CRM (Extensions → Add-ons → Get add-ons), required for the Watch Changes webhook trigger to work — Google Sheets has no native webhook of its own.
- Google Drive access with permission to create folders in the client workspace.
- Gemini API access through Make's native Google Gemini AI module (same connection Project 1 uses).
- Microsoft 365 Email (Outlook) account connected in Make. This project uses Outlook, not the Gmail account Project 1 sends from.
- Telegram bot token from Project 1's BotFather setup. Reuse it. Don't create a second bot.
- Log Activity and Error Handler webhook URLs from Project 1.

## 2. Spreadsheet Setup

Add the Onboarding_Status tab to the existing BDOS Automation Log spreadsheet. Columns, in order:

```
Timestamp | Client Name | Submission Date | Deal Reference | Onboarding Tier | Checklist Items | Folder Link | Welcome Email Sent | Status
```

Match column names exactly. Make references columns by header text in several modules, and a mismatch breaks the field mapping silently.

## 3. Google Drive Setup

Create one parent folder to hold all client folders, for example `BrightFlow Clients`. Note its folder ID from the URL. The scenario needs this ID as the destination for each new client's root folder.

No subfolder templates to build in advance. The scenario creates the four fixed subfolders (Contracts, Deliverables, Communication, Assets) inside each new client folder at runtime.

## 4. Build the Scenario in Make.com

### Step 1: Trigger

Add a Google Sheets — Watch Changes module. Point it at the Deals sheet in BrightFlow CRM. Set the watch column to Stage (Deals has no separate Status column; Stage is what carries "Closed Won"). This is a webhook-based Instant trigger, so there's no polling interval to configure. In BrightFlow CRM, go to Extensions → Make for Google Sheets → Settings, and paste in the webhook URL this module generates, pointed at Deals' Stage column. Watch New Rows won't work here since it only fires on a newly added row, not a stage update to an existing one.

### Step 2: Router

Add a Router immediately after the trigger. Create two routes:

- Route A: filter on Stage = "Closed Won"
- Route B: filter on Stage ≠ "Closed Won" (or leave unfiltered as a catch-all with no modules attached)

### Step 3: Contact Lookup

On Route A, add a Google Sheets — Search Rows module. Point it at the Contacts sheet in BrightFlow CRM. Filter: Company equals the Company value from the Watch Changes trigger output. This runs before AI generation, since Deals carries no client name or email — Contacts holds Name and Email, joined by Company.

Add error handling here too (see Step 11): if no matching Contacts row exists, the flow should error out rather than continue with blank name/email.

### Step 4: AI Generation

Add a Google Gemini AI — Generate a Response module. Connect the same Gemini credential Project 1 uses. Build the prompt with the client name and email (from Step 3's Search Rows output), service type (Deals → Category), deal value (Deals → Estimated Value), and the standard onboarding steps pulled from the Company Profile, pasted directly into the prompt text. Request strict JSON output matching the schema in the Data Dictionary: `welcome_email_body` and `checklist_items`.

Be explicit in the prompt that `welcome_email_body` should be a short, warm welcome message only (use `<br><br>` between paragraphs, since the Outlook module renders HTML) with no checklist content folded in, and that `checklist_items` must never come back as an empty array.

Test this module in isolation first. Run it against a sample deal and confirm the output returns clean values under `Result.welcome_email_body` and `Result.checklist_items` before wiring the rest of the flow to it. No separate Parse JSON module is needed — Gemini's native module already returns parsed output.

### Step 5: Onboarding Tier Variable

Add a Set Variable module. Name it `onboarding_tier`. Build the if/else logic on Deals → Estimated Value: below the confirmed threshold sets "standard," at or above it sets "premium."

Confirm the threshold against the Company Profile before entering the number. The BRD and Data Dictionary carry a placeholder ($4,000); replace it with the real figure from the profile.

### Step 6: Root Folder Creation

Add a Google Drive — Create a Folder module. Set the parent folder to the `BrightFlow Clients` ID from Step 3 of this guide's earlier setup section. Name the folder using the client name field from Step 3's Search Rows output (Contacts → Name), not the Company value from Deals.

### Step 7: Subfolder Creation

Add four more Google Drive — Create a Folder modules, each scoped to the root folder created in the previous step. Names: Contracts, Deliverables, Communication, Assets.

### Step 8: Onboarding Status Row

Add a Google Sheets — Add a Row module, targeting Onboarding_Status in BDOS Automation Log. Map each column as specified in the Data Dictionary — Client Name and nothing else pulls from Search Rows (Contacts); Deal Reference maps to Deals → Company, since there's no dedicated ID column. Join the checklist array with `join(checklist_items; ", ")` before writing it to the Checklist Items column. Set Welcome Email Sent to `false` here; it gets updated after the email actually sends.

### Step 9: Welcome Email

Add a Microsoft 365 Email (Outlook) — Send an Email module. Map the recipient to Search Rows (Contacts) → Email, not anything from Deals. Use one template with a conditional line for premium-tier clients. Populate the body from the AI's `welcome_email_body` field.

### Step 10: Confirm Send

Add a Google Sheets — Update a Row module immediately after Step 9, targeting Onboarding_Status. Map Row number to the row number output from Step 8's Add a Row module. Set Welcome Email Sent to `true`. This only runs if Step 9 succeeds, so the field only ever reflects a confirmed send.

### Step 11: Telegram Alert

Add a Telegram — Send a Message module. Reuse the bot connection from Project 1. Include the client name (from Search Rows), tier, and the folder link from Step 6.

### Step 12: Logging

After each module from Step 3 through Step 11, add an HTTP — Make a Request module pointed at the Log Activity webhook. Pass the project name, scenario name, module name, status, and record ID in the body, matching Project 1's payload structure.

### Step 13: Error Handling

On each module from Step 3 through Step 11, open the module's error handling settings and set the error directive to **Retry** (this is the current name in Make's interface for what earlier BDOS docs called Break; the five available directives are Skip, Retry, Resume, Commit, Rollback). Set 2 attempts, 1 minute apart. Enable Store Incomplete Executions in the scenario's general settings. Inside the error route, add an HTTP call to the Error Handler webhook.

## 5. Testing Before Go-Live

Run through the Test Plan in full before connecting this scenario to live client data:

1. Run HP-1 through HP-6 with test rows in Deals and matching rows in Contacts.
2. Run RT-1 through RT-4 to confirm router, trigger, and contact-lookup behavior.
3. Run EC-1 through EC-5 to confirm fallback behavior on missing data, special characters, duplicate names, malformed AI output, and an empty checklist.
4. Toggle Log Activity off and Error Handler on to run EP-1 through EP-5, per the free-tier constraint.
5. Toggle both project scenarios back to their normal state and run RG-1 and RG-2 to confirm Project 1 still works.

Delete all test rows, test folders, and test Telegram messages before going live.

## 6. Go-Live Checklist

- [ ] Onboarding_Status tab added with correct headers
- [ ] "Make for Google Sheets" add-on installed in BrightFlow CRM, webhook URL pasted in and pointed at Deals' Stage column
- [ ] `BrightFlow Clients` parent folder created, ID captured
- [ ] Search Rows (Contacts) module confirmed returning Name and Email for a test Company match
- [ ] Gemini prompt tested and returning clean `Result.welcome_email_body` and `Result.checklist_items`, checklist never empty, email body free of checklist content
- [ ] Tier threshold confirmed against the Company Profile, not the placeholder
- [ ] Update a Row module confirmed flipping Welcome Email Sent to true only after a real Outlook send
- [ ] All modules logging to Activity_Log
- [ ] All modules set to the Retry error directive with Store Incomplete Executions enabled
- [ ] Test data cleared from Sheets, Drive, and Telegram
- [ ] Scenario turned on and confirmed active (Watch Changes is webhook-based, no polling interval to set)
- [ ] Coordinator briefed on how to read the Onboarding_Status tab and what "Status: complete" means for them to set manually

## 7. Rollback Plan

If the scenario misbehaves after go-live, turn it off in Make.com immediately. This stops new triggers without affecting Project 1 or the shared Log Activity and Error Handler scenarios, since Project 2 runs as its own independent scenario. Any Deals rows that already flipped to Closed Won during the incident need manual onboarding until the fix ships and the scenario goes back on.

## 8. Known Constraints at Deployment

- Free-tier cap of two active scenarios. Log Activity, Error Handler, and this onboarding scenario add up to three. Keep Log Activity and this scenario active for normal operation; switch to Error Handler only during dedicated error-path testing.
- Confirm `gemini-2.5-flash-lite` is still the current model at the time of this build. Check Google's model documentation directly rather than assuming Project 1's choice still holds.
- Duration (ms) in Activity_Log stays hardcoded to 0, consistent with Project 1.
