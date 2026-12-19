[← Previous: Ch. 3 Payments, Identity & Trust](03-payments-identity-trust.md) · [Syllabus](../README.md) · [Next: Ch. 5 ERP/WMS, EDI & Cross-Border →](05-erp-wms-edi-cross-border.md)

# Chapter 4: Protocol-Agnostic Headless Commerce Architecture

**Week 2 · Days 4–7** · Estimated time: 6–7 hrs · 5 required / 8 total readings

---

## 1. Learning Objectives

- Design a protocol-agnostic canonical data model covering SKUs, structured specs, unit-of-measure/case-packs, multi-warehouse inventory, and customer price entitlements.
- Architect thin, stateless inbound protocol adapters (UCP, ACP, MCP, REST) that translate cleanly onto one canonical core without leaking protocol assumptions into business logic.
- Build deterministic order state machines with atomic idempotency keys, Saga compensating transactions, and the Transactional Outbox pattern.
- Standardize outbound event delivery using the Standard Webhooks specification.

## 2. Conceptual Frame

Because agent protocols are still evolving rapidly in late 2026, hard-coding UCP or ACP payloads into your database or business logic is a trap. The durable architecture separates a Canonical Commerce Core from pluggable inbound protocol adapters on the front end and pluggable storefront/ERP connectors on the back end. The canonical core owns the single normalized representation of product specs, case-pack/pallet units of measure, branch-level Available-to-Promise (ATP) stock, tax/freight calculators, and the order state machine.

Autonomous agents retry aggressively on network timeouts and execute parallel price checks across dozens of suppliers. That makes distributed-systems hygiene non-negotiable: every mutating endpoint requires atomic idempotency-key locking with request-hash verification; multi-step allocations (reserve ERP stock -> capture SPT -> emit shipment instruction) require Saga orchestration with clean compensating rollbacks; and outbound state changes must flow through a Transactional Outbox signed per Standard Webhooks so buyer agents never miss an order confirmation or quote expiry.

## 3. Key Terms & Standards

`Canonical Commerce Core` · `Hexagonal / Ports-and-Adapters` · `Available-to-Promise (ATP)` · `Unit of Measure (UoM / Case-Pack)` · `Idempotency Key + Payload Hash` · `Saga Orchestration` · `Transactional Outbox` · `Standard Webhooks`

## 4. Required Primary Sources (5)

_Verified primary specifications, engineering docs, regulations, and industry benchmarks._

1. **[Design a Commerce Platform for Shoppers and AI Agents](https://experienceleague.adobe.com/en/docs/commerce/information-center/insights-and-guidance/architectural-foundations-agentic-commerce)** — Engineering Guide · Adobe Commerce Architecture Guide  
   Study how an established storefront platform decouples catalog, pricing, inventory, and checkout services to serve both human UIs and AI agents.
2. **[Idempotent Requests — Stripe API Reference](https://docs.stripe.com/api/idempotent_requests)** — Docs · Stripe Documentation  
   Apply atomic idempotency-key locking and payload-hash validation so retrying buyer agents never create duplicate orders or double-reserve stock.
3. **[Pattern: Saga (Distributed Order Orchestration)](https://microservices.io/patterns/data/saga.html)** — Engineering Guide · Microservices.io (Chris Richardson)  
   Design compensating transactions across inventory allocation, payment capture, and ERP order creation when any downstream call fails.
4. **[Pattern: Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox)** — Engineering Guide · Microservices.io (Chris Richardson)  
   Guarantee reliable event publication from your canonical order state machine to webhooks, search indexes, and ERP sync workers.
5. **[Standard Webhooks Specification](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md)** — Spec · Standard Webhooks  
   Adopt standard webhook-id, webhook-timestamp, and HMAC signature headers for outbound order, shipment, and quote-expiry notifications.

### Deep-Dive / Optional Sources (3)

1. **[Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)** — Engineering Guide · Stripe Engineering Blog  
   Study recovery points and failure-mode state transitions inside high-throughput checkout engines.
2. **[Agentic Commerce Protocol (ACP) Implementation Guide](https://docs.stripe.com/agentic-commerce/protocols/acp)** — Docs · Stripe Documentation  
   See how a thin ACP adapter translates protocol checkout sessions onto an underlying canonical order and payment model.
3. **[Use Your Own Checkout with UCP](https://docs.stripe.com/agentic-commerce/sellers/use-cases/retail/ucp)** — Docs · Stripe Documentation  
   Trace the exact adapter surface needed to map UCP checkout lifecycle calls onto a merchant's existing checkout and tax/shipping logic.

## 5. Self-Check Questions

1. Why must unit-of-measure conversions (each, inner box, master case, pallet) live inside the canonical core rather than inside an inbound UCP or MCP adapter?
2. Walk through what happens if a buyer agent times out right after your core captures a Stripe SPT but before the response reaches the agent, and the agent retries 2 seconds later.
3. How does the Transactional Outbox pattern prevent split-brain state between your PostgreSQL order table and outbound webhook/ERP sync queues?
4. When plugging your platform alongside an established Adobe Commerce or Shopify Plus store, how do you prevent overselling between human web checkouts and concurrent agent checkouts?

## 6. Applied Mini-Lab: Specify the Canonical Order State Machine & Adapter Interface

_Grounded in Case A (Industrial MRO Distributor)._

1. **Define canonical TypeScript interfaces** — Write the core schemas for CanonicalSKU (with typed specs, UoM tiers, HS code), InventoryPosition (by warehouse postal code), Quote, and Order.
2. **Draw the state machine** — Define valid transitions (DRAFT -> QUOTED -> RESERVED -> AUTHORIZED -> ERP_SYNCED -> FULFILLED, plus EXPIRED / COMPENSATED / CANCELLED) and invariant guards.
3. **Write an adapter contract** — Define a ProtocolAdapter interface that both a UCP adapter and an ACP adapter implement without touching the core pricing or Saga engine.

---

[← Previous: Ch. 3 Payments, Identity & Trust](03-payments-identity-trust.md) · [Syllabus](../README.md) · [Next: Ch. 5 ERP/WMS, EDI & Cross-Border →](05-erp-wms-edi-cross-border.md)
