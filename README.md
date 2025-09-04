# Panchayat Sahayak — Lamahatta (for Kishan Sinchuri)

Nepali-first assistant for a Gram Panchayat Secretary to draft **notices, SMS, meeting minutes, BDO/DM letters, weekly reports**, and keep simple tracking of **schemes, beneficiaries, tasks**, and **broadcast logs**.

> Built for: **Kishan Sinchuri (Gram Panchayat)** — Lamahatta, Darjeeling

## Why this exists
Make day-to-day panchayat communication *fast, clear, and accountable* — without requiring AI jargon. You give bullets; the assistant returns clean Nepali outputs, with formal and villager-friendly versions.

## What you get
- **GPT assistant config** (system prompt, slash-commands, few-shots)
- **Nepali templates** (notices, SMS, minutes, letters, briefs)
- **Simple sheets** (CSV) to track schemes, beneficiaries, tasks, broadcasts
- **WhatsApp Quick Replies** (JSON) to paste into WA Business
- **Privacy & guardrails** (mask sensitive IDs, ask for missing fields only)

## Quick start
1. **Create a GitHub repo** and push these files.
2. In ChatGPT → **Create a GPT** → paste `/gpt/INSTRUCTIONS.md` into system prompt and add **few-shot examples**.
3. Upload `/templates` into the GPT **Knowledge** if you want offline lookup.
4. (Optional) Import CSVs from `/sheets` to seed data.
5. For WhatsApp Business, copy `/whatsapp/quick_replies.json` entries as **Quick Replies**.
6. Share the GPT link with **Kishan Sinchuri** and the ward members.

## Usage (Day One)
- Type `/notice`, `/sms`, `/minutes`, `/grievance`, `/distribution`, `/letter_bdo`, `/brief_dm`
- Paste quick bullets (ward/date/place/agenda/benefits)
- Get three outputs: **(a) formal Nepali (b) simple Nepali (c) 160-char SMS**

## Data handling
- Mask sensitive numbers (Aadhaar/Account) to **last 4 digits**.
- If unsure about a scheme rule, assistant inserts **[VERIFY WITH BDO]**.

## Roadmap
- Excel drop-downs for ward names
- Hindi/English toggles
- Auto summaries from pasted tables

License: MIT
