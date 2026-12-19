[← Previous: Ch. 8 Industry Economics & GTM](08-industry-economics-gtm.md) · [Syllabus](../README.md) · Next →

# Chapter 9: Capstone — Designing & Scoping Your v1 Extensible Platform

**Week 4 · Days 6–7** · Estimated time: 6–8 hrs · 4 required / 5 total readings

---

## 1. Learning Objectives

- Synthesize Chapters 1–8 into a production-grade v1 Architecture Decision Record (ADR) and system blueprint.
- Scope a tight, shippable MVP that proves the full loop (discovery -> guarded quote -> tokenized checkout -> ERP order sync) for one pilot customer without over-engineering.
- Define explicit extension points so adding a second protocol adapter (ACP/MCP), a second ERP connector, or cross-border DDP math requires zero core rewrites.
- Establish a 30/60/90-day engineering and customer-pilot execution plan.

## 2. Conceptual Frame

The biggest trap when building a generic, extensible platform is trying to build every protocol adapter, every ERP connector, and full multi-round AI bargaining on day one. A disciplined v1 proves extensibility by establishing clean interface boundaries first, then shipping one rock-solid vertical slice: Canonical Commerce Core + 1 inbound UCP/MCP adapter + 1 payment rail (Stripe SPT) + 1 ERP/storefront sync connector (e.g., NetSuite, Odoo, or Shopify Plus) + deterministic floor-price/tier guardrails + automated conformance tests.

Use this capstone to turn your crash course into a real technical and commercial asset you can put in front of both engineers and prospective pilot customers. By grounding your v1 blueprint in one concrete pilot archetype (Case A, B, or C) while keeping every boundary strictly adapter-driven, you walk away with an executable build spec and a credible pilot proposal.

## 3. Key Terms & Standards

`Architecture Decision Record (ADR)` · `Thin Vertical Slice MVP` · `Adapter Contract Boundary` · `Pilot Design Partner` · `Conformance-Driven Development` · `30/60/90-Day Build Roadmap`

## 4. Required Primary Sources (4)

_Verified primary specifications, engineering docs, regulations, and industry benchmarks._

1. **[Universal Commerce Protocol — Official Schemas & OpenAPI](https://github.com/Universal-Commerce-Protocol/ucp)** — Spec · GitHub (Universal-Commerce-Protocol/ucp)  
   Pull the authoritative JSON Schemas and OpenAPI specs to generate typed adapter stubs for your v1 capstone.
2. **[Agentic Commerce Protocol — Official OpenAPI & JSON Schemas](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol)** — Spec · GitHub (agentic-commerce-protocol)  
   Compare ACP's checkout session and webhook schemas directly against UCP to validate your protocol-agnostic canonical data model.
3. **[Universal Commerce Protocol — Reference Server Samples](https://github.com/Universal-Commerce-Protocol/samples)** — Docs · GitHub (Universal-Commerce-Protocol/samples)  
   Inspect working reference server implementations to verify manifest routes, signing headers, and checkout state transitions.
4. **[Accept One-Time Payments from Agents](https://docs.stripe.com/agentic-commerce/sellers/one-time-payments)** — Docs · Stripe Documentation  
   Follow the end-to-end seller integration flow for validating and capturing Shared Payment Tokens in your v1 checkout adapter.

### Deep-Dive / Optional Sources (1)

1. **[How x402 Works — Developer Architecture](https://docs.cdp.coinbase.com/x402/how-it-works)** — Docs · Coinbase Developer Platform  
   Evaluate adding an optional x402 settlement adapter for autonomous API-to-API micro-orders or paid spec/quote endpoints.

## 5. Self-Check Questions

1. Which three components belong strictly in v1 (must-have for a paying pilot), and which three components should be explicitly deferred to v2 behind clean interfaces?
2. How will you prove to a pilot customer in Week 1 that your platform will not disrupt their live storefront, oversell inventory, or violate MAP pricing?
3. If a new commerce protocol emerges in 2027, which exact files/modules in your v1 architecture should change—and which must remain untouched?
4. What single end-to-end metric defines a successful 60-day pilot with your first customer?

## 6. Applied Mini-Lab: Author the Complete v1 Platform Blueprint & Pilot Proposal

_Grounded in Your chosen beachhead vertical (Case A, B, or C)._

1. **Finalize the 5-layer ADR** — Document your database schema (PostgreSQL + Outbox), TypeScript adapter interfaces (UCP + MCP), Stripe SPT handler, ERP sync strategy, and Cloudflare Web Bot Auth edge setup.
2. **Run the UCP reference server** — Clone Universal-Commerce-Protocol/samples and Universal-Commerce-Protocol/conformance locally; pass the conformance suite against a mocked 10-SKU catalog from your target vertical.
3. **Write the 2-page Design Partner Proposal** — Combine your Chapter 8 outside-in teardown with a 6-week read-only-to-live pilot plan (Week 1–2: catalog/spec projection; Week 3–4: sandbox UCP/MCP + guardrails; Week 5–6: live tokenized pilot orders).

## v1 Reference Interface Sketch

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

---

[← Previous: Ch. 8 Industry Economics & GTM](08-industry-economics-gtm.md) · [Syllabus](../README.md) · Next →
