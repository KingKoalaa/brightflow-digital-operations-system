# Deployment Guide
## Project 1: Client Intake & Qualification

**System:** BrightFlow Digital Operations System (BDOS)
**Version:** 1.0
**Date:** July 2026

---

## 1. Prerequisites

Before deploying this scenario, confirm the shared BDOS infrastructure exists and runs. This project depends on it.

- **BDOS — Log Activity** scenario, live, tested
- **BDOS — Error Handler** scenario, live, tested
- **BDOS Automation Log** Google Sheet, with `Activity_Log` and `Error_Log` tabs
- Telegram bot created and connected in Make.com

If any of these don't exist yet, build them first. Details in `BDOS-Shared-Modules-Spec.md` and `BDOS-Build-Guide-Shared-Modules.md`.

---

## 2. Required APIs and Accounts

| Service | Purpose | Setup |
|---|---|---|
| Google Forms | Lead intake | No account beyond an existing Google account |
| Google Sheets | CRM storage (Contacts, Deals) | Same Google account as Forms |
| Google Gemini AI | Lead categorization and scoring | API key from aistudio.google.com, free tier |
| Gmail | Automated reply to leads | Same Google account, connected via Make's Gmail module |
| Telegram Bot API | Team notifications | Bot created via @BotFather, shared across all BDOS projects |
| Make.com | Automation platform | Free tier works for this project's volume, with a two-active-scenario limit worth planning around |

---

## 3. Setup Instructions

### Step 1: Google Form

Create the intake form with these fields: Name (required), Email (required), Company (required), "What do you need help with?" (checkboxes: Website, Content Marketing, Paid Ads, CRM Setup), "Tell us about your project" (paragraph, required), "Monthly budget range" (multiple choice), "How soon do you want to start?" (multiple choice).

### Step 2: Google Sheets

Create **BrightFlow CRM** with two tabs, `Contacts` and `Deals`. Column headers and field definitions live in `Project-01-Data-Dictionary.md`. Column order matters, since every Make module maps by position and name together.

### Step 3: Gemini API Key

Go to aistudio.google.com, sign in, click **Get API key**, then **Create API key**. No billing setup required on the free tier. Save the key for the Make connection.

### Step 4: Telegram Bot (skip if already built)

Covered in full in `BDOS-Build-Guide-Shared-Modules.md`, Part 2. Reuse the existing bot rather than creating a new one for this project.

### Step 5: Build the Make Scenario

Full module-by-module steps live in `Project-01-Build-Guide.md`. Summary of the finished flow:

```
Google Forms (Watch Responses)
    │
    ▼
Router: Complete / Incomplete
    │
    ├── Incomplete → Telegram alert to ops coordinator, ends
    │
    └── Complete
         │
         ▼
    Google Gemini AI (Generate a Response, model gemini-2.5-flash-lite)
         │  [Error route: Break, 2 retries, 1 min apart → HTTP call to Error Handler webhook]
         ▼
    Set Variable (priority_tag)
         │
         ▼
    Google Sheets: Add Row (Contacts) → HTTP call to Log Activity webhook
         │
         ▼
    Google Sheets: Add Row (Deals) → HTTP call to Log Activity webhook
         │
         ▼
    Gmail: Send Email → HTTP call to Log Activity webhook
         │
         ▼
    Telegram: Send Message → HTTP call to Log Activity webhook
    ```

### Step 6: Connect Webhook URLs

Copy the webhook URLs from the already-live `BDOS — Log Activity` and `BDOS — Error Handler` scenarios. Paste them into the four Activity Logging HTTP modules and the one Error Handler HTTP module inside Gemini's error route.

---

## 4. Configuration Reference

**Gemini model:** `gemini-2.5-flash-lite`. Confirm this model still appears in Make's dropdown at deploy time; Google's model lineup shifts often, and Gemini 1.5 (the originally planned model) is already fully shut down as of this writing.

**Score threshold:** 5. Adjust the `if()` formula in the Set Variable module if BrightFlow's definition of "high priority" changes.

**Budget-to-value mapping:** Under $2K → 1500, $2K-$5K → 3500, $5K-$8K → 6500, $8K+ → 9000. Placeholder midpoints. Update the `switch()` formula in the Deals module once real client deal sizes are available.

**Retry settings:** 2 retries, 1 minute apart, on every module that calls an external API. Requires **Store incomplete executions** enabled in the scenario's settings menu, or the Break directive throws a configuration error on save.

---

## 5. Environment Variables and Secrets

No `.env` file. Make.com stores all credentials in its own connection vault, scoped per module.

| Credential | Where it lives |
|---|---|
| Google account (Forms, Sheets, Gmail) | Make connection, shared across BDOS scenarios |
| Gemini API key | Make connection, this scenario's Gemini module |
| Telegram bot token | Make connection, shared across BDOS scenarios |

Rotate the Gemini API key by generating a new one in AI Studio, then updating the existing Make connection rather than creating a duplicate. A duplicate connection breaks every module still pointed at the old one.

---

## 6. Known Constraints at Deploy Time

- Make's free tier caps active scenarios at two. Running this scenario alongside the shared Log Activity and Error Handler scenarios means toggling one off during forced-failure testing, since three would exceed the limit.
- Gemini's free tier rate-limits requests. Current lead volume (40-60/month) sits well under any reasonable ceiling, but a large volume spike would need this checked against Google's current published limits.
- No deduplication on repeat submissions from the same company. Acceptable at current scale, flagged in the Test Plan as a watch item.
