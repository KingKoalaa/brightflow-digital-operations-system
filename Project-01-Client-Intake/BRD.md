# Business Requirements Document
## Project 1: Client Intake & Qualification

**System:** BrightFlow Digital Operations System (BDOS)
**Prepared for:** BrightFlow Digital
**Version:** 1.0
**Date:** July 2026

---

## 1. Executive Summary

BrightFlow Digital receives 40-60 leads a month through a Google Form, referrals, and LinkedIn outreach. Right now, a human reads each one, decides if it's worth pursuing, updates a spreadsheet, and replies. That human is the ops coordinator, and the process takes a day or two per lead.

This project replaces the manual read-qualify-reply cycle with an automated pipeline. A lead submits the form. The system reads it, scores it, categorizes it, updates the CRM, sends a reply, and notifies the right person on the team, all within minutes instead of days.

## 2. Business Problem

Leads sit unread until someone has time to check the form inbox. By the time a founder gets a response, they've often already talked to two other agencies. BrightFlow loses deals not on quality or price, but on speed.

The current process also has no consistency. Different account managers score leads differently based on gut feeling, so two similar leads can get opposite treatment depending on who reads them first. The CRM sheet only updates when someone remembers to do it, so the founder's Friday pipeline number is frequently wrong.

## 3. Objectives

- Cut lead response time from 1-2 days to under 10 minutes.
- Apply one consistent scoring method to every lead, regardless of who's on shift.
- Keep the CRM sheet accurate in real time, with no manual entry step.
- Give the founder and account managers instant visibility into new leads through Telegram, without needing to open the spreadsheet.
- Log every step of the process so a failed or delayed lead can be traced and fixed.

## 4. Scope

**In scope:**
- Google Form as the single intake point for this system
- AI-based categorization (service type: web, content, ads, CRM setup) and lead scoring (1-10)
- Automatic row creation in the CRM sheet and the Deals sheet (per the BrightFlow Company Profile pipeline logic)
- Automated email reply, tone matched to the categorized service type
- Telegram notification to the relevant account manager based on category
- Activity logging via the shared Log Activity module
- Error handling via the shared Error Handler module

**Out of scope:**
- Leads arriving through channels other than the Google Form (referrals and LinkedIn messages stay manual for now, and are a candidate for a future phase)
- Contract generation or payment processing
- Any CRM beyond the Google Sheets-based Deals and Contacts structure defined in the Company Profile

## 5. Stakeholders

| Role | Interest |
|---|---|
| Founder/CEO | Faster response times close more deals. Wants pipeline visibility without asking the team for updates. |
| Account Managers | Want leads pre-qualified and routed to them, not buried in a shared inbox. |
| Ops Coordinator | Wants the repetitive read-and-reply work off their plate, freeing time for higher-value onboarding and client work. |

## 6. Assumptions

- The Google Form structure stays fixed once built. Adding or renaming fields requires updating the AI categorization prompt and the Sheets mapping.
- Account managers check Telegram regularly enough that a notification counts as a real alert, not something they'll miss for hours.
- Lead volume stays in the 40-60/month range this system is scoped for. A large volume jump (say, from a viral campaign) may need rate-limit handling not covered in this phase.

## 7. Constraints

- Built entirely on Make.com's free-to-mid-tier operation limits. High lead volume spikes could hit plan quotas.
- AI categorization runs on whichever model (OpenAI, Gemini, or Claude) gives the most consistent scoring in testing. Model choice gets finalized in the Solution Design Document, not here.
- Dependent on the shared Log Activity and Error Handler modules already built. This project doesn't duplicate that infrastructure.

## 8. Success Metrics

- 95% of leads receive an automated reply within 10 minutes of form submission.
- 100% of leads produce a corresponding row in both the CRM and Deals sheets, with zero manual entry.
- Lead scoring stays consistent within a 2-point range for similar leads, tested against a sample set during QA.
- Zero silent failures. Every error either resolves through the retry logic or triggers a Telegram alert.
