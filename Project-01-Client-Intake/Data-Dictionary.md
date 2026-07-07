# Data Dictionary
## Project 1: Client Intake & Qualification

**System:** BrightFlow Digital Operations System (BDOS)
**Version:** 1.0
**Date:** July 2026

---

## 1. BrightFlow CRM — Contacts

| Field | Type | Source | Example |
|---|---|---|---|
| Name | Text | Google Forms | Casper's Domaine |
| Email | Text | Google Forms | fcxndf102500@gmail.com |
| Company | Text | Google Forms | Casper's Domaine |
| Category | Text | Gemini AI, joined array | Ads, Content |
| Score | Number (1-10) | Gemini AI | 7 |
| Date Added | Date (YYYY-MM-DD) | Make, `formatDate(now)` | 2026-07-03 |

**Validation rules:**
- Name, Email, Company: required, pulled from the form's required fields. A submission missing any of these routes to the Router's Incomplete branch and never reaches this sheet.
- Category: comma-separated list, one to four values drawn from Web, Content, Ads, CRM Setup. Never a raw array or JSON fragment. If a row shows brackets or stray key-value pairs, Gemini returned malformed output; check the prompt schema.
- Score: whole number, 1 through 10. No decimals.
- Date Added: always today's date at write time, never client-supplied.

---

## 2. BrightFlow CRM — Deals

| Field | Type | Source | Example |
|---|---|---|---|
| Company | Text | Google Forms | Casper's Domaine |
| Stage | Text | Hardcoded | Open |
| Estimated Value | Number | `switch()` on budget range | 6500 |
| Category | Text | Gemini AI, joined array | Ads, Content |
| Score | Number (1-10) | Gemini AI | 7 |
| Date Opened | Date (YYYY-MM-DD) | Make, `formatDate(now)` | 2026-07-03 |

**Validation rules:**
- Stage: one of Open, Won, Lost. This scenario only ever writes Open. Won and Lost get set manually or by Project 2's onboarding flow.
- Estimated Value: midpoint of the client's selected budget range. Under $2K → 1500, $2K-$5K → 3500, $5K-$8K → 6500, $8K+ → 9000. Placeholder values; revisit against real client data once BrightFlow has actual deal history.
- Category and Score: same rules as Contacts. Both sheets pull from the same Gemini output for a given lead, so values should match exactly between the two rows for one submission.

**Naming convention:** Contacts and Deals share Company, Category, and Score as identical field names. This is deliberate. It keeps a lead traceable across both sheets without needing a separate ID column, since Company plus timestamp uniquely identifies a submission in this dataset's volume range.

---

## 3. BDOS Automation Log — Activity_Log

| Field | Type | Source | Example |
|---|---|---|---|
| Timestamp | Text (quoted date-time) | Webhook payload | 2026-07-03 06:54:22 |
| Project | Text | Hardcoded per module | Client Intake |
| Scenario | Text | Hardcoded per module | Lead Qualification |
| Module | Text | Hardcoded per module | Contacts Row Created |
| Status | Text | Hardcoded | Success |
| Record ID | Text | Company chip | Casper's Domaine |
| Details | Text | Built from Gemini output | Category: Ads, Content, Score: 7 |
| Duration (ms) | Number | Not currently populated | 0 |
| Execution ID | Text | Make's `executionId` variable | 9d936ad4660b45bc9b49c1630034745f |

**Validation rules:**
- Module: one of four fixed values per lead, one row per value: Contacts Row Created, Deals Row Created, Email Sent, Telegram Sent.
- Record ID: matches the Company value in Contacts and Deals for the same lead. Four Activity_Log rows share one Record ID per submission.
- Duration (ms): field exists in the schema but isn't wired to a real timing calculation yet. Currently always 0. Flag for Project 5's build, since Monitoring depends on this being real.
- Execution ID: must render as a plain alphanumeric string. If a row shows literal `{{` and `}}` characters around the ID, the field mapping typed the braces manually instead of using the resolved chip. Check every HTTP module writing to this sheet for the same mistake.

---

## 4. BDOS Automation Log — Error_Log

| Field | Type | Source | Example |
|---|---|---|---|
| Timestamp | Text (quoted date-time) | Webhook payload | 2026-07-03 07:30:22 |
| Project | Text | Hardcoded per module | Client Intake |
| Scenario | Text | Hardcoded per module | Lead Qualification |
| Error Type | Text | Hardcoded per module | Auth Failure |
| Error Message | Text | Raw error text | API key not valid |
| Retry Count | Number | Hardcoded, matches Break config | 2 |
| Resolution | Text | Hardcoded | Escalated |
| Record ID | Text | Company chip, or a test marker | TEST-FORCED-FAILURE |
| Execution ID | Text | Make's `executionId` variable | 611fcb9b8c174cfab7ed611077fc5e45 |

**Validation rules:**
- Error Type: one of three fixed values across all BDOS projects: API Timeout, Auth Failure, Bad Data. Keep this list closed. A fourth value fragments future pattern analysis across projects.
- Retry Count: always 2 for this project, since Break is configured for two retries before escalation. Matches the shared modules spec.
- Resolution: currently always Escalated, since this project has no automated recovery path beyond the retry. A future value like Auto-resolved would apply if a scenario is built to retry successfully without reaching this webhook at all.
- Record ID: a real Company name for genuine failures, or a placeholder like TEST-FORCED-FAILURE for intentional testing. Filter test rows out before treating this sheet as a production audit trail.

---

## 5. Cross-Sheet Naming Conventions

- **Category** always means the same thing everywhere it appears: a comma-separated string built from `join(16.Result.category; ", ")`, never a raw array, never a single forced value.
- **Score** is always the Gemini-assigned lead score, 1 through 10, identical across Contacts, Deals, and any Activity_Log Details string that references it.
- **Record ID** in the Automation Log tabs maps to **Company** in the CRM tabs. Same lead, different sheet, same identifying value.
- Date fields use `YYYY-MM-DD` with no time component. Timestamp fields use full date-time with a space separator, wrapped in quotes by Google Sheets' auto-formatting.
