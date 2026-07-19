# BrightFlow Digital Operations System (BDOS)

A production-grade Make.com automation portfolio built around a fictional digital agency, BrightFlow Digital. Each project solves a real operational problem the agency would actually face, backed by full business and technical documentation.

Built by [Renz Lui Santos](https://github.com/KingKoalaa), an AI automation and business operations specialist.

---

## Why BrightFlow Digital

Most automation portfolios are a pile of disconnected Make.com scenarios: a Slack notifier here, a form-to-sheet script there. This one isn't that. Every project here belongs to one company, BrightFlow Digital, a 6-person agency serving small startups. That constraint forces every automation to solve a problem a real business actually has, not a problem invented to show off a Make.com feature.

The company profile, its team, its lead volume, its client budget range, lives in one shared reference document. Every project's Business Requirements Document pulls from it, so the five projects read as one operating system, not five unrelated demos.

## The Five Projects

| # | Project | Status | Solves |
|---|---|---|---|
| 1 | [Client Intake & Qualification](./Project-01-Client-Intake) | Live | Leads sat unread for a day or two before a human read and replied to them |
| 2 | [Client Onboarding](./Project-02-Client-Onboarding) | Live | New client setup takes hours of repetitive manual work |
| 3 | [AI Operations Assistant](./Project-03-AI-Operations-Assistant) | Live | Meeting summaries and follow-ups eat into billable time |
| 4 | [Executive Dashboard](./Project-04-Executive-Dashboard) | Live | Managers compiled weekly status reports by hand, and the founder had no way to check pipeline health without asking |
| 5 | [Automation Monitoring](./Project-05-Automation-Monitoring) | Live | Automation failures went unnoticed until a client asked why they never heard back |

---

## Shared Infrastructure

Two scenarios back every project in this system, built once and reused rather than rebuilt per project.

**BDOS — Log Activity.** A webhook-triggered scenario that writes a row to a shared Activity_Log every time any project completes a meaningful step. Called by HTTP request, not duplicated logic.

**BDOS — Error Handler.** A webhook-triggered scenario that catches failures after a two-retry pattern exhausts, logs the failure with a specific error type, and sends a Telegram alert within seconds.

Every project connects to both. The reliability story is real, provable by checking a shared log, not a line in a README nobody checks.

## Tech Stack

**Core:** Make.com, Google Sheets, Google Docs, Google Drive, Gmail, Google Calendar, Google Forms
**AI:** Google Gemini
**Notifications:** Telegram
**Documentation:** Markdown, SVG diagrams

## Documentation Standard

Every project ships with five documents: a Business Requirements Document, a Solution Design Document, a Data Dictionary, a Test Plan, and a Deployment Guide, plus a project-level README answering what problem it solves, why it matters, what it connects to, how it works, what AI does, how reliability is handled, and what business value it creates.

## Repository Structure

```
BrightFlow-Digital-Operations-System/
├── README.md
├── documentation/
│   └── BrightFlow-Company-Profile.md
├── shared-modules/
│   ├── BDOS-Shared-Modules-Spec.md
│   └── BDOS-Build-Guide-Shared-Modules.md
├── diagrams/
├── Project-01-Client-Intake/
├── Project-02-Client-Onboarding/
├── Project-03-AI-Operations-Assistant/
├── Project-04-Executive-Dashboard/
└── Project-05-Monitoring-System/
```

---

## About This Project

This portfolio exists to demonstrate business process analysis, solution architecture, and production-ready automation, not just familiarity with a no-code tool. Every design decision, including the ones that changed mid-build, stays documented rather than quietly erased, since a consultant's value shows up as much in how they handle a wrong turn as in a clean first attempt.
