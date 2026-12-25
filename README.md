# AI Sales Agent for WhatsApp — ZedKa Automation

![Cover](cover.jpg)

**Live demo:** https://issamzedka.github.io/ai-sales-agent-whatsapp/
**Portfolio:** https://issamzedka.github.io/issam-services/

AI automation demos for e-commerce stores that sell on WhatsApp and
cash-on-delivery: chat ordering, COD confirmation, automatic invoices,
lead CRM and fast customer replies — in English, Arabic, French and Darija.

## Flagship demo: AI Sales Agent

An AI sales agent simulation for WhatsApp commerce:

- Chat simulation in **English, Arabic and Darija** with quick replies and
  free-text intent detection (products, prices, delivery, orders, handoff)
- Product catalog with budget/occasion recommendations
- Cart with quantities and delivery rules
- Cash-on-delivery checkout with validation and in-chat confirmation
- Human handoff keeping cart and conversation context
- Sales dashboard: conversations, COD orders, revenue, conversion, AOV

## Client-style demos

| Demo | Sector | Live |
|---|---|---|
| [Achanan CAR — Car Rental Demo](achanan-car-demo/) | Car rental, Casablanca | [Live](https://issamzedka.github.io/ai-sales-agent-whatsapp/achanan-car-demo/) |
| [Al Mignas — WhatsApp Automation Demo](almignas-demo/) | Fashion boutique, UAE | [Live](https://issamzedka.github.io/ai-sales-agent-whatsapp/almignas-demo/) |
| [Atlas Drive — Car Rental Demo](car-rental-3d-demo/) | Car rental, Casablanca | [Live](https://issamzedka.github.io/ai-sales-agent-whatsapp/car-rental-3d-demo/) |
| [Decochoix — AI Wall Art Demo](decochoix-demo/) | Home decor, Casablanca | [Live](https://issamzedka.github.io/ai-sales-agent-whatsapp/decochoix-demo/) |
| [Decochoix — AI Wallpaper Generator Demo](decochoix-generator-demo/) | Home decor, Casablanca | [Live](https://issamzedka.github.io/ai-sales-agent-whatsapp/decochoix-generator-demo/) |
| [Flowers With Love — WhatsApp Automation Demo](flowers-with-love-demo/) | Flowers, UAE | [Live](https://issamzedka.github.io/ai-sales-agent-whatsapp/flowers-with-love-demo/) |
| [Jari Pro Max — Menswear Store Demo](jari-pro-max-demo/) | Fashion, Morocco | [Live](https://issamzedka.github.io/ai-sales-agent-whatsapp/jari-pro-max-demo/) |
| [ScooBijou — Jewellery Store Demo](scoobijou-demo/) | Jewellery, Morocco | [Live](https://issamzedka.github.io/ai-sales-agent-whatsapp/scoobijou-demo/) |

## Automation workflows

| Workflow | What it does |
|---|---|
| [Lead CRM Automation](lead-crm-automation/) | n8n workflow: new lead captured, saved to CRM, WhatsApp welcome, sales alert, follow-up reminder |

## Repository structure

```text
.
├── index.html               # AI Sales Agent demo (GitHub Pages)
├── images/                  # Catalog images for the flagship demo
├── lead-crm-automation/     # n8n workflow JSON + documentation
├── *-demo/                  # One folder per store demo (index.html each)
├── docs/
│   ├── architecture.md
│   └── demo-index.md
└── README.md
```

Each demo folder is self-contained and served by GitHub Pages at its own
URL; folder names and `index.html` paths are stable public links.

## Demo vs production

These are interactive demos with sample catalogs. A production build
connects the same flows to the WhatsApp Business API and the client's
Shopify or WordPress/WooCommerce store, checks real stock, creates real
orders and notifies the team — with the client's own credentials and human
approval for refunds, complaints and exceptions. No real customer data or
credentials are stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies.
