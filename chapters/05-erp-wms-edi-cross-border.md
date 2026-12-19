[← Previous: Ch. 4 Canonical Commerce Core](04-canonical-commerce-core.md) · [Syllabus](../README.md) · [Next: Ch. 6 Autonomous Pricing & Negotiation →](06-autonomous-pricing-negotiation.md)

# Chapter 5: Supplier ERP/WMS, EDI Modernization & Cross-Border Fulfillment (Canada–US)

**Week 3 · Days 1–4** · Estimated time: 6–7 hrs · 4 required / 10 total readings

---

## 1. Learning Objectives

- Design resilient connector patterns for established mid-market ERPs (NetSuite SuiteTalk REST, Odoo JSON-2, Epicor/SAP) without overwhelming ERP API rate limits.
- Translate cleanly between legacy X12 EDI transaction sets (850 PO, 855 Ack, 856 ASN, 810 Invoice) and real-time agentic commerce APIs.
- Build deterministic landed-cost calculation combining live parcel/LTL carrier rate-shopping, HS tariff classification, and duty/tax math.
- Navigate post-August 2025 Canada–US cross-border rules, including the suspension of US Section 321 duty-free de minimis, CUSMA/USMCA origin documentation, and CBSA CARM compliance.

## 2. Conceptual Frame

Established sellers with strong online storefronts rarely keep their source of truth inside the storefront—it lives in their ERP and WMS (NetSuite, Epicor Prophet 21, SAP, Odoo, or legacy AS/400 systems) alongside EDI pipelines serving major retail or industrial accounts. Polling an ERP synchronously on every agent catalog query will melt the customer's rate limits. Production platforms run a read-optimized canonical projection fed by incremental ERP syncs/webhooks for fast agent discovery, reserving synchronous ERP calls for final stock reservation and sales-order injection (or EDI 850/855/856/810 translation).

For North American sellers operating across the Canada–US border, cross-border math changed fundamentally in August 2025 when the United States suspended duty-free Section 321 de minimis treatment globally (Federal Register 2025-14897). Every cross-border parcel now requires accurate 10-digit HS/HTS classification, country-of-origin tracking, CUSMA/USMCA certificate data where eligible, and Canadian CBSA CARM importer readiness. Buyer agents strongly penalize surprise customs bills on delivery—meaning a platform that computes exact Delivered Duty Paid (DDP) landed cost in real time wins the autonomous checkout.

## 3. Key Terms & Standards

`SuiteTalk REST / ERP Projection` · `X12 EDI (850 / 855 / 856 / 810)` · `Multi-Carrier Rate Shopping` · `HS / HTS 10-Digit Classification` · `DDP vs. DAP Landed Cost` · `Section 321 Suspension (2025)` · `CUSMA / USMCA Origin` · `CBSA CARM`

## 4. Required Primary Sources (4)

_Verified primary specifications, engineering docs, regulations, and industry benchmarks._

1. **[Oracle NetSuite — SuiteTalk REST Web Services API Guide](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/book_1559132836.html)** — Docs · Oracle NetSuite Documentation  
   Study real-world mid-market ERP record models (InventoryItem, SalesOrder, Customer, PriceLevels), pagination, and concurrency limits.
