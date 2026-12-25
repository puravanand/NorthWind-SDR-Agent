# **Northwind Data — AI SDR Agent MVP**

End-to-end outbound B2B sales voice agent MVP orchestrated with **n8n**, **ElevenLabs Conversational AI**, **Google Sheets CRM**, **Gmail outreach**, and a **5-dashboard React/Vercel Command Center**.

## **Links & Demo Walkthroughs**
- **Live Frontend UI (Vercel):** https://northwind-data-d4-d5-c261158a7d.vercel.app/#/intake
- **Part 1 — Backend & n8n Orchestration:** https://drive.google.com/file/d/1cG_exhPtdasjrqzMUfp18bkywqCMezjf/view?usp=sharing
- **Part 2 — Frontend UI (Dashboards 1–3, Silent):** https://drive.google.com/file/d/1uZGmdeLkzWaaAzcSbSRTFYEYGtI7e2cT/view?usp=sharing
- **Part 3 — Dashboards 4–5 & Live Call (Audio + Sheet + Gmail):** https://drive.google.com/file/d/1T5_3EvrElZPxg_PTUioKwrQfkpS3SWmv/view?usp=sharing

## **What It Does**
1. **Lead Intake & Safety:** Pulls prospects from Google Sheets and enforces allow-list and per-run call-cap rules.
2. **Outbound Voice Call:** ElevenLabs agent runs a 2–3 minute qualifying call, handles interruptions and objections (e.g., Apollo/Hunter comparisons), captures updated email, and targets a 15-minute walkthrough.
3. **Structured Logging:** Parses post-call transcript into `call_status`, `interest_status`, `lead_temperature`, `objection_raised`, and `next_step`.
4. **Follow-Up Email:** Sends a tailored Gmail recap and updates `gmail_status` from `PENDING` to `SENT`.


## Telephony & Webhook Workaround
Native Twilio integration in ElevenLabs was unavailable on my free/trial setup, and Vapi and Retell AI required paid plans. To keep the MVP working end-to-end, I used ElevenLabs' public webhook URL as a workaround.

## Recording & Hardware Note
Due to laptop RAM and hardware constraints during recording, the walkthrough is split into three parts:
- **Part 1 (Backend & n8n):** AI voiceover walkthrough.
- **Part 2 (Dashboards 1–3):** Silent screen capture.
- **Part 3 (Dashboards 4–5 & Live Call):** Live audio covering the outbound call, Google Sheets writeback, and Gmail follow-up.

## **Repo Contents**
- `SDR_AGENT.json` — Exported n8n orchestration workflow
- `.env.example` — Environment variable template (no real secrets)
- Frontend UI files (if uploaded)

## **Setup**
1. Import `SDR_AGENT.json` into n8n.
2. Configure credentials from `.env.example` (never commit real API keys).
3. Keep your test phone number in the allow-list before running.
