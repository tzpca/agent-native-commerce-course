[Syllabus](README.md) · [Architecture](ARCHITECTURE.md) · [Reading Directory](READING_DIRECTORY.md) · [Chapter 8 — Industry Economics & GTM](chapters/08-industry-economics-gtm.md)

# Business Cases: Established-Storefront Industry Archetypes

Every technical chapter and mini-lab ties back to these three established-storefront profiles: companies that already run strong online storefronts and catalogs, but have not modernized for autonomous-agent commerce.

<a id="case-a"></a>

## Case A: Industrial & MRO / Building Supply Distributor

| | |
| --- | --- |
| **Vertical** | Industrial MRO, fasteners, electrical & plumbing supply |
| **Existing Stack** | Adobe Commerce or Salesforce Commerce Cloud + NetSuite/Epicor ERP, strong SEO/PPC, legacy EDI 850/856/810 for top 50 enterprise accounts. |
| **Agent Failure Mode** | 15,000+ SKUs have technical tolerances trapped in PDF spec sheets and HTML filters; mid-market buyers face manual email RFQs for case-pack breaks; zero UCP/ACP/MCP endpoints. |
| **Platform Value** | Exposes normalized spec search, live branch stock by postal code, instant rule-bound tier quotes, and programmatic checkout without replacing the existing web store or ERP. |

<a id="case-b"></a>

## Case B: Automotive Aftermarket & Fitment-Heavy Parts Retailer

| | |
| --- | --- |
| **Vertical** | Automotive aftermarket, heavy-duty truck, marine & powersports parts |
| **Existing Stack** | BigCommerce or custom legacy storefront + PIM/WMS, high enthusiast and pro-mechanic web traffic, ACES/PIES catalog feeds. |
| **Agent Failure Mode** | Year/make/model/engine fitment compatibility is locked inside browser dropdowns and JavaScript widgets; autonomous buyer agents either skip the catalog or trigger costly wrong-part returns. |
| **Platform Value** | Maps ACES 5.0 / PIES 8.0 fitment and interchange tables into deterministic machine-readable schemas and MCP/UCP tools with exact landed cost and return-policy guarantees. |

<a id="case-c"></a>

## Case C: IT / Electronics VAR or Medical & Lab Supply Seller

| | |
| --- | --- |
| **Vertical** | IT hardware, commercial electronics, dental/medical/lab consumables |
| **Existing Stack** | Shopify Plus or Salesforce B2B Commerce + multi-warehouse ERP, strict vendor MAP policies, account contract pricing, aggressive Cloudflare/Akamai WAF rules. |
| **Agent Failure Mode** | Anti-scraper WAF blocks legitimate buyer agents outright; static public list prices lose to competitors when agents compare landed cost + SLA, yet public discounting violates MAP agreements. |
| **Platform Value** | Verifies legitimate buyer agents via HTTP Message Signatures (Web Bot Auth), enforces private authenticated quote/negotiation guardrails under MAP, and settles via scoped payment tokens. |

<a id="customer-conversation-toolkit"></a>

## Customer Conversation Toolkit

### Discovery Questions

Use these five diagnostic questions to open executive or technical discovery calls with established online sellers and distributors:

1. What percentage of your mid-market orders still stall in manual email or phone RFQs because of case-pack breaks, freight math, or contract tier pricing?
2. Where does your real technical spec or fitment data live today (ERP, PIM, PDFs, ACES/PIES), and what share of returns come from wrong-spec or wrong-fitment orders?
3. How much of your digital acquisition budget goes to paid search/PPC today, and have you tested whether AI shopping agents can currently read your stock and checkout without hitting a WAF 403?
4. Which ERP/WMS and e-commerce platform own inventory truth today, and how do you currently protect MAP pricing and dealer territories online?
5. For cross-border Canada–US orders after the 2025 US de minimis suspension, can your current checkout compute guaranteed DDP landed cost with HS codes in real time?

### Objection Handling

| Common Prospect Objection | Architectural & Commercial Response |
| --- | --- |
| We already run Shopify Plus / Adobe Commerce / Salesforce — why do we need this? | Your storefront is optimized for human clicks, SEO, and PPC—not autonomous agents. We plug in as an additive API layer beside your existing store so you capture agent-driven orders across UCP, ACP, and MCP without replatforming. |
| Will AI agents commoditize our brand and crush our margins? | Only if you expose static list prices and thin descriptions. Structured specs, verified fitment, live branch stock, and guaranteed DDP delivery SLAs win on total landed value—while our deterministic policy engine enforces hard margin floors. |
| How do we protect vendor MAP agreements and avoid angering our dealers? | Public feeds stay strictly at MAP/list. Any volume discount or contract tier happens only inside authenticated, private agent-to-agent quote sessions scoped to verified buyer accounts. |
| Our WAF blocks bots to stop price scrapers — will this open us to abuse? | We replace blunt IP/bot blocking with cryptographic agent verification (RFC 9421 / Web Bot Auth), per-agent rate limits, and cart-lock caps so verified buyer agents transact while anonymous scrapers stay blocked. |
| We already have EDI for big customers — why add agent protocols? | EDI works for your top 50 contracted accounts after months of onboarding. Agent protocols give your next 5,000 mid-market and long-tail buyers instant self-service quoting and checkout—while still writing orders cleanly into your existing ERP/EDI flow. |

### ROI Framing

The cases and objection responses above frame ROI around outcomes an established seller already measures:

- **Incremental agent-driven orders without replatforming:** an additive API layer beside the existing store captures orders across UCP, ACP, and MCP.
- **Margin protection:** structured specs, verified fitment, live branch stock, and guaranteed DDP delivery SLAs compete on total landed value, while the policy engine enforces hard margin floors.
- **MAP and dealer protection:** public feeds stay at MAP/list; discounts occur only in authenticated, private quote sessions.
- **Fewer wrong-spec or wrong-fitment returns:** deterministic machine-readable spec and fitment data (see discovery question 2).
- **Mid-market and long-tail self-service:** instant quoting and checkout for buyers beyond the top contracted EDI accounts, while orders still write back into existing ERP/EDI flows.
- **Lower dependence on paid acquisition:** agents that can read stock and checkout without hitting WAF blocks (see discovery question 3).


See also: [Chapter 8 — Industry Economics & GTM](chapters/08-industry-economics-gtm.md) and its mini-lab, *Prepare a Customer-Ready Discovery Brief & Live Readiness Audit*.
