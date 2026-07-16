# Business Requirements Document
## Project 4: Executive Dashboard

**BrightFlow Digital Operations System (BDOS)**
Status: Draft
Repo path: `Project-04-Executive-Dashboard/documentation/BRD.md`

---

## 1. Business Context

BrightFlow Digital runs six people across 8-10 active clients and 40-60 inbound leads a month. Three BDOS projects already generate operational data: qualified leads and deals (Project 1), onboarding checklists and folder structures (Project 2), and meeting-driven follow-up tasks (Project 3). None of that data currently rolls up anywhere the founder or managers can read without asking someone to pull it together by hand.

## 2. Problem Statement

Two recurring pain points drove this project:

- **Managers compile weekly reports manually.** Pipeline value, client status, and task load each live in a different sheet, so producing a status update means opening four tabs and doing the math by hand every week.
- **The founder has no direct pipeline visibility.** Checking how the business is doing right now means interrupting someone else's work to ask for numbers, rather than looking somewhere and finding an answer.

## 3. Objectives

1. Give BrightFlow leadership a single place to see current pipeline value, win rate, active client count, and task completion rate.
2. Pull those numbers automatically from data the other three projects already produce, so no one re-enters anything by hand.
3. Keep the numbers current without a manual refresh step — open the dashboard, see today's state.

## 4. Data Sources

All four sources already exist in the BDOS Automation Log and BrightFlow CRM:

| Source | Sheet | Fields used |
|---|---|---|
| Pipeline value, win rate | BrightFlow CRM → `Deals` | Company, Stage, Estimated Value |
| Active client count | BrightFlow CRM → `Contacts` | Company, Date Added |
| Onboarding progress | BDOS Automation Log → `Onboarding_Status` | Client Name, Onboarding Tier, Status, Submission Date |
| Task completion rate | BDOS Automation Log → `Meeting_Tasks` | Client, Owner, Status, Due Date |

**Known data-shape constraint:** the automation writes `Date Added`, `Date Opened`, `Onboarding Tier`, and `Status` as quoted strings, not plain values. The dashboard's formulas and any date parsing must account for this — stripping quotes is a build-time concern, not a source-data fix, since the quotes are the automation's actual output shape.

**Data gap — resolved before build.** At BRD time, `Deals` and `Onboarding_Status` held a single real client's worth of history. Test data covering four companies across all three Deal stages (Open, Closed Won, Lost) was added before formulas were written, and all aggregation formulas were validated against that multi-company set rather than a sample of one — including a deliberate case (Northline, Vega) where no Onboarding_Status row exists yet, to confirm the dashboard doesn't error on a client that hasn't reached onboarding.

## 5. Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Dashboard displays total pipeline value, broken down by Deal Stage (Open, Closed Won, Lost — confirmed against real sheet data during build; "Lost" is the actual value used, not "Closed Lost"). |
| FR-2 | Dashboard displays win rate as Closed Won ÷ (Closed Won + Lost). |
| FR-3 | Dashboard displays active client count, defined as a distinct Company present in Contacts. |
| FR-4 | Dashboard displays onboarding status breakdown (in_progress vs. completed) across active onboarding records. |
| FR-5 | Dashboard displays task completion rate across Meeting_Tasks, defined as Completed ÷ total tasks. |
| FR-6 | Dashboard displays at least one chart per metric group (pipeline by stage, task completion) rendered from live formulas, not static values. |
| FR-7 | All dashboard values recalculate automatically as source sheets update — no manual refresh action required. |

## 6. Out of Scope

- Predictive or forecasted pipeline figures. This project reports current and historical state only.
- Automated distribution of the dashboard (e.g., scheduled email or Telegram push of a snapshot). Logged as a future enhancement below.
- Editing source data from the dashboard. This is a read-only reporting layer.
- Per-client detail drill-downs beyond what the four source sheets already show natively.

## 7. Technical Approach (summary — full detail in SDD)

- **No new Make.com scenario logic is required to generate the dashboard itself.** The four source sheets are already populated by Projects 1-3's existing scenarios.
- The dashboard is a new `Dashboard_Summary` tab in the BDOS Automation Log, using native Google Sheets formulas (`QUERY`, `SUMIFS`, `COUNTIFS`) to aggregate the four source tabs, with native Google Sheets charts reading from that tab.
- This choice was made over Google Apps Script for the initial build: no Marketplace add-on risk (per the Project 3 Form Ranger failure), no script deployment or quota management, and it satisfies the stated business need — visibility without asking someone to compile it — directly.
- A Make.com scenario may still be involved if a periodic health-check or data-quality log entry is warranted (e.g., logging when Deals data appears stale), to be confirmed in the SDD.

## 8. Future Enhancements (explicitly deferred)

- **Apps Script push notification.** A weekly rendered snapshot (PDF or image) sent via the existing Outlook or Telegram integration, for leadership who want a push rather than a pull. Not required to meet the stated objectives; a clean addition once the core dashboard is proven.

## 9. Success Criteria

- A manager or the founder can open one tab and read current pipeline value, win rate, active client count, onboarding status, and task completion rate without asking anyone to compile numbers.
- All figures update automatically when Projects 1-3's scenarios write new rows — no manual entry into the dashboard tab itself.
- The dashboard's calculations are verified against test data spanning multiple companies and all three Deal stages, not a single-client sample.

## 10. Stakeholders

| Role | Interest |
|---|---|
| Founder | Pipeline visibility without requesting a manual pull |
| Managers | Faster weekly reporting, less manual sheet-hopping |
| Automation Consultant (Renz) | Demonstrates read-side aggregation and reporting on top of existing BDOS data, without introducing new third-party build risk |
