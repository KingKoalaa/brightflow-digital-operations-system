# Solution Design Document
## Project 1: Client Intake & Qualification

**System:** BrightFlow Digital Operations System (BDOS)
**Version:** 1.1
**Date:** July 2026

---

## Note on Email Provider

This scenario originally used Gmail, and Project 1's demo video was recorded on that version. The live scenario was later rebuilt to use Microsoft 365 Email (Outlook), matching the standard adopted from Project 2 onward, so every project in BDOS now uses the same provider. The demo video was not re-recorded, since the change is a connector swap with no visible difference in behavior, output, or the lead's experience. Every reference to email delivery in this document reflects the current, live Outlook version.

---

## 1. System Overview

A lead fills out the BrightFlow intake form. Make.com picks up the submission, sends it to an AI model for scoring and categorization, writes the result to two Google Sheets, emails the lead, and pings the assigned account manager on Telegram. The whole sequence runs in under a minute, with no human touching it unless something breaks.

## 2. Workflow

1. Lead submits the Google Form.
2. Make triggers on the new form response.
3. A router splits the flow based on which fields the lead filled in (some fields are optional, and the AI prompt needs to know what's missing).
4. The AI module reads the submission and returns three things: a category (Web, Content, Ads, or CRM Setup), a score from 1 to 10, and a one-line justification.
5. A filter checks the score. Anything at 4 or below still gets logged and replied to, but skips the "high priority" Telegram alert.
6. Make writes a row to the CRM sheet (Contacts) and the Deals sheet, using the category and score to route the assignment.
7. Make sends the lead a reply email, template chosen by category.
8. Make sends a Telegram message to the assigned account manager, tagged by score.
9. Make calls the Log Activity webhook after each major step.
10. Any module calling an external API (the AI request, Outlook, Telegram) carries the shared error handler from the two-retry pattern built earlier.

## 3. Architecture

```
Google Form
    │
    ▼
Make.com Trigger (Watch Form Responses)
    │
    ▼
Router (check required fields)
    │
    ▼
AI Categorization Module
    │
    ├──▶ Google Sheets: Contacts (Add Row)
    ├──▶ Google Sheets: Deals (Add Row)
    ├──▶ Outlook: Send Reply
    └──▶ Telegram: Notify Account Manager
    │
    ▼
Log Activity Webhook (fires after each branch completes)
```

Every external call in this chain (AI request, Outlook, Telegram) sits inside its own error-handler route, wired to the shared `BDOS — Error Handler` scenario built in the shared modules phase.

## 4. Module List

| # | Module | Purpose |
|---|---|---|
| 1 | Google Forms — Watch Responses | Trigger |
| 2 | Router | Split flow by field completeness |
| 3 | AI Module (OpenAI/Gemini/Claude) | Categorize and score the lead |
| 4 | Google Sheets — Add Row (Contacts) | Log the lead as a contact |
| 5 | Google Sheets — Add Row (Deals) | Open a pipeline entry |
| 6 | Filter | Route by score threshold |
| 7 | Outlook — Send Email | Reply to the lead |
| 8 | Telegram — Send Message | Notify the account manager |
| 9 | HTTP — Call Log Activity Webhook | Record each completed step |

## 5. APIs

- **Google Forms API** (via Make's native connector) — trigger on new responses.
- **AI Model API** — one of OpenAI, Gemini, or Claude. Final selection depends on a scoring-consistency test run during build: send the same 10 sample leads to each model, compare score variance, pick the tightest one.
- **Microsoft 365 Email API** (Outlook, via Make's native connector) — send the reply.
- **Telegram Bot API** — send the notification, using the bot built in the shared modules phase.
- **Google Sheets API** (via Make's native connector) — write to Contacts and Deals.

## 6. Authentication

- Google account connection (Forms, Sheets) established once in Make.com, reused across BDOS scenarios that touch Google services.
- AI model API key stored in Make's connection vault, not hardcoded into any module.
- Microsoft 365 account connection, established for this scenario's Outlook module, matching the connection pattern used by Projects 2 through 5.
- Telegram bot token stored in the existing connection built during the shared modules setup. This scenario reuses it rather than creating a new one.

## 7. Error Handling

Every module that hits an external API carries the two-retry pattern from the shared Error Handler build: retry once at 1 minute, retry again at 1 minute, then route to the `BDOS — Error Handler` webhook on the third failure (matching Make's actual Retry directive, not the originally planned 30-second interval).

Specific to this scenario:
- **AI module failure**: classified as API Timeout or Bad Data (if the AI returns an unparseable category). Escalates with the lead's raw form data attached, so a human can categorize manually without re-reading the whole Sheet.
- **Outlook failure**: classified as API Timeout or Auth Failure. The lead still gets logged to Contacts and Deals even if the reply email fails, since losing the lead record is worse than a delayed email.
- **Telegram failure**: logged but does not block the rest of the flow. A missed notification is recoverable by checking the Sheet directly.

## 8. Retry Logic

Matches the shared spec exactly: 2 attempts, 1 minute apart, then escalate. No project-specific override needed here.

## 9. Logging Strategy

Each of the four action branches (Contacts row, Deals row, email sent, Telegram sent) fires its own Log Activity call after completing, rather than one combined log at the end of the whole scenario. This means a partial failure still leaves a clear record of what succeeded before the break, instead of an all-or-nothing log entry that hides which step actually failed.
