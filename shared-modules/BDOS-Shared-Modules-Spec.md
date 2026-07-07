# BDOS Shared Modules: Logging & Error Handling

*Build these two modules before Project 1. Every scenario in BDOS calls them.*

---

## 1. Automation Log — Google Sheet

Create one spreadsheet: **BDOS Automation Log**. Every project writes to the same tab.

### Sheet: `Activity_Log`

| Column | Field | Type | Example |
|---|---|---|---|
| A | Timestamp | Datetime | 2026-07-02 14:32:10 |
| B | Project | Text | Client Intake |
| C | Scenario | Text | Lead Qualification |
| D | Module | Text | AI Categorization |
| E | Status | Text | Success / Failed / Retried |
| F | Record ID | Text | Lead ID or Client ID |
| G | Details | Text | Short summary of what happened |
| H | Duration (ms) | Number | 1240 |
| I | Execution ID | Text | Make's internal execution ID |

Every project write's a row after each major step, not after every micro-action. "Lead scored," "Folder created," "Email sent" — each gets a row. A single form field being read doesn't.

### Sheet: `Error_Log`

| Column | Field | Type | Example |
|---|---|---|---|
| A | Timestamp | Datetime | 2026-07-02 14:35:00 |
| B | Project | Text | Client Onboarding |
| C | Scenario | Text | Welcome Doc Generation |
| D | Error Type | Text | API Timeout / Auth Failure / Bad Data |
| E | Error Message | Text | Raw error text from Make |
| F | Retry Count | Number | 2 |
| G | Resolution | Text | Auto-resolved / Escalated / Manual fix needed |
| H | Record ID | Text | Client ID tied to the failure |
| I | Execution ID | Text | Make's internal execution ID |

Two sheets, not one. Activity is routine and high-volume. Errors need to stand out, and mixing them into one long log buries the signal you actually care about.

---

## 2. Log Activity Module (Reusable Subscenario)

Build this once as a Make scenario with a **webhook trigger**, then call it from every other scenario via HTTP module.

**Input (JSON body from calling scenario):**
```json
{
  "project": "Client Intake",
  "scenario": "Lead Qualification",
  "module": "AI Categorization",
  "status": "Success",
  "record_id": "LEAD-0091",
  "details": "Scored 8/10, categorized as High Priority",
  "duration_ms": 1240
}
```

**What it does:**
1. Receives the webhook payload
2. Adds a timestamp and grabs the execution ID from Make's built-in variables
3. Writes one row to `Activity_Log`

Every scenario calls this the same way: an HTTP POST at the end of each major step, firing and forgetting. Don't make the calling scenario wait for a response. Logging should never slow down the actual work.

---

## 3. Error Handler Module (Reusable Error Route)

Attach Make's native error handler to every module that calls an external API (OpenAI, Gemini, Claude, Gmail, Drive). Route it into this shared logic.

### Retry Logic

1. **First failure**: wait 30 seconds, retry.
2. **Second failure**: wait 2 minutes, retry.
3. **Third failure**: stop retrying. Log to `Error_Log` with `Resolution: Escalated`. Fire the Telegram alert.

Two retries covers the two most common failure modes: brief API hiccups and rate limits that clear within a couple minutes. A third failure usually means something structural — bad credentials, a malformed request, a downed service — that a retry won't fix. Alert a human instead of retrying forever.

### Error Classification

Tag every error with one of three types before logging:

- **API Timeout**: the request took too long or the service didn't respond
- **Auth Failure**: invalid or expired credentials, permission denied
- **Bad Data**: the input didn't match what the module expected (empty field, wrong format)

This classification lets you scan `Error_Log` later and spot patterns. Ten "Auth Failure" rows in a week means a token expired. Ten "Bad Data" rows means your form validation has a hole.

### Telegram Alert Format

```
🚨 BDOS Error Alert

Project: Client Onboarding
Scenario: Welcome Doc Generation
Error Type: Auth Failure
Record: CLIENT-0034
Retries: 2 (both failed)

Message: Google Docs API returned 401 — token expired

Time: 2026-07-02 14:35:00
```

Keep it scannable. Whoever reads this on their phone needs to know what broke, where, and how bad it is, without opening Make.

---

## 4. Telegram Bot Setup

1. Open Telegram, search for **@BotFather**, start a chat.
2. Send `/newbot`. Follow the prompts for a name and username (must end in "bot," e.g. `BrightFlowAlertsBot`).
3. BotFather returns a **bot token**. Save it. This goes into the Make.com Telegram connection.
4. Add the bot to the channel or group you want alerts sent to, or start a direct chat with it.
5. Send any message to the bot so Telegram registers the chat.
6. Fetch your **chat ID**: visit `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` in a browser after step 5. Look for `"chat":{"id":...}` in the response.
7. In Make.com, add a Telegram connection using the bot token. Use the chat ID as the destination in the Telegram module.

Test with a manual "Hello from BDOS" message before wiring it into the error handler. Confirming delivery here saves you from debugging a silent alert failure later, when you actually need the alert.

---

## 5. How Each Project Uses These

Every scenario in Projects 1-4 follows the same pattern:

1. Do the work (qualify a lead, create a folder, summarize a meeting).
2. Call **Log Activity** after each major step succeeds.
3. Wrap external API calls in Make's error handler, routed to the **Error Handler** logic above.
4. Project 5 (Monitoring System) reads both sheets to build the audit dashboard. No new logging code needed there. It's a read-only layer on top of what the other four projects already write.

This is what makes the "reusable modules" claim in your design principles actually true, instead of a line in a README nobody checks.
