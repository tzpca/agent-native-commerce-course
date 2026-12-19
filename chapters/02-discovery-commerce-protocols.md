[← Previous: Ch. 1 Post-Storefront Foundations](01-foundations.md) · [Syllabus](../README.md) · [Next: Ch. 3 Payments, Identity & Trust →](03-payments-identity-trust.md)

# Chapter 2: Agentic Commerce & Discovery Protocols (UCP, ACP, MCP, A2A)

**Week 1 · Days 4–7** · Estimated time: 6–7 hrs · 4 required / 8 total readings

---

## 1. Learning Objectives

- Compare the exact architectural roles and boundaries of UCP, ACP, MCP, and A2A rather than treating them as competing duplicates.
- Design a compliant /.well-known/ucp capability manifest and map how capability negotiation decouples checkout from payment handlers.
- Determine when to expose commerce operations as synchronous REST/MCP tools versus asynchronous A2A tasks.
- Structure SKU identifiers (GTIN, MPN, GS1 Digital Link) and Schema.org JSON-LD so catalogs are unambiguously resolved across all agent ecosystems.

## 2. Conceptual Frame

Late-2026 agentic commerce does not run on a single monolithic protocol; it runs on a layered stack. UCP (Universal Commerce Protocol) and ACP (Agentic Commerce Protocol) define commerce-domain semantics—discovery manifests, checkout sessions, fulfillment options, and payment handoff. MCP (Model Context Protocol, 2026-07-28 spec) provides the standardized JSON-RPC tool-invocation transport through which an LLM host queries live inventory or fitment engines, while A2A (Agent2Agent) coordinates asynchronous, multi-turn agent workflows such as complex B2B RFQs or custom freight quotes.

A common misconception is that publishing /.well-known/ucp automatically grants native placement inside every consumer AI app. While capability discovery is open and automatic, consumer platforms still gate native Buy surfaces behind merchant verification (such as Google Merchant Center) to prevent fraud and stale inventory. Designing your platform with pluggable protocol adapters plus clean Schema.org / GS1 Digital Link canonical product URLs covers gated AI surfaces, open MCP/A2A enterprise procurement agents, and browser-based WebMCP agents from one backend.

## 3. Key Terms & Standards

`/.well-known/ucp` · `UCP Capability & Extensions` · `ACP Checkout Session` · `MCP JSON-RPC 2.0` · `A2A Agent Card & Task Lifecycle` · `Schema.org Product / Offer` · `GS1 Digital Link (GTIN)`

## 4. Required Primary Sources (4)

_Verified primary specifications, engineering docs, regulations, and industry benchmarks._

1. **[Universal Commerce Protocol (UCP) Specification Overview](https://ucp.dev/specification/overview/)** — Spec · ucp.dev  
   Learn the /.well-known/ucp manifest structure, capability versioning, extension namespaces, and the separation of checkout from payment handlers.
2. **[Agentic Commerce Protocol (ACP) Architecture](https://www.agenticcommerce.dev/docs/concepts/architecture)** — Spec · agenticcommerce.dev  
   Map the interaction boundaries between buyer agent, merchant checkout endpoints, and payment service providers while preserving merchant-of-record control.
3. **[Model Context Protocol (MCP) Specification (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/basic)** — Spec · modelcontextprotocol.io  
   Focus on JSON-RPC 2.0 lifecycle, tool schemas, resource URIs, and authorization mechanics when exposing a commerce core as an MCP server.
4. **[Agent2Agent (A2A) Protocol Specification](https://github.com/a2aproject/A2A/blob/main/docs/specification.md)** — Spec · Linux Foundation / a2aproject  
   Study Agent Cards, asynchronous task lifecycles, and artifact exchange for long-running B2B quotes and multi-turn supplier interactions.

### Deep-Dive / Optional Sources (4)

1. **[Google Universal Commerce Protocol (UCP) Merchant Guide](https://developers.google.com/merchant/ucp/guides/overview)** — Docs · Google for Developers  
   Contrast open protocol discovery with Google's production merchant verification and Merchant Center trust gating.
2. **[Schema.org Product & Offer Vocabulary](https://schema.org/Product)** — Spec · Schema.org  
   Identify the canonical structured fields (gtin, mpn, offers, hasMeasurement, additionalProperty) that prevent spec ambiguity for buyer agents.
3. **[Schema.org MerchantReturnPolicy](https://schema.org/MerchantReturnPolicy)** — Spec · Schema.org  
   Learn how to encode restocking fees, return windows, and freight-return liability in machine-readable JSON-LD.
4. **[GS1 Digital Link Standard](https://ref.gs1.org/standards/digital-link/)** — Spec · GS1  
   Understand how globally unique GTIN/lot/serial URI syntax resolves physical industrial and retail SKUs directly to structured data endpoints.

## 5. Self-Check Questions

1. How does UCP's capability-and-extension model allow a merchant to add B2B quote negotiation or fitment validation without breaking base checkout clients?
2. When an industrial buyer agent requests a 50-pallet custom freight quote from Case A, why is A2A's asynchronous task lifecycle a better fit than a synchronous MCP tool call?
3. What is the practical difference between automatic protocol discovery (/.well-known/ucp) and platform-level merchant trust gating?
4. Why do GTIN/MPN and GS1 Digital Link URIs matter when two competing distributors sell the exact same industrial valve or brake rotor?

## 6. Applied Mini-Lab: Draft a Dual-Protocol Discovery Manifest & MCP Tool Contract

_Grounded in Case B (Automotive Aftermarket Parts Retailer)._

1. **Write /.well-known/ucp JSON** — Author a valid UCP discovery manifest declaring checkout capability, supported payment handlers, and a custom fitment-verification extension namespace.
2. **Define 3 MCP tools** — Write JSON Schemas for verify_vehicle_fitment(vin_or_ymme, sku), quote_landed_cost(sku, qty, postal_code), and create_checkout_session.
3. **Map Schema.org + GS1 fallback** — Emit a matching JSON-LD Product + Offer + MerchantReturnPolicy payload anchored to a GS1 Digital Link URI so non-UCP agents resolve identical facts.

---

[← Previous: Ch. 1 Post-Storefront Foundations](01-foundations.md) · [Syllabus](../README.md) · [Next: Ch. 3 Payments, Identity & Trust →](03-payments-identity-trust.md)
