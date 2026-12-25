# Architecture

## Pattern used across demos

```text
Customer (WhatsApp / web chat)
        |
        v
Conversation layer  -> intent, catalog, cart, checkout
        |
        v
Automation layer (n8n in production)
   |            |              |
   v            v              v
Store        CRM / Sheets    Team alerts
(Shopify /   (orders,        (WhatsApp /
WooCommerce) leads)          email)
```

## Design decisions

- **COD-first:** checkout collects name, phone, city and address, then
  confirms on WhatsApp before shipping — built for Morocco/Gulf COD stores.
- **Human handoff:** the agent keeps context and hands over for refunds,
  complaints and special requests.
- **Client-owned credentials:** production connects the client's WhatsApp
  Business, store and CRM accounts; nothing is hard-coded here.
- **Static demos:** every demo runs as a static GitHub Pages site so a store
  owner can open it on a phone in seconds, with no login.
