# Ifeanyi | Product Portfolio

I build cross-border payment products. This portfolio collects my product work in payments and financial infrastructure across emerging markets: the problems, the decisions, the specifications and working prototypes you can try in a browser.

**[View the portfolio](https://aifie-awa.github.io/payment_without_borders/)** · [LinkedIn](https://www.linkedin.com/in/ifeanyi-awa/) · [Email](mailto:ifeanyi.awa@gmail.com)

## Case studies

Each case study covers the problem, my role, the approach and how success would be measured.

### Platform and infrastructure

| Case study | What it addresses | Explore |
|---|---|---|
| **[Payment provider marketplace](https://aifie-awa.github.io/payment_without_borders/case-provider-marketplace.html)** | Concept for a self-serve platform where businesses go live with a new payment provider in weeks, not months, through one integration | [Demo](https://aifie-awa.github.io/payment_without_borders/provider-marketplace-demo.html) |
| **[Processor health and failover console](https://aifie-awa.github.io/payment_without_borders/case-ops-monitoring.html)** | Spotting a failing payment route early and moving traffic to a funded backup, with operations authorising the switch | [Demo](https://aifie-awa.github.io/payment_without_borders/ops-monitoring-demo.html) · [PRD](https://aifie-awa.github.io/payment_without_borders/files/Processor-Failover-PRD.docx) |
| **[Automated reconciliation engine](https://aifie-awa.github.io/payment_without_borders/case-reconciliation-engine.html)** | Matching the internal ledger against processor reports automatically and routing every difference for review | [Demo](https://aifie-awa.github.io/payment_without_borders/reconciliation-demo.html) · [PRD](https://aifie-awa.github.io/payment_without_borders/files/Reconciliation-Engine-PRD.docx) |

### Pricing, risk and AI

| Case study | What it addresses | Explore |
|---|---|---|
| **[Corridor P&L console](https://aifie-awa.github.io/payment_without_borders/case-corridor-pnl.html)** | Showing which payment corridors make money, by modelling processor cost against customer price and FX | [Demo](https://aifie-awa.github.io/payment_without_borders/corridor-pnl-demo.html) · [PRD](https://aifie-awa.github.io/payment_without_borders/files/Corridor-PnL-PRD.docx) |
| **[Fraud detection rules engine](https://aifie-awa.github.io/payment_without_borders/case-fraud-rules-engine.html)** | Concept for explainable fraud scoring, where analysts edit the rules and an AI agent tunes them within set limits | [Demo](https://aifie-awa.github.io/payment_without_borders/fraud-rules-demo.html) · [PRD](https://aifie-awa.github.io/payment_without_borders/files/Fraud-Rules-Engine-PRD.docx) |
| **[AI rate-negotiation agent](https://aifie-awa.github.io/payment_without_borders/case-rate-negotiation-agent.html)** | Letting business clients negotiate an FX rate and trade in one conversation, while a deterministic engine sets every price | [Demo](https://aifie-awa.github.io/payment_without_borders/rate-negotiation-mockup.html) · [PRD](https://aifie-awa.github.io/payment_without_borders/files/Rate-Negotiation-Agent-PRD.docx) |

### Customer payment experiences

| Case study | What it addresses | Explore |
|---|---|---|
| **[Multi-currency checkout for Afriex Collect](https://aifie-awa.github.io/payment_without_borders/case-multicurrency-checkout.html)** | Letting payers use their own currency and local payment method while the merchant receives a predictable amount | [Demo](https://aifie-awa.github.io/payment_without_borders/mockup.html) · [PRD](https://aifie-awa.github.io/payment_without_borders/files/Collect-Multicurrency-Checkout-PRD.docx) |
| **[Guided CNAPS transfers to China](https://aifie-awa.github.io/payment_without_borders/case-send-to-china.html)** | Replacing a 12-digit bank code with simple dropdowns, after a first version met a lukewarm reception | [Demo](https://aifie-awa.github.io/payment_without_borders/send-to-china-mockup.html) · [PRD](https://aifie-awa.github.io/payment_without_borders/files/Send-to-China-CNAPS-PRD.docx) |
| **[Group wedding gifting](https://aifie-awa.github.io/payment_without_borders/case-wedding-gifting.html)** | Deciding whether cross-border group gifting is a new product or a variation of Collect | [Demo](https://aifie-awa.github.io/payment_without_borders/wedding-gift-mockup.html) |

## Reading the work

The demos are prototypes that use sample or simulated data, and no money moves through them. Success metrics are design targets unless a case study says otherwise.

## Open data: China bank branches

The [`data/`](data/) folder holds the reference data behind the China case study: about 148,700 branch records from 127 banks, with CNAPS and postal codes. It is available for anyone to inspect or reuse. The [data dictionary](data/DATA-DICTIONARY.md) explains the columns and known limitations.

## About this repository

The site is plain HTML and CSS with no framework or build step, hosted on GitHub Pages. Case studies are the `case-*.html` files, and product requirements documents (PRDs) are in [`files/`](files/).
