# Deploy Guide

## A) Create the GPT (ChatGPT → Explore → Create a GPT)
1. Name: **Panchayat Sahayak — Lamahatta (Kishan Sinchuri)**
2. Instructions: paste `/gpt/INSTRUCTIONS.md`
3. Knowledge: upload `/templates` (optional) and Few-shots as example files.
4. Capabilities: Web browsing OFF (unless needed); images OFF; Code OFF.
5. Save and share the GPT link with Kishan Sinchuri.

## B) WhatsApp Business Quick Replies
Paste entries from `/whatsapp/quick_replies.json` into Quick Replies:
- `/notice`, `/sms`, `/minutes`, `/grievance`, `/distribution`, `/letter_bdo`, `/brief_dm`

## C) GitHub
```bash
git init
git add .
git commit -m "Panchayat Sahayak — Lamahatta (Kishan Sinchuri) MVP"
git branch -M main
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
```
