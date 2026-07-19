# Client Intake & Qualification

Part of the [BrightFlow Digital Operations System](../README.md), a five-project Make.com automation portfolio.

---

## What problem does this solve?

BrightFlow Digital gets 40-60 leads a month through a Google Form. Before this system, a human read each one, decided if it was worth pursuing, updated a spreadsheet by hand, and replied whenever they got to it. That gap between submission and reply ran one to two days. Founders shopping for an agency talk to the fastest responder first, and BrightFlow lost deals on speed, not quality.

## Why is it important?

A day-long response gap costs deals that a ten-minute response gap wouldn't. Beyond speed, the manual process had no consistency. Different account managers scored similar leads differently depending on gut feeling, and the CRM sheet only reflected reality when someone remembered to update it. This system replaces both problems at once: instant response, and one scoring method applied to every lead the same way.

## What applications are connected?

- **Google Forms** — the single intake point
- **Google Gemini AI** (`gemini-2.5-flash-lite`) — reads each submission, assigns a category, scores it 1-10
- **Google Sheets** — writes to a Contacts tab and a Deals tab, the lightweight CRM this system feeds
- **Microsoft 365 Email (Outlook)** — sends an automated reply matched to what the client actually asked for
- **Telegram** — notifies the team the moment a lead comes in
- **Make.com** — the automation platform running the whole flow

## How does the automation work?

A lead submits the form. A router checks whether the required fields are filled in. Complete submissions go to Gemini, which reads the company details, project description, budget, and timeline, then returns a category (or several, if the client checked more than one service) and a 1-10 score with a one-sentence justification. That output writes a row to Contacts and a row to Deals, triggers a personalized reply email, and sends a Telegram alert to the team, flagged as high priority if the score clears a threshold. Incomplete submissions skip straight to a manual-review alert instead of reaching the AI step at all, since a human should make the call on a lead too thin to score confidently.

## What AI features are included?

One AI step, used for exactly what it's good at: reading unstructured text and returning a structured judgment. Gemini classifies which services a lead actually needs, even when the description implies something the client forgot to check on the form. It scores lead quality against BrightFlow's actual client profile, not a generic rubric. Both outputs feed directly into the CRM and the outbound reply, so the AI's read on the lead is what the team and the client both see.

## How is reliability handled?

Every module that calls an external API carries a two-retry pattern: retry once, wait a minute, retry again, wait a minute. If both retries fail, the system logs the failure with a specific error type and fires a Telegram alert, so a broken connection gets caught within minutes instead of going unnoticed for days. Every successful step also writes to a shared activity log, so a partial failure still leaves a clear record of exactly how far a given lead got before something broke. This reliability layer is shared across every project in BDOS, not rebuilt from scratch each time.

## What business value does it create?

Response time drops from one to two days down to under ten minutes. Every lead gets scored the same way regardless of who's on shift, or whether anyone's on shift at all. The founder gets pipeline visibility without asking the ops coordinator for a status update, since the Deals sheet updates itself the moment a lead comes in. The coordinator gets several hours a week back, freed up for onboarding and client work instead of reading and re-typing the same intake data by hand.

---

## Demo Video

[Watch the walkthrough](https://youtu.be/boO8hyF81CQ)

Covers the business problem, the manual process it replaces, a live lead submission end to end, and a forced-failure test showing the error handling in action.

**Note:** this video was recorded when the scenario used Gmail for outbound email. The live scenario was later rebuilt to use Microsoft 365 Email (Outlook), matching the standard adopted from Project 2 onward, so every project in BDOS now runs on the same provider. The video wasn't re-recorded, since the change is a connector swap with no visible difference in the lead's experience or the system's behavior. This README, and every other document in this folder, reflects the current, live Outlook version.

---

## Known Limitations

A submission with no service checkbox selected routes to manual review, even if the written description clearly states what's needed. This is a deliberate tradeoff, not a gap: at BrightFlow's current volume, a human reviewing a handful of ambiguous leads a month costs less than the risk of an AI misreading genuine ambiguity. See the [Test Plan](./Test-Plan.md) for the full reasoning.

## Documentation

- [Business Requirements Document](./BRD.md)
- [Solution Design Document](./SDD.md)
- [Data Dictionary](./Data-Dictionary.md)
- [Test Plan](./Test-Plan.md)
- [Deployment Guide](./Deployment-Guide.md)
