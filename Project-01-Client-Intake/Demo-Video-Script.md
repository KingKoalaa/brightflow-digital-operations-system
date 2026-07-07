# Demo Video: Client Intake & Qualification

Target length: 5 minutes. Seven sections, timed below.

Record screen and voice together in one pass per section. Re-record a section if you stumble, don't try to nail all five minutes in one continuous take. Stitch the clean takes together in editing.

---

## Setup before recording

- Clear all test rows from Contacts, Deals, Activity_Log, and Error_Log. Start from a clean sheet so viewers see real output, not leftover test data.
- Have the Google Form open in one tab, the BrightFlow CRM sheet in another, the Make.com scenario canvas in a third, and Telegram open on your phone or desktop app, visible on screen or in a picture-in-picture window.
- Turn on your screen recorder's cursor highlight if it has one. Viewers need to see exactly where you're clicking.
- Do a full dry run once before recording, so you know the actual timing of each step (form submission to Telegram alert) and aren't caught waiting on camera.

---

## Section 1: Business Problem (0:00–0:30)

**On screen:** You, talking to camera, or a simple title card if you'd rather not appear on camera.

**Script:**

"BrightFlow Digital gets forty to sixty leads a month through a web form. Before this system, someone had to read every submission, decide if it was worth pursuing, copy the details into a spreadsheet, and reply whenever they got around to it. That gap ran a day, sometimes two. Founders shopping for an agency talk to whoever answers first. A two-day gap was costing real deals."

---

## Section 2: Manual Process (0:30–1:00)

**On screen:** A quick shot of a bare Google Sheet, empty or with a couple of manually-typed rows, next to the Gmail inbox.

**Script:**

"Here's what that looked like. A lead comes in, sits in the inbox. Someone opens it when they have a free moment, reads it, decides what service it matches, types a row into this sheet by hand, then writes a reply from scratch. Every step depends on a person being available and paying attention."

---

## Section 3: Solution Overview (1:00–1:45)

**On screen:** The architecture diagram (`diagrams/Project-01-Architecture-Diagram.svg`), full screen.

**Script:**

"This system replaces that entire chain. A lead submits the form, an AI model reads it and scores it against BrightFlow's actual client profile, and within minutes the lead is logged, replied to, and the team's been notified. No one has to be watching for it to happen."

Point to each layer on the diagram as you say it: intake, processing, storage, outreach.

---

## Section 4: Live Automation (1:45–3:15)

**On screen:** Screen recording, real time, no cuts if you can manage it.

**Steps to perform on camera:**

1. Open the Google Form, fill it out live with a realistic test lead. Check two service boxes to show the multi-service handling working.
2. Submit.
3. Switch to the Make.com scenario canvas. Show the modules lighting up green as the execution runs.
4. Switch to the Contacts and Deals tabs. Show the new row appearing.
5. Switch to your email inbox (or a test inbox), show the reply that landed.
6. Switch to Telegram, show the notification.

**Script, spoken while this plays out:**

"I'll submit a real lead right now. Company asking about a website and content marketing, mid-range budget, wants to start this month. Submitting... and within a few seconds, Make picks it up. The AI reads the description, decides this matches two categories, scores it, and writes that straight into the CRM. Here's the Contacts row, here's the Deals row, both populated with no one typing anything. The reply email went out automatically, matched to exactly what this lead asked for. And here's the Telegram alert the team just got, company name, services, score, and the AI's reasoning for that score."

---

## Section 5: Results (3:15–3:45)

**On screen:** The Data Flow diagram, or a split screen of "before" (empty sheet) versus "after" (populated sheet).

**Script:**

"Response time went from a day or two down to under ten minutes. Every lead gets scored the same way, whether it's the first one of the morning or the last one before the coordinator logs off. And the founder can check the Deals sheet any time and see real pipeline numbers, not a guess from Friday's standup."

---

## Section 6: Error Handling (3:45–4:30)

**On screen:** The Error_Log sheet with your test row, and the Telegram alert from the forced-failure test.

**Script:**

"Reliability mattered as much as speed. I tested this by deliberately breaking the AI connection mid-run. The system retried twice, waited a minute between attempts, and when it still failed, it logged the failure here, with the exact error type, and sent this alert to the team within seconds. Nothing fails silently in this system. If something breaks, someone finds out immediately, not a week later when a client asks why they never heard back."

---

## Section 7: Future Improvements (4:30–5:00)

**On screen:** Text overlay, no need to speak this section if you'd rather keep the video shorter. If speaking:

**Script:**

"Two things I'd build next. Right now, one Telegram channel gets every alert. Splitting notifications by account manager once BrightFlow's team is set up. And referrals and LinkedIn messages still route around this system entirely. Bringing those into the same intake flow is the natural next phase."

**Text overlay version (if skipping voiceover):**

```
Next steps:
— Route Telegram alerts by account manager, not one shared channel
— Bring referral and LinkedIn leads into the same intake flow
```

---

## Editing Notes

- Cut dead air between sections. Viewers forgive a fast cut, not a long pause.
- Keep Section 4 as close to unedited real-time as you can. A demo that looks too polished starts to look staged. A few seconds of genuine wait time while Make processes the lead builds more trust than a suspiciously instant cut.
- Add captions if you're publishing this on LinkedIn, since most people watch muted.
- End on the GitHub repo URL as a final title card, five seconds, so anyone interested knows exactly where to find the code.
