[Syllabus](README.md) · [Architecture](ARCHITECTURE.md) · [Business Cases](BUSINESS_CASES.md)

# Master Reading Directory

All 69 verified sources (35 required · 34 deep-dive), organized by chapter. Every external link was verified live in December 2026.

| Ch. | Chapter | Required | Deep-Dive | Total |
| --- | --- | --- | --- | --- |
| 1 | [Post-Storefront Foundations](#chapter-1-post-storefront-foundations) | 3 | 3 | 6 |
| 2 | [Discovery & Commerce Protocols](#chapter-2-discovery--commerce-protocols) | 4 | 4 | 8 |
| 3 | [Payments, Identity & Trust](#chapter-3-payments-identity--trust) | 4 | 4 | 8 |
| 4 | [Canonical Commerce Core](#chapter-4-canonical-commerce-core) | 5 | 3 | 8 |
| 5 | [ERP/WMS, EDI & Cross-Border](#chapter-5-erpwms-edi--cross-border) | 4 | 6 | 10 |
| 6 | [Autonomous Pricing & Negotiation](#chapter-6-autonomous-pricing--negotiation) | 3 | 3 | 6 |
| 7 | [Security, Governance & Testing](#chapter-7-security-governance--testing) | 4 | 4 | 8 |
| 8 | [Industry Economics & GTM](#chapter-8-industry-economics--gtm) | 4 | 6 | 10 |
| 9 | [Capstone — v1 Platform](#chapter-9-capstone--v1-platform) | 4 | 1 | 5 |

## Chapter 1: Post-Storefront Foundations

Chapter file: [Chapter 1: Foundations of Post-Storefront & Autonomous Commerce](chapters/01-foundations.md)

| # | Resource | Publisher | Type | Tier | What to Focus On |
| --- | --- | --- | --- | --- | --- |
| 1 | [Building the Universal Commerce Protocol (2026)](https://shopify.engineering/ucp) | Shopify Engineering (Ilya Grigorik) | Engineering Guide | Required | Study why commerce is universal in primitives (discovery, checkout, identity, fulfillment) yet non-uniform in merchant rules, and how capability negotiation bridges that gap. |
| 2 | [AI x Commerce](https://a16z.com/ai-x-commerce/) | Andreessen Horowitz (a16z) | Industry Report | Required | Focus on how discovery shifts from human search/ads to deterministic agent evaluation, and why incumbent storefront stacks face structural disintermediation. |
| 3 | [New Tech and Tools for Retailers to Succeed in an Agentic Shopping Era](https://blog.google/products/ads-commerce/agentic-commerce-ai-tools-protocol-retailers-platforms/) | Google Official Blog | Industry Report | Required | Note the ecosystem alignment across Google, Shopify, Etsy, Walmart, and Stripe, and how open protocol layers sit above existing retail backends. |
| 4 | [Under the Hood: Universal Commerce Protocol (UCP)](https://developers.googleblog.com/en/under-the-hood-universal-commerce-protocol-ucp/) | Google Developers Blog | Engineering Guide | Deep-Dive | Examine the transport-agnostic design (REST, MCP, A2A) and how capability discovery avoids N-by-M custom integrations across platforms. |
| 5 | [Shipping WebMCP Tools for Storefronts and Checkout (Dec 2026)](https://shopify.engineering/webmcp) | Shopify Engineering | Engineering Guide | Deep-Dive | Observe how browser-based agents and structured tool declarations converge, showing the bridge between human storefronts and headless agent APIs. |
| 6 | [Stripe & the APIs of the Future](https://a16z.com/stripe-the-apis-of-the-future/) | Andreessen Horowitz (a16z) | Industry Report | Deep-Dive | Analyze the thesis that machine-to-machine commerce requires programmable financial and compliance rails rather than human UI wrappers. |

## Chapter 2: Discovery & Commerce Protocols

Chapter file: [Chapter 2: Agentic Commerce & Discovery Protocols (UCP, ACP, MCP, A2A)](chapters/02-discovery-commerce-protocols.md)

| # | Resource | Publisher | Type | Tier | What to Focus On |
| --- | --- | --- | --- | --- | --- |
| 1 | [Universal Commerce Protocol (UCP) Specification Overview](https://ucp.dev/specification/overview/) | ucp.dev | Spec | Required | Learn the /.well-known/ucp manifest structure, capability versioning, extension namespaces, and the separation of checkout from payment handlers. |
| 2 | [Agentic Commerce Protocol (ACP) Architecture](https://www.agenticcommerce.dev/docs/concepts/architecture) | agenticcommerce.dev | Spec | Required | Map the interaction boundaries between buyer agent, merchant checkout endpoints, and payment service providers while preserving merchant-of-record control. |
| 3 | [Model Context Protocol (MCP) Specification (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/basic) | modelcontextprotocol.io | Spec | Required | Focus on JSON-RPC 2.0 lifecycle, tool schemas, resource URIs, and authorization mechanics when exposing a commerce core as an MCP server. |
| 4 | [Agent2Agent (A2A) Protocol Specification](https://github.com/a2aproject/A2A/blob/main/docs/specification.md) | Linux Foundation / a2aproject | Spec | Required | Study Agent Cards, asynchronous task lifecycles, and artifact exchange for long-running B2B quotes and multi-turn supplier interactions. |
| 5 | [Google Universal Commerce Protocol (UCP) Merchant Guide](https://developers.google.com/merchant/ucp/guides/overview) | Google for Developers | Docs | Deep-Dive | Contrast open protocol discovery with Google's production merchant verification and Merchant Center trust gating. |
| 6 | [Schema.org Product & Offer Vocabulary](https://schema.org/Product) | Schema.org | Spec | Deep-Dive | Identify the canonical structured fields (gtin, mpn, offers, hasMeasurement, additionalProperty) that prevent spec ambiguity for buyer agents. |
| 7 | [Schema.org MerchantReturnPolicy](https://schema.org/MerchantReturnPolicy) | Schema.org | Spec | Deep-Dive | Learn how to encode restocking fees, return windows, and freight-return liability in machine-readable JSON-LD. |
| 8 | [GS1 Digital Link Standard](https://ref.gs1.org/standards/digital-link/) | GS1 | Spec | Deep-Dive | Understand how globally unique GTIN/lot/serial URI syntax resolves physical industrial and retail SKUs directly to structured data endpoints. |

## Chapter 3: Payments, Identity & Trust

Chapter file: [Chapter 3: Agentic Payments, Identity, Delegation & Trust](chapters/03-payments-identity-trust.md)

| # | Resource | Publisher | Type | Tier | What to Focus On |
| --- | --- | --- | --- | --- | --- |
| 1 | [Shared Payment Tokens (SPT) Concepts](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens) | Stripe Documentation | Docs | Required | Master how SPTs bind a buyer's payment credential to a specific seller, max amount, currency, and expiry so agents never touch raw PANs. |
| 2 | [Agent Payments Protocol (AP2) Specification](https://ap2-protocol.org/ap2/specification/) | ap2-protocol.org | Spec | Required | Study the role split between Shopping Agent, Merchant Endpoint, Credentials Provider, and Payment Processor in verifiable agent transactions. |
| 3 | [x402 Protocol Specification v2 (HTTP 402 Payments)](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md) | Coinbase / x402 | Spec | Required | Understand stateless machine-to-machine payment negotiation over HTTP 402 Payment Required headers for metered APIs and instant settlement. |
| 4 | [The OAuth 2.1 Authorization Framework (IETF Draft)](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) | IETF Datatracker | Spec | Required | Review PKCE, sender-constrained tokens, and narrow scope delegation patterns required for B2B account-linked buying agents. |
| 5 | [AP2 Payment Mandate Specification](https://ap2-protocol.org/ap2/payment_mandate/) | ap2-protocol.org | Spec | Deep-Dive | Inspect the cryptographic Intent Mandate and Cart Mandate structures that prove human-present vs. human-absent authorization for dispute defense. |
| 6 | [RFC 9421: HTTP Message Signatures](https://www.rfc-editor.org/info/rfc9421) | IETF RFC Editor | Spec | Deep-Dive | Learn how request headers and bodies are cryptographically signed end-to-end—the foundation for verifying agent identity and non-repudiation. |
| 7 | [RFC 7517: JSON Web Key (JWK)](https://www.rfc-editor.org/info/rfc7517) | IETF RFC Editor | Spec | Deep-Dive | Review key rotation, kid headers, and JWKS publication used by UCP, AP2, and OAuth servers to verify signatures without shared secrets. |
| 8 | [How Will My Agent Pay for Things? (Agent Payments Stack)](https://a16z.com/newsletter/agent-payments-stack/) | Andreessen Horowitz (a16z) | Industry Report | Deep-Dive | Compare card-network tokenization, virtual cards, ACH/net-terms, and stablecoin rails against chargeback liability in autonomous purchasing. |

## Chapter 4: Canonical Commerce Core

Chapter file: [Chapter 4: Protocol-Agnostic Headless Commerce Architecture](chapters/04-canonical-commerce-core.md)

| # | Resource | Publisher | Type | Tier | What to Focus On |
| --- | --- | --- | --- | --- | --- |
| 1 | [Design a Commerce Platform for Shoppers and AI Agents](https://experienceleague.adobe.com/en/docs/commerce/information-center/insights-and-guidance/architectural-foundations-agentic-commerce) | Adobe Commerce Architecture Guide | Engineering Guide | Required | Study how an established storefront platform decouples catalog, pricing, inventory, and checkout services to serve both human UIs and AI agents. |
| 2 | [Idempotent Requests — Stripe API Reference](https://docs.stripe.com/api/idempotent_requests) | Stripe Documentation | Docs | Required | Apply atomic idempotency-key locking and payload-hash validation so retrying buyer agents never create duplicate orders or double-reserve stock. |
| 3 | [Pattern: Saga (Distributed Order Orchestration)](https://microservices.io/patterns/data/saga.html) | Microservices.io (Chris Richardson) | Engineering Guide | Required | Design compensating transactions across inventory allocation, payment capture, and ERP order creation when any downstream call fails. |
| 4 | [Pattern: Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox) | Microservices.io (Chris Richardson) | Engineering Guide | Required | Guarantee reliable event publication from your canonical order state machine to webhooks, search indexes, and ERP sync workers. |
| 5 | [Standard Webhooks Specification](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md) | Standard Webhooks | Spec | Required | Adopt standard webhook-id, webhook-timestamp, and HMAC signature headers for outbound order, shipment, and quote-expiry notifications. |
| 6 | [Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency) | Stripe Engineering Blog | Engineering Guide | Deep-Dive | Study recovery points and failure-mode state transitions inside high-throughput checkout engines. |
| 7 | [Agentic Commerce Protocol (ACP) Implementation Guide](https://docs.stripe.com/agentic-commerce/protocols/acp) | Stripe Documentation | Docs | Deep-Dive | See how a thin ACP adapter translates protocol checkout sessions onto an underlying canonical order and payment model. |
| 8 | [Use Your Own Checkout with UCP](https://docs.stripe.com/agentic-commerce/sellers/use-cases/retail/ucp) | Stripe Documentation | Docs | Deep-Dive | Trace the exact adapter surface needed to map UCP checkout lifecycle calls onto a merchant's existing checkout and tax/shipping logic. |

## Chapter 5: ERP/WMS, EDI & Cross-Border

Chapter file: [Chapter 5: Supplier ERP/WMS, EDI Modernization & Cross-Border Fulfillment (Canada–US)](chapters/05-erp-wms-edi-cross-border.md)

| # | Resource | Publisher | Type | Tier | What to Focus On |
| --- | --- | --- | --- | --- | --- |
| 1 | [Oracle NetSuite — SuiteTalk REST Web Services API Guide](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/book_1559132836.html) | Oracle NetSuite Documentation | Docs | Required | Study real-world mid-market ERP record models (InventoryItem, SalesOrder, Customer, PriceLevels), pagination, and concurrency limits. |
| 2 | [Getting Started with the X12 EDI File Format](https://www.stedi.com/blog/getting-started-with-the-x12-file-format) | Stedi Engineering | Engineering Guide | Required | Learn envelope segments (ISA/GS/ST) and core B2B transaction sets (850 PO, 855 PO Ack, 856 ASN, 810 Invoice) so your platform bridges EDI and agent APIs. |
| 3 | [EasyPost — Shipment Rates & Multi-Carrier API](https://docs.easypost.com/docs/shipments/rates) | EasyPost Documentation | Docs | Required | Examine how parcel and multi-carrier rate-shopping APIs return live transit-time and cost arrays required for deterministic landed-cost quotes. |
| 4 | [Suspending Duty-Free De Minimis Treatment for All Countries (Aug 2025)](https://www.federalregister.gov/documents/full_text/html/2025/08/05/2025-14897.html) | U.S. Federal Register (2025-14897) | Regulation | Required | Understand why the 2025 suspension of Section 321 de minimis makes HS-code duty math and DDP landed-cost calculation mandatory on every CA-to-US shipment. |
| 5 | [Odoo 20.0 — External JSON-2 API Reference](https://www.odoo.com/documentation/20.0/developer/reference/external_api.html) | Odoo Documentation | Docs | Deep-Dive | Compare a modern open-source ERP API against NetSuite when designing your pluggable ERP connector interface. |
| 6 | [Harmonized System (HS) Codes Guide](https://www.trade.gov/harmonized-system-hs-codes) | U.S. International Trade Administration (Trade.gov) | Docs | Deep-Dive | Learn 6-digit global HS roots vs. 10-digit national Schedule B/HTS codes required in your canonical SKU data model. |
| 7 | [Canadian Customs Tariff](https://www.cbsa-asfc.gc.ca/trade-commerce/tariff-tarif/menu-eng.html) | Canada Border Services Agency (CBSA) | Regulation | Deep-Dive | Reference Canada's official tariff classification schedules for inbound US-to-Canada cross-border orders. |
| 8 | [Overview of CUSMA / USMCA Import Changes](https://www.cbsa-asfc.gc.ca/services/cusma-aceum/overview-survol-eng.html) | Canada Border Services Agency (CBSA) | Regulation | Deep-Dive | Identify the Certification of Origin data elements your platform must store per SKU to qualify North American goods for preferential duty treatment. |
| 9 | [Get Started with CARM (CBSA Assessment and Revenue Management)](https://www.canada.ca/en/border-services-agency/services/carm/register.html) | Government of Canada / CBSA | Regulation | Deep-Dive | Understand commercial importer registration, financial security, and broker delegation rules for Canadian businesses importing/exporting. |
| 10 | [E-Commerce Frequently Asked Questions](https://www.cbp.gov/trade/basic-import-export/e-commerce/faqs) | U.S. Customs and Border Protection (CBP) | Regulation | Deep-Dive | Check CBP data-element requirements (importer of record, HTS, country of origin, value) for commercial e-commerce entries. |

## Chapter 6: Autonomous Pricing & Negotiation

Chapter file: [Chapter 6: Autonomous Pricing, Guardrails & Agent-to-Agent Negotiation](chapters/06-autonomous-pricing-negotiation.md)

| # | Resource | Publisher | Type | Tier | What to Focus On |
| --- | --- | --- | --- | --- | --- |
| 1 | [B2B Negotiations Through UCP](https://www.veyndo.ai/docs/b2b-ucp-negotiation.html) | Veyndo Technical Docs | Spec | Required | Study how RFQ, quote, counteroffer, and expiry states extend UCP checkout sessions for structured B2B pricing workflows. |
| 2 | [A2CN Protocol — A Shared Commercial State Machine](https://a2cn.io/protocol) | a2cn.io | Spec | Required | Examine cryptographically signed commercial commitments, offer TTLs, and deterministic state transitions between buyer and seller agents. |
| 3 | [The Automated but Risky Game: Modeling and Benchmarking Agent-to-Agent Negotiations](https://arxiv.org/html/2506.00073v4) | arXiv (2506.00073) | Paper | Required | Focus on failure modes where LLM agents leak reservation prices, concede asymmetrically, or get manipulated—proving why hard deterministic policy guardrails are mandatory. |
| 4 | [The Current State of Automated Negotiation Theory: A Literature Review](https://arxiv.org/abs/2004.02614) | arXiv (2004.02614) | Paper | Deep-Dive | Review multi-issue negotiation (price + volume + delivery SLA + payment terms) and Pareto-optimal concession curves. |
| 5 | [Let's Negotiate! A Survey of Negotiation Dialogue Systems](https://arxiv.org/abs/2402.01097) | arXiv (2402.01097) | Paper | Deep-Dive | Contrast natural-language bargaining agents with structured protocol-level negotiation, identifying where LLMs add value vs. risk. |
| 6 | [A2CN Specification Repository](https://github.com/A2CN-protocol/A2CN/blob/main/spec/README.md) | GitHub (A2CN-protocol) | Spec | Deep-Dive | Inspect the concrete payload schemas and commitment verification rules you can adapt for your own policy engine. |

## Chapter 7: Security, Governance & Testing

Chapter file: [Chapter 7: Security, Governance, Abuse Prevention & Protocol Testing](chapters/07-security-governance-testing.md)

| # | Resource | Publisher | Type | Tier | What to Focus On |
| --- | --- | --- | --- | --- | --- |
| 1 | [OWASP Top 10 for LLM & GenAI Applications (Project Repo)](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications) | OWASP | Spec | Required | Focus on prompt injection, excessive agency, and tool-abuse threat models whenever an LLM interprets external product or quote data. |
| 2 | [OWASP Agentic Top 10 to PCI-DSS Crosswalk](https://github.com/GenAI-Security-Project/crosswalk/blob/main/agentic-top10/Agentic_PCIDSS.md) | OWASP GenAI Security Project | Spec | Required | Map agentic security risks directly onto PCI-DSS requirements so your platform keeps the Cardholder Data Environment (CDE) strictly isolated. |
| 3 | [Web Bot Auth — Cryptographic Agent Verification](https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/) | Cloudflare Documentation | Docs | Required | Solve the #1 established-storefront blocker: letting verified shopping agents pass WAF/bot defenses using RFC 9421 HTTP Message Signatures instead of brittle IP allowlists. |
| 4 | [Universal Commerce Protocol — Conformance Test Suite](https://github.com/Universal-Commerce-Protocol/conformance) | GitHub (Universal-Commerce-Protocol) | Docs | Required | Study how automated protocol conformance harnesses validate discovery manifests, checkout transitions, and error contracts in CI. |
| 5 | [Securing Agentic Commerce with Visa and Mastercard](https://blog.cloudflare.com/secure-agentic-commerce/) | Cloudflare Blog | Engineering Guide | Deep-Dive | See how edge cryptographic agent authentication pairs with card-network tokenization to prevent bot fraud and unauthorized scraping. |
| 6 | [Agents in the CDE (Nov 2026 Presentation)](https://www.pcisecuritystandards.org/wp-content/uploads/2026/11/EURCM_T2_WED_07_ODERELE_FINAL.pdf) | PCI Security Standards Council | Industry Report | Deep-Dive | Review the PCI SSC's late-2026 framing on scoping, segmentation, and audit evidence when autonomous agents participate in payment flows. |
| 7 | [PCI DSS Tokenization Guidelines Information Supplement](https://listings.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf) | PCI Security Standards Council | Spec | Deep-Dive | Verify the exact architectural conditions under which tokenized payment flows reduce PCI-DSS audit scope. |
| 8 | [AP2 Agent Authorization Framework](https://ap2-protocol.org/ap2/agent_authorization/) | ap2-protocol.org | Spec | Deep-Dive | Examine delegation boundaries, revocation, and audit logging for autonomous purchasing mandates. |

## Chapter 8: Industry Economics & GTM

Chapter file: [Chapter 8: Industry Economics, Business Cases & Approaching Customers](chapters/08-industry-economics-gtm.md)

| # | Resource | Publisher | Type | Tier | What to Focus On |
| --- | --- | --- | --- | --- | --- |
| 1 | [AI Adoption Index 2026 Report (Aug 2026)](https://www.naw.org/wp-content/uploads/2026/08/MDM_NAW_AI_Adoption_Index_2026_Report_V2.pdf) | NAW & Modern Distribution Management (MDM) | Industry Report | Required | Benchmark where North American wholesale distributors actually are on AI and digital commerce in late 2026—critical vocabulary for executive discovery calls. |
| 2 | [2026 Enterprise Technology Report: From Pilot to Production](https://register.machalliance.org/hubfs/2026%20Enterprise%20technology%20report%20%28Annual%20research%29/MACH%20Alliance%20Enterprise%20Technology%20Report.pdf) | MACH Alliance | Industry Report | Required | Understand how established enterprises modernize legacy monolithic commerce stacks via composable API layers rather than risky rip-and-replace migrations. |
| 3 | [Auto Care Association Releases ACES 5.0 and PIES 8.0 (Apr 2026)](https://www.autocare.org/news/latest-news/details/2026/04/02/auto-care-association-releases-aces--5.0-and-pies--8.0) | Auto Care Association | Industry Report | Required | Learn the exact industry data standards powering automotive aftermarket storefronts so you can speak credibly to fitment-heavy parts retailers. |
| 4 | [Upping the Ante: B2B Distributors Continue to Grow Ecommerce](https://www.digitalcommerce360.com/industry-resource/upping-the-ante-b2b-distributors-continue-to-grow-ecommerce/) | Digital Commerce 360 | Industry Report | Required | Review B2B distributor online revenue benchmarks, portal adoption rates, and where self-service storefronts still stall on complex orders. |
| 5 | [Where 400 Distributors Are Investing in AI Today (Apr 2026)](https://www.naw.org/wp-content/uploads/2026/04/MDM-NAW-Research-Paper-In-Pursuit-of-Value-Where-400-Distributors-are-Investing-in-AI-Today-April-2026.pdf) | NAW & MDM Research Paper | Industry Report | Deep-Dive | Identify which ROI metrics (quote turnaround time, order accuracy, margin protection) actually unlock budget from distribution COOs and VPs of eCommerce. |
| 6 | [Grainger — B2B eCommerce Case Study](https://aiinstitute.hbs.edu/platform-digit/submission/grainger-b2b-ecommerce-perfection/) | Harvard Business School Digital Initiative | Case Study | Deep-Dive | Analyze how an industrial leader turned structured product data and digital self-service into a durable moat—and where mid-market distributors lag behind. |
| 7 | [McMaster-Carr — Delivering Supplies and Service](https://aiinstitute.hbs.edu/platform-rctom/submission/mcmaster-carr-delivering-supplies-and-service/) | Harvard Business School | Case Study | Deep-Dive | Study the gold standard of deterministic technical catalog taxonomy and same-day fulfillment promises—the exact properties autonomous buyer agents reward. |
| 8 | [Zoro's Composable Tech Captures the Customer](https://machalliance.org/insights-hub/zoro-s-composable-tech-captures-the-customer) | MACH Alliance | Case Study | Deep-Dive | Examine how Grainger's high-growth digital subsidiary scaled millions of SKUs on composable APIs—a direct template for agent-ready modernization. |
| 9 | [Building a Direct-to-Consumer Strategy Without Alienating Distributors](https://hbr.org/2018/12/building-a-direct-to-consumer-strategy-without-alienating-your-distributors) | Harvard Business Review | Industry Report | Deep-Dive | Prepare for the channel-conflict objection: how brands protect MAP, dealer territories, and wholesale margins while opening new digital channels. |
| 10 | [Mitigating E-Commerce Channel Conflicts](https://www.bcg.com/publications/2021/mitigating-e-commerce-channel-conflicts) | Boston Consulting Group (BCG) | Industry Report | Deep-Dive | Extract concrete commercial governance levers (SKU differentiation, authenticated tier pricing, MAP enforcement) to build into your customer pitch. |

## Chapter 9: Capstone — v1 Platform

Chapter file: [Chapter 9: Capstone — Designing & Scoping Your v1 Extensible Platform](chapters/09-capstone.md)

| # | Resource | Publisher | Type | Tier | What to Focus On |
| --- | --- | --- | --- | --- | --- |
| 1 | [Universal Commerce Protocol — Official Schemas & OpenAPI](https://github.com/Universal-Commerce-Protocol/ucp) | GitHub (Universal-Commerce-Protocol/ucp) | Spec | Required | Pull the authoritative JSON Schemas and OpenAPI specs to generate typed adapter stubs for your v1 capstone. |
| 2 | [Agentic Commerce Protocol — Official OpenAPI & JSON Schemas](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) | GitHub (agentic-commerce-protocol) | Spec | Required | Compare ACP's checkout session and webhook schemas directly against UCP to validate your protocol-agnostic canonical data model. |
| 3 | [Universal Commerce Protocol — Reference Server Samples](https://github.com/Universal-Commerce-Protocol/samples) | GitHub (Universal-Commerce-Protocol/samples) | Docs | Required | Inspect working reference server implementations to verify manifest routes, signing headers, and checkout state transitions. |
| 4 | [Accept One-Time Payments from Agents](https://docs.stripe.com/agentic-commerce/sellers/one-time-payments) | Stripe Documentation | Docs | Required | Follow the end-to-end seller integration flow for validating and capturing Shared Payment Tokens in your v1 checkout adapter. |
| 5 | [How x402 Works — Developer Architecture](https://docs.cdp.coinbase.com/x402/how-it-works) | Coinbase Developer Platform | Docs | Deep-Dive | Evaluate adding an optional x402 settlement adapter for autonomous API-to-API micro-orders or paid spec/quote endpoints. |
