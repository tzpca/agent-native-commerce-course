# Agent-Native Commerce Systems: A Reference Crash Course

> A rigorous 9-chapter systems, protocol, and industry syllabus for designing a generic, extensible agent-native commerce platform—built to modernize established online storefronts across under-modernized industries. Updated for late-2026 protocol reality (December 2026).

**9 chapters** · **4-week structured path** · **69 verified references** (35 required · 34 deep-dive)

## Overview

This course is a reference syllabus for designing a **generic, extensible, agent-native commerce platform**: a protocol-agnostic commerce core with pluggable adapters for buyer-agent protocols (UCP, ACP, MCP, A2A), connectors into a merchant's existing ERP/WMS, storefront and EDI flows, tokenized and verifiable payments, and a rule-bound seller agent that prices and negotiates within hard guardrails.

It is aimed at **established online sellers**—manufacturers, wholesalers, and B2B distributors in major e-commerce industries that already run strong storefronts and catalogs but have not yet modernized for autonomous-agent commerce. Three established-storefront business cases (industrial/MRO supply, automotive aftermarket, and IT/electronics or medical & lab supply) run through every technical chapter and mini-lab, and Chapter 8 adds a customer discovery and objection-handling toolkit for approaching those prospects directly.

Rather than reproducing source material, each chapter frames the concepts, defines key terms and standards, and points to verified primary specifications, engineering documentation, regulations, and industry reports, followed by self-check questions and an applied mini-lab.

## Prerequisites

- Working familiarity with web APIs and data formats (REST, JSON) and basic Linux and payments/PCI concepts. This syllabus skips introductory web-development material.
- No prior agentic-commerce experience is required; the 4-week roadmap builds from foundations to a v1 platform blueprint.

## How to Use This Reference

> **Senior-engineer pacing.** This syllabus skips introductory web-dev material (REST, JSON, basic Linux/PCI). Use the sequential 4-week roadmap (~10–12 hours/week) to go from zero to a customer-ready v1 platform blueprint, or jump directly to any chapter as an engineering and sales reference. Every external link was verified live in December 2026.

Each chapter contains: Learning Objectives, Conceptual Frame, Key Terms & Standards, Required Primary Sources and Deep-Dive/Optional Sources (with a focus note for each reading), Self-Check Questions, and an Applied Mini-Lab.

## Target Platform Architecture

The course is organized around a 5-layer adapter architecture that plugs alongside an established merchant's existing storefront and ERP—decoupling fast-moving agent protocols from canonical commerce state and deterministic pricing guardrails. See [ARCHITECTURE.md](ARCHITECTURE.md) for details.

```mermaid
flowchart LR
  agents(["Autonomous Buyer Agents<br/><small>Procurement bots, AI apps, WebMCP</small>"])
  edge["Edge & Agent Auth<br/><small>RFC 9421 Web Bot Auth, rate limits</small>"]
  adapters["Pluggable Protocol Adapters<br/><small>UCP, ACP, MCP, A2A, Schema.org</small>"]
  core["Canonical Commerce Core<br/><small>SKUs, specs, ATP stock, Saga, Outbox</small>"]
  policy{"Policy & Negotiation Engine<br/><small>Floor margins, MAP, tiers, A2CN</small>"}
  payments["Settlement & Trust Layer<br/><small>Stripe SPT, AP2, OAuth Net-30, x402</small>"]
  erp(["Existing Storefront & ERP<br/><small>NetSuite, Odoo, Adobe/Shopify, EDI</small>"])
  agents -- "Signed requests" --> edge
  edge -- "Verified agent traffic" --> adapters
  adapters -- "Normalized ops" --> core
  core -- "Quote / counteroffer" --> policy
  core -- "Scoped token capture" --> payments
  core -- "Sync projection & order write-back" --> erp
```

## Target Customer Archetypes & Real Business Cases

Every technical chapter and mini-lab ties back to these three established-storefront profiles. See [BUSINESS_CASES.md](BUSINESS_CASES.md) for the full write-ups and the customer conversation toolkit.