2. **[Getting Started with the X12 EDI File Format](https://www.stedi.com/blog/getting-started-with-the-x12-file-format)** — Engineering Guide · Stedi Engineering  
   Learn envelope segments (ISA/GS/ST) and core B2B transaction sets (850 PO, 855 PO Ack, 856 ASN, 810 Invoice) so your platform bridges EDI and agent APIs.
3. **[EasyPost — Shipment Rates & Multi-Carrier API](https://docs.easypost.com/docs/shipments/rates)** — Docs · EasyPost Documentation  
   Examine how parcel and multi-carrier rate-shopping APIs return live transit-time and cost arrays required for deterministic landed-cost quotes.
4. **[Suspending Duty-Free De Minimis Treatment for All Countries (Aug 2025)](https://www.federalregister.gov/documents/full_text/html/2025/08/05/2025-14897.html)** — Regulation · U.S. Federal Register (2025-14897)  
   Understand why the 2025 suspension of Section 321 de minimis makes HS-code duty math and DDP landed-cost calculation mandatory on every CA-to-US shipment.

### Deep-Dive / Optional Sources (6)

1. **[Odoo 20.0 — External JSON-2 API Reference](https://www.odoo.com/documentation/20.0/developer/reference/external_api.html)** — Docs · Odoo Documentation  
   Compare a modern open-source ERP API against NetSuite when designing your pluggable ERP connector interface.
2. **[Harmonized System (HS) Codes Guide](https://www.trade.gov/harmonized-system-hs-codes)** — Docs · U.S. International Trade Administration (Trade.gov)  
   Learn 6-digit global HS roots vs. 10-digit national Schedule B/HTS codes required in your canonical SKU data model.
3. **[Canadian Customs Tariff](https://www.cbsa-asfc.gc.ca/trade-commerce/tariff-tarif/menu-eng.html)** — Regulation · Canada Border Services Agency (CBSA)  
   Reference Canada's official tariff classification schedules for inbound US-to-Canada cross-border orders.
4. **[Overview of CUSMA / USMCA Import Changes](https://www.cbsa-asfc.gc.ca/services/cusma-aceum/overview-survol-eng.html)** — Regulation · Canada Border Services Agency (CBSA)  
   Identify the Certification of Origin data elements your platform must store per SKU to qualify North American goods for preferential duty treatment.
5. **[Get Started with CARM (CBSA Assessment and Revenue Management)](https://www.canada.ca/en/border-services-agency/services/carm/register.html)** — Regulation · Government of Canada / CBSA  
   Understand commercial importer registration, financial security, and broker delegation rules for Canadian businesses importing/exporting.
6. **[E-Commerce Frequently Asked Questions](https://www.cbp.gov/trade/basic-import-export/e-commerce/faqs)** — Regulation · U.S. Customs and Border Protection (CBP)  
   Check CBP data-element requirements (importer of record, HTS, country of origin, value) for commercial e-commerce entries.

## 5. Self-Check Questions

1. Why is calling NetSuite's SuiteTalk REST API synchronously during agent product discovery an architectural anti-pattern, and how should read vs. write paths be split?
2. An industrial distributor (Case A) already receives EDI 850 Purchase Orders from its top 50 accounts. How does your platform reuse their existing EDI/ERP fulfillment workflow while serving autonomous buyer agents?
3. How did the August 2025 suspension of US de minimis treatment change the data fields required in your canonical SKU table for Canadian sellers shipping to US buyers?
4. What exact data inputs are needed to return a guaranteed DDP landed-cost quote to a buyer agent in under 400 ms?

## 6. Applied Mini-Lab: Architect an ERP-to-Agent Sync & Canada–US Landed-Cost Pipeline

_Grounded in Case A (Ontario-Based MRO Distributor Shipping to US & Canada)._

1. **Design the ERP connector** — Specify the incremental sync schedule, delta cursor, webhook ingestion, and write-back queue between NetSuite/Odoo and your canonical inventory/pricing store.
2. **Map EDI equivalence** — Create a field mapping table translating a canonical Agent Order into both a NetSuite SalesOrder payload and an X12 850 PO + 856 ASN return flow.
3. **Build the DDP formula** — Combine EasyPost live carrier rates, SKU HS code, CUSMA origin flag, brokerage fee, and GST/HST or US state sales tax into a deterministic landed-cost JSON response.

---

[← Previous: Ch. 4 Canonical Commerce Core](04-canonical-commerce-core.md) · [Syllabus](../README.md) · [Next: Ch. 6 Autonomous Pricing & Negotiation →](06-autonomous-pricing-negotiation.md)
