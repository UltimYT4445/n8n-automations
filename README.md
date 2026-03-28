# n8n Automations

A collection of AI-powered automation workflows built with n8n.

---

## Workflows

### 1. Telegram Expense Tracker with CFO Alerts
**Nodes:** 9 | **Stack:** Telegram, Gemini 2.5 Flash, Google Sheets, Gmail

An AI-powered expense tracking bot that lives in Telegram. Send a receipt photo or text message describing an expense — the AI extracts vendor, amount, category, and date, then logs it to Google Sheets. Expenses over $500 automatically trigger a CFO alert email.

**Features:**
- Natural language & photo receipt processing
- Automatic categorization (Food & Drink, Travel, Office Supplies, etc.)
- Duplicate detection via MessageId
- CFO email alerts for high-value expenses
- Conversation memory per user

**Setup:** Add credentials for Telegram Bot, Google Sheets, Gmail, and Google Gemini. Update `cfoEmail` and `googleSheetId` in the Workflow Configuration node.

---

### 2. Solar Lead Generation and Estimate Chat Agent
**Nodes:** 16 | **Stack:** Gemini 2.5 Flash, Google Solar API, Google Maps API, Airtable, Vector Store

A full AI sales agent for a solar company. Customers chat with the bot, provide their address and monthly electricity bill, and receive an instant solar estimate powered by Google's Solar API. Once a customer is interested, the bot captures their contact info and logs them as a lead in Airtable.

**Features:**
- Real-time solar potential calculation via Google Solar API
- Address geocoding
- RAG knowledge base (upload company docs via form)
- Automatic lead capture to Airtable CRM
- Conversation memory

**Setup:** Add credentials for Google Gemini, Google Maps API, Google Solar API, and Airtable. Replace placeholder API keys in Geocode Address and Get Solar Data nodes.

---

## How to Import

1. Open your n8n instance
2. Click **+** → **Import from file**
3. Select the `workflow.json` from the desired folder
4. Add your credentials in each node
5. Activate the workflow

## Tech Stack

- [n8n](https://n8n.io) — workflow automation
- Google Gemini 2.5 Flash — AI reasoning
- Google Solar API — solar potential data
- Airtable — CRM / lead storage
- Google Sheets — expense storage
- Telegram — user interface