| Case | Vertical |
| --- | --- |
| [Case A: Industrial & MRO / Building Supply Distributor](BUSINESS_CASES.md#case-a) | Industrial MRO, fasteners, electrical & plumbing supply |
| [Case B: Automotive Aftermarket & Fitment-Heavy Parts Retailer](BUSINESS_CASES.md#case-b) | Automotive aftermarket, heavy-duty truck, marine & powersports parts |
| [Case C: IT / Electronics VAR or Medical & Lab Supply Seller](BUSINESS_CASES.md#case-c) | IT hardware, commercial electronics, dental/medical/lab consumables |

## 4-Week Study Roadmap & Chapter Index

| Ch. | Module | Schedule | Est. Time | Readings |
| --- | --- | --- | --- | --- |
| Ch. 1 | [Post-Storefront Foundations](chapters/01-foundations.md) | Week 1 · Days 1–3 | 4–5 hrs | 3 req / 6 total |
| Ch. 2 | [Discovery & Commerce Protocols](chapters/02-discovery-commerce-protocols.md) | Week 1 · Days 4–7 | 6–7 hrs | 4 req / 8 total |
| Ch. 3 | [Payments, Identity & Trust](chapters/03-payments-identity-trust.md) | Week 2 · Days 1–3 | 5–6 hrs | 4 req / 8 total |
| Ch. 4 | [Canonical Commerce Core](chapters/04-canonical-commerce-core.md) | Week 2 · Days 4–7 | 6–7 hrs | 5 req / 8 total |
| Ch. 5 | [ERP/WMS, EDI & Cross-Border](chapters/05-erp-wms-edi-cross-border.md) | Week 3 · Days 1–4 | 6–7 hrs | 4 req / 10 total |
| Ch. 6 | [Autonomous Pricing & Negotiation](chapters/06-autonomous-pricing-negotiation.md) | Week 3 · Days 5–7 | 5–6 hrs | 3 req / 6 total |
| Ch. 7 | [Security, Governance & Testing](chapters/07-security-governance-testing.md) | Week 4 · Days 1–3 | 5–6 hrs | 4 req / 8 total |
| Ch. 8 | [Industry Economics & GTM](chapters/08-industry-economics-gtm.md) | Week 4 · Days 4–5 | 5–6 hrs | 4 req / 10 total |
| Ch. 9 | [Capstone — v1 Platform](chapters/09-capstone.md) | Week 4 · Days 6–7 | 6–8 hrs | 4 req / 5 total |

## Table of Contents

- [Syllabus (this page)](README.md)
- [Architecture](ARCHITECTURE.md) — the 5-layer extensible agent-native commerce architecture
- [Business Cases](BUSINESS_CASES.md) — three established-storefront industry cases, discovery questions, and objection handling
- [Reading Directory](READING_DIRECTORY.md) — master directory of all 69 verified references
- Chapters:
  - [Chapter 1: Foundations of Post-Storefront & Autonomous Commerce](chapters/01-foundations.md)
  - [Chapter 2: Agentic Commerce & Discovery Protocols (UCP, ACP, MCP, A2A)](chapters/02-discovery-commerce-protocols.md)
  - [Chapter 3: Agentic Payments, Identity, Delegation & Trust](chapters/03-payments-identity-trust.md)
  - [Chapter 4: Protocol-Agnostic Headless Commerce Architecture](chapters/04-canonical-commerce-core.md)
  - [Chapter 5: Supplier ERP/WMS, EDI Modernization & Cross-Border Fulfillment (Canada–US)](chapters/05-erp-wms-edi-cross-border.md)
  - [Chapter 6: Autonomous Pricing, Guardrails & Agent-to-Agent Negotiation](chapters/06-autonomous-pricing-negotiation.md)
  - [Chapter 7: Security, Governance, Abuse Prevention & Protocol Testing](chapters/07-security-governance-testing.md)
  - [Chapter 8: Industry Economics, Business Cases & Approaching Customers](chapters/08-industry-economics-gtm.md)
  - [Chapter 9: Capstone — Designing & Scoping Your v1 Extensible Platform](chapters/09-capstone.md)

- Asides:
  - [Aside: Applying the Agent-Native Platform to MLS & Real Estate Boards](asides/mls-real-estate-board.md)

## Progress Tracker

- [ ] Ch. 1: Post-Storefront Foundations
- [ ] Ch. 2: Discovery & Commerce Protocols
- [ ] Ch. 3: Payments, Identity & Trust
- [ ] Ch. 4: Canonical Commerce Core
- [ ] Ch. 5: ERP/WMS, EDI & Cross-Border
- [ ] Ch. 6: Autonomous Pricing & Negotiation
- [ ] Ch. 7: Security, Governance & Testing
- [ ] Ch. 8: Industry Economics & GTM
- [ ] Ch. 9: Capstone — v1 Platform
