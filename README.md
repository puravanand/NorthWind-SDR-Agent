# NorthWind SDR Agent — Autonomous AI Outbound Sales & Lead Qualification MVP

An end-to-end autonomous B2B outbound sales and lead qualification system orchestrated with **n8n**, paired with a **5-Dashboard React/Vercel Command Center**, **ElevenLabs Conversational Voice AI**, **Tavily & Apify enrichment**, **Google Sheets CRM**, and **automated Gmail follow-up**.

Built for **Northwind Data** to eliminate high email bounce rates, switchboard-only cold calls, and manual SDR bottlenecks through real-time company intelligence, consultative voice discovery, and structured CRM logging.

---

## Live Links & Demo Walkthroughs

- **Live Frontend Command Center (Vercel):** [https://northwind-data-d4-d5-c261158a7d.vercel.app/#/intake](https://northwind-data-d4-d5-c261158a7d.vercel.app/#/intake)
- **Live Google Sheets CRM & Call Logs:** [View Prospect & Post-Call Data Sheet](https://docs.google.com/spreadsheets/d/1Zin77w7PfcDcCVP9SVruvKCZEUYCpGdUnpVhNSLcuYU/edit?usp=sharing)
- **GitHub Repository:** [https://github.com/puravanand/NorthWind-SDR-Agent](https://github.com/puravanand/NorthWind-SDR-Agent)
- **n8n Workflow Export:** [`SDR_AGENT.json`](./SDR_AGENT.json) *(sanitized of secrets; preserved here as n8n Cloud trial credits expire soon)*
- **Walkthrough Recordings:**
  - **Part 1 — Backend & n8n Orchestration (AI Voiceover):** [Watch on Google Drive](https://drive.google.com/file/d/1cG_exhPtdasjrqzMUfp18bkywqCMezjf/view?usp=sharing)
  - **Part 2 — Frontend UI Walkthrough (Dashboards 1–3, Silent):** [Watch on Google Drive](https://drive.google.com/file/d/1uZGmdeLkzWaaAzcSbSRTFYEYGtI7e2cT/view?usp=sharing)
  - **Part 3 — Dashboards 4–5 & Live Call Demo (Live Audio + Sheet + Gmail):** [Watch on Google Drive](https://drive.google.com/file/d/1T5_3EvrElZPxg_PTUioKwrQfkpS3SWmv/view?usp=sharing)

---

## How the Agent Works (End-to-End A-to-Z Flow)

### 1. Lead Intake & Safety Guardrails (Dashboard 1 + n8n Webhook)
- Users submit prospect details (**Company Name, Target Region/Location, Contact Name, Designation, Phone, Email**) via the Vercel Command Center (`#/intake`) or queue leads directly in the [Google Sheets CRM](https://docs.google.com/spreadsheets/d/1Zin77w7PfcDcCVP9SVruvKCZEUYCpGdUnpVhNSLcuYU/edit?usp=sharing).
- **Built-in Safety Controls:** Before any enrichment or call executes, n8n validates strict **allow-list routing**, enforces **per-run/daily call caps**, and blocks unapproved real-world dialing during evaluation.

### 2. Deep Company Research, Lead Scraping & Smart Input Routing (Tavily + Apify + Conditional IF Guard)
n8n performs multi-layered company intelligence and lead discovery before dynamically routing queries based on target geography:
- **Deep Company Research & Funding Analysis (Tavily Search):** Conducts comprehensive company research—extracting core business intelligence, funding rounds, growth signals, and regional office presence to build high-context outreach angles.
- **Structured Lead Scraping (Apify):** Uses **Apify** actors to scrape and enrich structured prospect and decision-maker records, combining firmographic insights with verified contact context to generate a tailored `script_hook`.
- **Geographic Routing & Conditional `IF` Guard:**
  - **Case 1 — Company Name + India (`Company + India`):** Scopes enrichment directly to Indian operations—identifying regional hubs (e.g., Bengaluru, Mumbai, Gurugram, Hyderabad, Pune), local leadership/team context, and India-specific market presence.
  - **Case 2 — Company Name + Outside India / Specific Global Region (`Company + US/UK/UAE/Global`):** Filters out domestic-only noise and targets international offices, regional headquarters, and cross-border outbound/compliance pain points tailored to that geography.
  - **Case 3 — Smart Global Footprint Verification & Auto-Fallback (Conditional `IF` Node):** If a user enters a domestic-first company (e.g., **Zepto**) and selects **Global**, an automated **n8n `IF` node** evaluates whether the company actually has verified international operations (`has_global_footprint`). If global offices exist, both global and regional enrichment nodes execute; otherwise, n8n automatically bypasses international lookups and falls back to the **India-focused enrichment node** so the voice agent never hallucinates non-existent global branches.

### 3. Autonomous Outbound Discovery Call (ElevenLabs Conversational AI)
- Enriched company intelligence, funding context, regional footprint, and a tailored `script_hook` are injected dynamically into the ElevenLabs voice agent (**"Purav" from Northwind Data**), grounded in the **Northwind Data Knowledge Base (v7)**.
- During a ~2.5–4 minute live call (`conv_1301mappf53vf6pt1bjvj2zvebmm` in demo), the agent:
  - Uncovers stack and deliverability gaps (e.g., web scraping, Apollo/Hunter API limits, `~18%` email bounce rate, and switchboard-only numbers).
  - Handles real-time mid-sentence interruptions smoothly.
  - Addresses regional direct-mobile fill rates (`65%–85%` across India, Europe, and the US) and 5-stage live email verification (`<2%` hard-bounce guarantee).
  - Pivots past annual contract objections by positioning Northwind's month-to-month plans (`$299/mo` starter tier) and free `25–50` lead pilot.
  - Dynamically captures updated contact details (`puravanand.rewari@gmail.com`) and books a 15-minute walkthrough.

### 4. Post-Call Classification & Structured CRM Writeback ([Google Sheets CRM](https://docs.google.com/spreadsheets/d/1Zin77w7PfcDcCVP9SVruvKCZEUYCpGdUnpVhNSLcuYU/edit?usp=sharing))
- Post-call webhook data is parsed in n8n using an LLM classifier paired with deterministic JavaScript fallback logic to ensure reliable state transitions.
- Updates **14 structured columns** directly in the [live Google Sheet](https://docs.google.com/spreadsheets/d/1Zin77w7PfcDcCVP9SVruvKCZEUYCpGdUnpVhNSLcuYU/edit?usp=sharing):
  - `conversation_id`, `call_status` (`DONE`), `call_duration_secs`
  - `lead_name`, `designation`, `company_name`, `domain`, `country_code`, `lead_email`
  - `call_summary`, `interest_status` (`INTERESTED` / `NOT_INTERESTED` / `FOLLOW_UP`), `lead_temperature` (`HIGH` / `MEDIUM` / `LOW`), `gmail_status` (`PENDING` → `SENT`), and `next_step`

### 5. Personalized Gmail Follow-Up & Command Center Sync (Dashboards 2–5)
- Triggers a personalized **Gmail recap email** anchored to the exact pain points discussed on the call (bounce rate, Apollo comparison, free ICP sample instructions, and walkthrough confirmation).
- Synchronizes pipeline KPIs, call logs, enrichment insights, and manual refresh/fallback controls across the 5-dashboard React UI.

---

## The 5-Dashboard Frontend Breakdown

| Dashboard | View Name | Core Functionality |
| :--- | :--- | :--- |
| **Dashboard 1** | **Lead Intake & Guardrails** | Form-based lead submission (`#/intake`), allow-list validation, and campaign trigger controls. |
| **Dashboard 2** | **Enrichment & Target Intelligence** | Displays Tavily + Apify company profiles, funding insights, scraped lead records, regional office hubs, and generated `script_hook` context. |
| **Dashboard 3** | **Live Voice SDR Console** | Monitors ElevenLabs agent state, dynamic variables, Knowledge Base grounding, and call execution. |
| **Dashboard 4** | **Call Intelligence & CRM Logs** | Inspects transcripts, conversation IDs, `interest_status`, `lead_temperature`, and manual sync/fallback triggers. |
| **Dashboard 5** | **Automated Email Outreach Studio** | Tracks `gmail_status` (`PENDING` → `SENT`) and previews hyper-personalized follow-up emails. |

---

## Tech Stack

- **Orchestration:** n8n (`SDR_AGENT.json`)
- **Frontend:** React + Vite + Tailwind CSS (deployed on Vercel)
- **Conversational Voice AI:** ElevenLabs Agents
- **Enrichment, Funding Lookup & Scraping:** Tavily Search API & Apify
- **CRM & Communications:** Google Sheets API & Gmail API

---

## Repository Structure

```text
NorthWind-SDR-Agent/
├── frontend/               # React + Vite 5-Dashboard Command Center
├── SDR_AGENT.json          # Sanitized n8n workflow export
├── .env.example            # Environment variable template (no live secrets)
└── README.md               # Architecture, setup, and engineering documentation
```

---

## Environment Variables

Copy `.env.example` to `.env` and populate your own credentials (no API keys or tokens are committed to this repository):

```env
ELEVENLABS_API_KEY=your_elevenlabs_api_key
ELEVENLABS_AGENT_ID=your_elevenlabs_agent_id
TAVILY_API_KEY=your_tavily_api_key
APIFY_API_TOKEN=your_apify_api_token
GOOGLE_SHEET_ID=your_google_sheet_id
N8N_WEBHOOK_URL=your_n8n_webhook_url
```

---

## Engineering Notes & Workarounds

- **Telephony & Public Webhook Architecture:** Native Twilio integration inside ElevenLabs required a paid Twilio account, and alternatives like Vapi/Retell AI also required paid plans. To keep the MVP completely functional end-to-end without paid telephony overhead, I connected ElevenLabs' public conversational interface and post-call webhook directly to the n8n orchestration pipeline. For production scaling, upgrading to a **paid Twilio account (or SIP trunking)** plugs directly into ElevenLabs to place real-world carrier PSTN phone calls seamlessly.
- **3-Part Walkthrough Recording:** Due to laptop RAM and hardware constraints while running live audio alongside screen capture, the demo is cleanly split into three focused recordings:
  1. **Part 1:** Backend & n8n workflow orchestration (AI voiceover).
  2. **Part 2:** Frontend UI exploration across Dashboards 1–3 (silent capture).
  3. **Part 3:** Dashboards 4–5 + live outbound voice call audio + Google Sheets writeback + Gmail follow-up.

---

## Cost Analysis, Trade-Offs & Next Steps

- **Estimated Unit Cost (~2.5–3 min call):** **~$0.30–$0.37 per completed call** (~$0.25–$0.30 ElevenLabs voice inference, ~$0.03–$0.05 telephony/webhook overhead, ~$0.01–$0.02 enrichment & LLM classification)—reducible via shorter call caps and domain-level enrichment caching.
- **Current Trade-Offs:** Google Sheets sequential polling under concurrent load and occasional webhook delivery delay (mitigated via manual sync/fallback controls in Dashboard 4).
- **Production Roadmap:**
  - **Paid Twilio / PSTN Telephony Integration:** Connect a paid Twilio account and dedicated outbound numbers to ElevenLabs for direct carrier phone dialing and inbound callback routing.
  - **Automated Calendar Booking:** Direct calendar slot scheduling via Google Calendar / Cal.com API.
  - **Database & Queue Scaling:** Migrate CRM state storage from Google Sheets to PostgreSQL/Supabase with idempotent retry queues and multi-channel LinkedIn/WhatsApp follow-up triggers.
