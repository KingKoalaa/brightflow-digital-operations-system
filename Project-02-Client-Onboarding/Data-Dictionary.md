# Data Dictionary
## Project 2: Client Onboarding
### BrightFlow Digital Operations System (BDOS)

---

## 1. Onboarding_Status Sheet

New tab in the BDOS Automation Log spreadsheet. This is a separate file from BrightFlow CRM, which holds the Deals and Contacts sheets referenced throughout this document.

| Column | Type | Source | Description |
|--------|------|--------|--------------|
| Timestamp | DateTime | Make (auto) | When the row was written |
| Client Name | String | Contacts sheet, via Search Rows lookup | Pulled from the Contacts row matched to the Deals row by Company |
| Submission Date | DateTime | Deals sheet | Date the deal's Stage moved to Closed Won. Distinguishes which row is the latest when two clients share a name. |
| Deal Reference | String | Deals sheet | Company name — Deals has no dedicated ID column, so Company stands in as the reference |
| Onboarding Tier | String (enum: standard, premium) | Set Variable output | Drives email content |
| Checklist Items | String | Gemini AI output, joined | Flattened array from `checklist_items`, joined with `join(9.Result.checklist_items; ", ")` |
| Folder Link | URL | Google Drive | Link to the client's root folder |
| Welcome Email Sent | Boolean | Make (auto) | False at row creation; updated to true by a separate Update a Row module once Outlook confirms send |
| Status | String (enum: in_progress, complete) | Coordinator or Make | Set to `in_progress` on row creation; coordinator updates to `complete` after manual checklist review |

## 2. Source Sheet Schemas (BrightFlow CRM)

**Deals**

| Column | Notes |
|--------|-------|
| Company | Join key to Contacts |
| Stage | Trigger field; fires the scenario when set to "Closed Won" |
| Estimated Value | Feeds the onboarding_tier Set Variable logic |
| Category | Used as service type in the Gemini prompt |
| Score | Duplicated on Contacts by design; not used in Project 2's flow |
| Date Opened | Not directly used by Project 2 |

**Contacts**

| Column | Notes |
|--------|-------|
| Name | Client name, used in the welcome email, Telegram message, and folder naming |
| Email | Welcome email recipient |
| Company | Join key to Deals |
| Category | Not used in Project 2's flow (duplicate of Deals' Category) |
| Score | Duplicated from Deals by design; not used in Project 2's flow |
| Date Added | Not directly used by Project 2 |

Neither sheet has a dedicated unique ID column. The Search Rows lookup joins the two by matching Company, and Deal Reference in Onboarding_Status uses Company as its stand-in identifier.

## 3. Gemini AI Output Schema

The prompt requests strict JSON with two fields.

```json
{
  "welcome_email_body": "string",
  "checklist_items": ["string", "string", "..."]
}
```

**welcome_email_body** — a warm welcome message only, 3-4 short paragraphs, separated with `<br><br>` since the Outlook module renders the body as HTML. Referenced directly as `9.Result.welcome_email_body`, no separate parse module needed — Gemini's native module returns already-parsed output. Must not contain checklist or step-by-step content; that belongs only in checklist_items.

**checklist_items** — an array of 4-8 short, actionable task strings scoped to the client's service type. Must never come back as an empty array. Example for a standard-tier client:

```json
["Confirm signed contract on file", "Set up shared Drive access", "Schedule kickoff call", "Add client to project tracker"]
```

A premium-tier client's array runs longer and includes tier-specific steps, for example a dedicated account manager introduction or a custom reporting setup.

## 4. Fixed Folder Structure

Applies to every client regardless of tier.

```
[Client Name]/
  Contracts/
  Deliverables/
  Communication/
  Assets/
```

| Folder | Purpose |
|--------|---------|
| Contracts | Signed agreements, SOWs |
| Deliverables | Finished work product for the client |
| Communication | Email threads, call notes, meeting recordings |
| Assets | Brand files, credentials, reference material the client supplies |

## 5. Onboarding Tier Thresholds

**Confirm against the BrightFlow Company Profile before build.** Placeholder values below, based on the profile's stated $2K-$8K monthly client value range:

| Tier | Deal Value |
|------|-----------|
| Standard | Below $4,000 |
| Premium | $4,000 and above |

## 6. Relationship to Existing Sheets

| Sheet | Relationship to Project 2 |
|-------|---------------------------|
| Deals (in BrightFlow CRM) | Source of the trigger. Stage column change to Closed Won starts the flow. Estimated Value feeds the tier variable. Company is the join key used to look up the matching Contacts row. |
| Contacts (in BrightFlow CRM) | Looked up via a Search Rows module, matched by Company. Source of client name and email for the welcome message and folder naming. |
| Activity_Log (shared) | Receives one row per action module via the existing Log Activity webhook. |
| Error_Log (shared) | Receives failure rows via the existing Error Handler webhook, unchanged from Project 1. |

## 7. Duplicate Client Names

Two clients can share a name. Google Drive auto-suffixes a duplicate folder name on its own, so folder creation never collides. The Onboarding_Status sheet needs its own way to tell the rows apart: the Submission Date column marks which row is the latest deal, so the coordinator can sort by that column and pick the right client if a name repeats.

## 8. Open Items

- Confirm the standard/premium dollar threshold against the Company Profile's actual pricing tiers.
- Confirm whether `checklist_items` needs a maximum length cap for the joined string to stay readable in the sheet cell and in the Telegram notification.
