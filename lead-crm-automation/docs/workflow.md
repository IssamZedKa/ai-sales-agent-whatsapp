# Lead CRM Automation — workflow design

## Nodes

| Node | Type | Purpose |
|---|---|---|
| New Lead | Webhook (POST `new-lead`) | Receives lead from form, WhatsApp or website |
| Valid Lead? | IF | Checks a phone number is present |
| Save to CRM | Google Sheets | Logs lead with source and date |
| WhatsApp Welcome | WhatsApp | Instant welcome message to the lead |
| Alert Sales Team | Gmail | Notifies the team to follow up fast |
| Follow-up Reminder | WhatsApp | Reminder if the lead goes quiet |
| Flag Invalid Lead | Google Sheets | Empty/fake leads logged separately |

## Credentials

All credential slots are placeholders ("connect yours"). In production the
client connects their own WhatsApp Business, Google Sheets and Gmail
accounts inside n8n. No real credentials or lead data are in this repo.

## Sample payload

See [../examples/sample-lead.json](../examples/sample-lead.json).
