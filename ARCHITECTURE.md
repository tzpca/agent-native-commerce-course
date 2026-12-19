[Syllabus](README.md) · [Business Cases](BUSINESS_CASES.md) · [Reading Directory](READING_DIRECTORY.md) · [Start Chapter 1 →](chapters/01-foundations.md)

# Architecture: A 5-Layer Extensible Agent-Native Commerce Platform

The course is organized around a 5-layer adapter architecture that plugs alongside an established merchant's existing storefront and ERP—decoupling fast-moving agent protocols from canonical commerce state and deterministic pricing guardrails.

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

## Components

| Component | Role | Notes |
| --- | --- | --- |
| Autonomous Buyer Agents | External buyer side | Procurement bots, AI apps, WebMCP |
| Edge & Agent Auth | Ingress | RFC 9421 Web Bot Auth, rate limits |
| Pluggable Protocol Adapters | Layer 2 — inbound protocol layer | UCP, ACP, MCP, A2A, Schema.org |
| Canonical Commerce Core | Layer 1 — canonical core | SKUs, specs, ATP stock, Saga, Outbox |
| Policy & Negotiation Engine | Layer 3 — policy & negotiation | Floor margins, MAP, tiers, A2CN |
| Settlement & Trust Layer | Layer 5 — settlement & trust | Stripe SPT, AP2, OAuth Net-30, x402 |
| Existing Storefront & ERP | Merchant's existing systems, reached via Layer 4 connectors | NetSuite, Odoo, Adobe/Shopify, EDI |

## Request and Data Flows

| From | To | Flow |
| --- | --- | --- |
| Autonomous Buyer Agents | Edge & Agent Auth | Signed requests |
| Edge & Agent Auth | Pluggable Protocol Adapters | Verified agent traffic |
| Pluggable Protocol Adapters | Canonical Commerce Core | Normalized ops |
| Canonical Commerce Core | Policy & Negotiation Engine | Quote / counteroffer |
| Canonical Commerce Core | Settlement & Trust Layer | Scoped token capture |
| Canonical Commerce Core | Existing Storefront & ERP | Sync projection & order write-back |

## The Five Layers

1. **Canonical Commerce Core (protocol-agnostic).** One normalized model for SKUs, structured specs, unit/case-pack rules, HS codes, multi-warehouse available-to-promise (ATP) stock, landed-cost math, and an order state machine, with Saga orchestration and a Transactional Outbox.
2. **Pluggable Protocol Adapters (buyer-agent facing).** Thin adapters behind the edge and agent-authentication layer that translate the core into UCP, ACP, MCP tools, A2A, Schema.org markup, or whatever standard emerges next.
3. **Policy & Autonomous Negotiation Engine.** Configurable rules per merchant or SKU (floor margins, MAP, volume tiers, aged-stock discounts, shipping SLAs) that let a seller agent quote, counter, and lock in deals with buyer bots within hard guardrails.
4. **Supply & Integration Connectors (merchant ERP/WMS facing).** Modular connectors into the merchant's existing systems (NetSuite, Odoo, Adobe Commerce/Shopify, EDI) that sync catalog and inventory projections into the core and write accepted orders back.
5. **Settlement & Trust Layer.** Pluggable payment rails (Stripe Shared Payment Tokens, AP2, OAuth-scoped Net-30 terms, x402) alongside cryptographic agent verification (RFC 9421 / Web Bot Auth) and machine-readable reliability signals.

## Design Principles

- **Separate the commerce brain from the edges.** Protocols on the front and merchant systems on the back are adapters; the canonical core stays stable as standards evolve.
- **Additive, not replatforming.** The platform sits beside an established merchant's existing storefront and ERP rather than replacing them.
- **Deterministic data over presentation.** Agents evaluate structured specs, live stock, guaranteed landed cost, and machine-readable policies.
- **Guardrails before autonomy.** Pricing and negotiation are rule-bound, with hard margin floors, MAP protection in public feeds, and escalation to humans where needed.
- **Verified agents, not blanket bot blocking.** Cryptographic agent identity, per-agent rate limits, and cart-lock caps replace blunt WAF blocking.
- **Distributed-systems hygiene.** Idempotency keys, Saga compensation, and signed webhook delivery keep agent retries and parallel checks safe.

## v1 Reference Interface Sketch (from Chapter 9)

```typescript
export interface CanonicalSKU {
  sku: string;
  gtin?: string;
  mpn?: string;
  hsCode: string;                 // 10-digit HTS / Schedule B for CA-US DDP
  countryOfOrigin: string;        // ISO-3166-1 alpha-2 (CUSMA eligibility)
  uomTiers: Array<{ unit: "each" | "box" | "case" | "pallet"; qtyPerUnit: number }>;
  specs: Record<string, string | number | boolean>;
  mapFloorCents?: number;
  costBasisCents: number;
}

export interface ProtocolAdapter {
  readonly protocol: "ucp" | "acp" | "mcp" | "a2a";
  getDiscoveryManifest(): Record<string, unknown>;
  createCheckout(input: unknown, idempotencyKey: string): Promise<unknown>;
  evaluateQuote?(input: unknown, agentIdentity: string): Promise<unknown>;
}
```

Related chapters: [Chapter 2 — Discovery & Commerce Protocols](chapters/02-discovery-commerce-protocols.md), [Chapter 4 — Canonical Commerce Core](chapters/04-canonical-commerce-core.md), [Chapter 6 — Autonomous Pricing & Negotiation](chapters/06-autonomous-pricing-negotiation.md), [Chapter 9 — Capstone](chapters/09-capstone.md).
