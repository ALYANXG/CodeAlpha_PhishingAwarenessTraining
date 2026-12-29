# Facilitator Guide & Workshop Runbook

**Target Audience:** General employees, finance/HR staff, interns, and new-hire onboarding cohorts.  
**Session Length:** 45–60 minutes  
**Materials Needed:** `Phishing_Awareness_Training.pptx`, `training_module.html`, projector or screen-share, and the Google Forms quiz link built from `Google_Forms_Quiz_Ready.md`.

## Session Timing

| Time | Slides | Focus | Facilitator Tip |
| --- | --- | --- | --- |
| 00:00 – 05:00 | 1 – 2 | Opening & objectives | Set a supportive tone. Remind attendees that phishing catches rushed people, not careless ones. |
| 05:00 – 13:00 | 3 – 4 | What phishing looks like & channels | Ask who has received an SMS courier scam or fake bank call recently. |
| 13:00 – 23:00 | 5 – 6 | Email anatomy & header basics | Show Slide 5 first without reading the right column; let the room call out clues. |
| 23:00 – 33:00 | 7 – 8 & 13 | URL dissection, fake sites, attachments | Open the **URL Dissector** tab in `training_module.html` and test two live examples. |
| 33:00 – 43:00 | 9 – 12 | Social engineering & real-world cases | Spend extra time on Toyota Boshoku (BEC) with finance staff and Twilio (smishing) with remote teams. |
| 43:00 – 51:00 | 14 | Group Spotter Lab | Walk through 2–3 emails inside `training_module.html` Tab 4 and vote by show of hands. |
| 51:00 – 57:00 | 15 – 18 | Prevention, incident steps & wrap-up | Stress the no-blame reporting rule and share the quiz deadline. |
| 57:00 – 60:00 | — | Q&A and quiz launch | Keep `training_module.html` open for anyone who wants to retake the URL check. |

## Pre-Session Checklist
1. Confirm the internal reporting email address shown on Slide 18 matches your organization (`security@company.local` is a placeholder).
2. Test `training_module.html` locally in Chrome or Edge (no internet required).
3. Copy the 15 questions from `Google_Forms_Quiz_Ready.md` into Google Forms if collecting centralized scores.
4. Optional: demonstrate enabling **View -> Show -> File name extensions** in Windows Explorer during Slide 13.

## Common Questions & Practical Answers
- **"Can't IT just block all phishing emails?"**  
  Gateways stop the bulk of known malicious mail, but brand-new domains, plain-text BEC emails, SMS messages, and QR codes slip through. Human verification is the backup layer.
- **"What if I report a legitimate email by mistake?"**  
  Always safe to report. A quick false alarm takes seconds to clear; a missed real phish can take days to recover from.
- **"I already clicked — am I in trouble?"**  
  No. Fast reporting helps IT reset tokens and block the sender domain before attackers pivot to coworkers.
