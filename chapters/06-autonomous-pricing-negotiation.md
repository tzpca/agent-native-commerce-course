[← Previous: Ch. 5 ERP/WMS, EDI & Cross-Border](05-erp-wms-edi-cross-border.md) · [Syllabus](../README.md) · [Next: Ch. 7 Security, Governance & Testing →](07-security-governance-testing.md)

# Chapter 6: Autonomous Pricing, Guardrails & Agent-to-Agent Negotiation

**Week 3 · Days 5–7** · Estimated time: 5–6 hrs · 3 required / 6 total readings

---

## 1. Learning Objectives

- Architect a deterministic policy engine enforcing hard commercial guardrails: floor margins, MAP compliance, volume breaks, aged-inventory discounts, and freight thresholds.
- Model multi-turn RFQ, quote, counteroffer, and signed-commitment state machines (UCP B2B negotiation extensions and A2CN).
- Prevent LLM negotiation exploits—including reservation-price leakage, sycophantic over-concession, and adversarial multi-session probing.
- Design multi-issue negotiation offers (trading unit price against order volume, lead time, or payment terms) rather than racing to the bottom on price alone.

## 2. Conceptual Frame

Pure protocol translation (mapping an existing catalog to UCP/ACP) will rapidly commoditize. The durable moat for an agent-native commerce platform is the Policy & Autonomous Negotiation Engine. Established B2B and specialty sellers already negotiate constantly via sales reps and email RFQs—quoting volume tiers, freight allowances, closeout discounts, and contract entitlements—but that process takes hours or days, causing autonomous buyer agents to purchase elsewhere.

Recent 2025–2026 benchmarks on agent-to-agent negotiation (arXiv 2506.00073) show a critical engineering truth: never let an unconstrained LLM decide prices. Unconstrained language models leak floor prices, fold under adversarial framing, and violate vendor Minimum Advertised Price (MAP) agreements. Instead, keep all pricing math inside a deterministic rules/optimization engine (inputs: landed cost, target margin, MAP floor, inventory age, buyer tier, order quantity) and expose structured quote/counteroffer transitions (as in Veyndo's UCP B2B extension and A2CN's signed commercial state machine) with strict TTLs and rate-limited probing defenses.

## 3. Key Terms & Standards

`Deterministic Policy Engine` · `Floor Margin & MAP Guardrails` · `Reservation Price Protection` · `Multi-Issue Bargaining` · `UCP B2B Negotiation Extension` · `A2CN Signed Commitments` · `Quote TTL & Inventory Lock`

## 4. Required Primary Sources (3)

_Verified primary specifications, engineering docs, regulations, and industry benchmarks._

1. **[B2B Negotiations Through UCP](https://www.veyndo.ai/docs/b2b-ucp-negotiation.html)** — Spec · Veyndo Technical Docs  
   Study how RFQ, quote, counteroffer, and expiry states extend UCP checkout sessions for structured B2B pricing workflows.
2. **[A2CN Protocol — A Shared Commercial State Machine](https://a2cn.io/protocol)** — Spec · a2cn.io  
   Examine cryptographically signed commercial commitments, offer TTLs, and deterministic state transitions between buyer and seller agents.
3. **[The Automated but Risky Game: Modeling and Benchmarking Agent-to-Agent Negotiations](https://arxiv.org/html/2506.00073v4)** — Paper · arXiv (2506.00073)  
   Focus on failure modes where LLM agents leak reservation prices, concede asymmetrically, or get manipulated—proving why hard deterministic policy guardrails are mandatory.

### Deep-Dive / Optional Sources (3)

1. **[The Current State of Automated Negotiation Theory: A Literature Review](https://arxiv.org/abs/2004.02614)** — Paper · arXiv (2004.02614)  
   Review multi-issue negotiation (price + volume + delivery SLA + payment terms) and Pareto-optimal concession curves.
2. **[Let's Negotiate! A Survey of Negotiation Dialogue Systems](https://arxiv.org/abs/2402.01097)** — Paper · arXiv (2402.01097)  
   Contrast natural-language bargaining agents with structured protocol-level negotiation, identifying where LLMs add value vs. risk.
3. **[A2CN Specification Repository](https://github.com/A2CN-protocol/A2CN/blob/main/spec/README.md)** — Spec · GitHub (A2CN-protocol)  
   Inspect the concrete payload schemas and commitment verification rules you can adapt for your own policy engine.

## 5. Self-Check Questions

1. Why is separating an LLM conversational layer from a deterministic pricing/policy engine mandatory when negotiating with external buyer agents?
2. How could a malicious buyer agent use 20 parallel quote sessions to reverse-engineer Case C's hidden floor price, and what defenses stop that probing?
3. In Case C (IT hardware VAR with strict vendor MAP rules), how does authenticated private agent-to-agent quoting stay compliant with MAP while still beating static public list prices?
4. Give a concrete example of a multi-issue counteroffer for Case A that protects gross margin better than a flat 8% unit-price discount.

## 6. Applied Mini-Lab: Design a Guarded B2B Negotiation Policy & Counteroffer State Machine

_Grounded in Case C (IT Hardware VAR) or Case A (MRO Distributor)._

1. **Write the policy schema** — Define a declarative JSON/YAML rule format encoding cost_basis, min_gross_margin_pct, map_floor_price, volume_tiers, aged_stock_bonus, and max_rounds.
2. **Implement deterministic counteroffer logic** — Write pseudocode or TypeScript for evaluateOffer(buyerOffer, policy, inventoryState) that returns ACCEPT, COUNTER (with multi-issue trade-off), REJECT, or ESCALATE_TO_HUMAN.
3. **Add anti-probing controls** — Specify session limits, quote-price quantization, and signed quote TTL tokens (A2CN-style) so quotes cannot be tampered with or harvested at scale.

---

[← Previous: Ch. 5 ERP/WMS, EDI & Cross-Border](05-erp-wms-edi-cross-border.md) · [Syllabus](../README.md) · [Next: Ch. 7 Security, Governance & Testing →](07-security-governance-testing.md)
