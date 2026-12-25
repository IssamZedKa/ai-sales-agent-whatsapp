# Lead CRM Automation — ZedKa

n8n workflow that captures every new lead and follows up automatically, so no lead is lost.

## Flow
1. **New Lead** (Webhook) — lead arrives from a form, WhatsApp, or website
2. **Valid Lead?** — checks the lead has a phone number
3. **Save to CRM (Google Sheets)** — lead logged with source and date
4. **WhatsApp Welcome** — instant welcome message to the lead
5. **Alert Sales Team** (Gmail) — team notified to follow up fast
6. **Follow-up Reminder** — WhatsApp reminder if the lead goes quiet
7. **Flag Invalid Lead** — empty/fake leads logged separately

## Setup
Import `lead-crm-workflow.json` into n8n, then connect your own WhatsApp Business, Google Sheets, and Gmail credentials ("connect yours" placeholders).

Built by Issam ZedKa — AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic invoices, fast customer replies.
Portfolio: https://issamzedka.github.io/issam-services/
