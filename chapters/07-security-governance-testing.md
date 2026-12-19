[← Previous: Ch. 6 Autonomous Pricing & Negotiation](06-autonomous-pricing-negotiation.md) · [Syllabus](../README.md) · [Next: Ch. 8 Industry Economics & GTM →](08-industry-economics-gtm.md)

# Chapter 7: Security, Governance, Abuse Prevention & Protocol Testing

**Week 4 · Days 1–3** · Estimated time: 5–6 hrs · 4 required / 8 total readings

---

## 1. Learning Objectives

- Defend agent-facing commerce APIs against OWASP LLM/Agentic threats, including indirect prompt injection embedded in catalog or RFQ fields and excessive agency.
- Solve the established-storefront WAF conflict by admitting cryptographically verified shopping agents via Cloudflare Web Bot Auth (RFC 9421) while blocking abusive scrapers.
- Maintain strict PCI-DSS scope isolation when autonomous agents initiate tokenized payments, aligned with the PCI SSC's late-2026 Agents in the CDE guidance.
- Build automated CI protocol conformance and adversarial test harnesses modeled on the official UCP Conformance Suite.

## 2. Conceptual Frame

Established e-commerce businesses have spent a decade tuning Cloudflare, Akamai, and Fastly WAF rules to block headless browsers and price scrapers. As a result, their very first agentic commerce failure is self-inflicted: legitimate buyer agents get HTTP 403s at the edge. Solving this without opening the door to competitive scraping requires cryptographic agent authentication—such as Cloudflare Web Bot Auth backed by RFC 9421 HTTP Message Signatures—paired with tiered rate limits, inventory-hoarding caps, and strict schema validation.

Inside the platform, security teams must assume every inbound RFQ note, shipping instruction, or external product attribute is untrusted data that may carry indirect prompt injection. By keeping payment credentials tokenized outside your Cardholder Data Environment (per the OWASP Agentic–PCI-DSS Crosswalk and PCI SSC Tokenization Guidelines), enforcing deterministic authorization on every state transition, and running automated protocol conformance tests in CI, you turn security from a customer objection into a competitive selling point.

## 3. Key Terms & Standards

`OWASP Agentic Top 10` · `Indirect Prompt Injection` · `Web Bot Auth (RFC 9421)` · `Inventory Hoarding DoS` · `PCI-DSS CDE Segmentation` · `Tokenization Scope Reduction` · `Protocol Conformance CI Harness`

## 4. Required Primary Sources (4)

_Verified primary specifications, engineering docs, regulations, and industry benchmarks._

1. **[OWASP Top 10 for LLM & GenAI Applications (Project Repo)](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications)** — Spec · OWASP  
   Focus on prompt injection, excessive agency, and tool-abuse threat models whenever an LLM interprets external product or quote data.
2. **[OWASP Agentic Top 10 to PCI-DSS Crosswalk](https://github.com/GenAI-Security-Project/crosswalk/blob/main/agentic-top10/Agentic_PCIDSS.md)** — Spec · OWASP GenAI Security Project  
   Map agentic security risks directly onto PCI-DSS requirements so your platform keeps the Cardholder Data Environment (CDE) strictly isolated.
3. **[Web Bot Auth — Cryptographic Agent Verification](https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/)** — Docs · Cloudflare Documentation  
   Solve the #1 established-storefront blocker: letting verified shopping agents pass WAF/bot defenses using RFC 9421 HTTP Message Signatures instead of brittle IP allowlists.
4. **[Universal Commerce Protocol — Conformance Test Suite](https://github.com/Universal-Commerce-Protocol/conformance)** — Docs · GitHub (Universal-Commerce-Protocol)  
   Study how automated protocol conformance harnesses validate discovery manifests, checkout transitions, and error contracts in CI.

### Deep-Dive / Optional Sources (4)

1. **[Securing Agentic Commerce with Visa and Mastercard](https://blog.cloudflare.com/secure-agentic-commerce/)** — Engineering Guide · Cloudflare Blog  
   See how edge cryptographic agent authentication pairs with card-network tokenization to prevent bot fraud and unauthorized scraping.
2. **[Agents in the CDE (Nov 2026 Presentation)](https://www.pcisecuritystandards.org/wp-content/uploads/2026/11/EURCM_T2_WED_07_ODERELE_FINAL.pdf)** — Industry Report · PCI Security Standards Council  
   Review the PCI SSC's late-2026 framing on scoping, segmentation, and audit evidence when autonomous agents participate in payment flows.
3. **[PCI DSS Tokenization Guidelines Information Supplement](https://listings.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf)** — Spec · PCI Security Standards Council  
   Verify the exact architectural conditions under which tokenized payment flows reduce PCI-DSS audit scope.
4. **[AP2 Agent Authorization Framework](https://ap2-protocol.org/ap2/agent_authorization/)** — Spec · ap2-protocol.org  
   Examine delegation boundaries, revocation, and audit logging for autonomous purchasing mandates.

## 5. Self-Check Questions

1. How does an established retailer's existing anti-bot WAF break autonomous buyer agents, and why is RFC 9421 Web Bot Auth superior to IP allowlisting?
2. Trace an inventory-hoarding denial-of-service attack where rival bots reserve 100% of Case B's top-selling brake kits via checkout sessions without paying, and design three mitigations.
3. According to the OWASP Agentic–PCI-DSS Crosswalk, what architectural boundary ensures your negotiation and catalog services stay completely out of PCI-DSS CDE scope?
4. What classes of regressions should an automated UCP/ACP conformance suite catch before any adapter release reaches production?

## 6. Applied Mini-Lab: Build a Threat Model & CI Conformance Checklist

_Grounded in Case C (Shopify Plus / Salesforce B2B Seller behind Cloudflare WAF)._

1. **Map the trust boundaries** — Draw a security boundary diagram separating Edge/WAF (Web Bot Auth), Protocol Adapters, Policy Engine, ERP Connector, and Tokenized Payment Vault (CDE).
2. **Author 5 adversarial test cases** — Write concrete test vectors for: prompt injection in RFQ notes, forged RFC 9421 signature, replayed SPT token, expired quote checkout, and cart-reservation flooding.
3. **Define the CI gate** — List the exact UCP conformance checks, OpenAPI schema validations, and idempotency fuzz tests that must pass before deployment.

---

[← Previous: Ch. 6 Autonomous Pricing & Negotiation](06-autonomous-pricing-negotiation.md) · [Syllabus](../README.md) · [Next: Ch. 8 Industry Economics & GTM →](08-industry-economics-gtm.md)
