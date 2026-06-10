# Lead Qualifier Automation

An AI-powered automation that qualifies inbound leads automatically — no manual review needed.

Built with n8n, Groq AI, Google Sheets, and Slack as my first automation project (Week 1).

---

## The Problem

When leads come in through a contact form, someone has to manually read every submission and decide who's worth following up with. This automation does that job automatically — 24/7, instantly, without human input.

---

## Flow

```
Tally Form Submit
       ↓
   Webhook (n8n)
       ↓
   Format Data
   (extracts fields from Tally payload)
       ↓
   Groq AI
   (scores and qualifies the lead)
       ↓
   Parse AI Response
   (merges lead data + AI decision)
       ↓
       IF qualified?
      /            \
   TRUE            FALSE
     ↓               ↓
Hot Leads         All Leads
(Google Sheets)   (Google Sheets)
     ↓
Slack Notification
```

---

## What It Does

- Captures lead submissions from a Tally form via webhook
- Cleans and structures the raw form data
- Sends lead info to Groq AI (Llama 3.1) for qualification
- AI returns a score (1-10), tier (hot/warm/cold), and reason
- Routes qualified leads to Hot Leads sheet + sends Slack alert
- Routes cold leads to All Leads sheet silently

---

## Stack

| Tool | Purpose |
|---|---|
| Tally | Lead capture form |
| n8n (Docker) | Automation workflow engine |
| Groq AI (Llama 3.1) | Lead qualification brain |
| Google Sheets | Lead storage (Hot Leads + All Leads) |
| Slack | Real-time notifications |
| ngrok | Local tunnel for development |

---

## Key Concepts Learned

- Webhooks — how external apps trigger automations
- JSON structure — reading and transforming real API data
- HTTP Requests — universal pattern to call any API
- AI prompting — getting structured JSON output from LLMs
- Data merging — combining data from multiple nodes
- Conditional routing — IF node splits flow based on AI decision
- OAuth2 — secure app authentication
- Debugging — reading errors and fixing them step by step

---

## Workflow File

The `Lead_Qualifier-P1.json` file contains the full n8n workflow export.  
To use it: import it into your own n8n instance via **Settings → Import Workflow**.

> Note: You will need to add your own credentials (Groq API key, Google Sheets OAuth, Slack webhook URL) after importing.

---

## Author

Javeria Saleem  
