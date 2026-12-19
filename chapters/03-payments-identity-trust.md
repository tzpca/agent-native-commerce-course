[← Previous: Ch. 2 Discovery & Commerce Protocols](02-discovery-commerce-protocols.md) · [Syllabus](../README.md) · [Next: Ch. 4 Canonical Commerce Core →](04-canonical-commerce-core.md)

# Chapter 3: Agentic Payments, Identity, Delegation & Trust

**Week 2 · Days 1–3** · Estimated time: 5–6 hrs · 4 required / 8 total readings

---

## 1. Learning Objectives

- Explain how scoped payment delegation (Stripe Shared Payment Tokens and Google AP2 Mandates) eliminates raw card handling by agents while preserving chargeback evidence.
- Compare card-tokenized rails (SPT/AP2), B2B OAuth-scoped net-terms/PO accounts, and stateless HTTP 402 (x402) settlement.
- Implement cryptographic request authentication and key rotation using RFC 9421 (HTTP Message Signatures) and RFC 7517 (JWK/JWKS).
- Design a machine-readable merchant reliability and SLA profile that reduces buyer-agent counterparty risk.

## 2. Conceptual Frame

Autonomous commerce breaks traditional human-present payment assumptions: there is no browser session for 3DS popups, no human visually confirming a cart screen, and high fraud risk if an agent holds an unscoped corporate card. Modern agentic payment rails solve this through cryptographic delegation. Stripe's Shared Payment Tokens (SPT) bind a credential to a single seller, maximum amount, currency, and short TTL. Google's AP2 separates human intent from execution via signed Intent Mandates and Cart Mandates, creating non-repudiable proof for issuer dispute resolution.

For established B2B sellers (Cases A and C), card rails are only half the story: repeat corporate buyers transact on OAuth 2.1-delegated net-30 credit accounts with per-agent spend limits and PO-number enforcement, while emerging machine-to-machine workflows test HTTP x402 for instant programmatic settlement. Across every rail, RFC 9421 HTTP Message Signatures paired with JWK keysets replace fragile static API keys and prove exactly which agent acted under whose authority.

## 3. Key Terms & Standards

`Stripe Shared Payment Token (SPT)` · `AP2 Intent & Cart Mandates` · `HTTP 402 / x402 v2` · `OAuth 2.1 & PKCE` · `RFC 9421 HTTP Message Signatures` · `RFC 7517 JWK / JWKS` · `Merchant Reliability SLA`

## 4. Required Primary Sources (4)

_Verified primary specifications, engineering docs, regulations, and industry benchmarks._

1. **[Shared Payment Tokens (SPT) Concepts](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens)** — Docs · Stripe Documentation  
   Master how SPTs bind a buyer's payment credential to a specific seller, max amount, currency, and expiry so agents never touch raw PANs.
2. **[Agent Payments Protocol (AP2) Specification](https://ap2-protocol.org/ap2/specification/)** — Spec · ap2-protocol.org  
   Study the role split between Shopping Agent, Merchant Endpoint, Credentials Provider, and Payment Processor in verifiable agent transactions.
3. **[x402 Protocol Specification v2 (HTTP 402 Payments)](https://github.com/coinbase/x402/blob/main/specs/x402-specification-v2.md)** — Spec · Coinbase / x402  
   Understand stateless machine-to-machine payment negotiation over HTTP 402 Payment Required headers for metered APIs and instant settlement.
4. **[The OAuth 2.1 Authorization Framework (IETF Draft)](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)** — Spec · IETF Datatracker  
   Review PKCE, sender-constrained tokens, and narrow scope delegation patterns required for B2B account-linked buying agents.

### Deep-Dive / Optional Sources (4)

1. **[AP2 Payment Mandate Specification](https://ap2-protocol.org/ap2/payment_mandate/)** — Spec · ap2-protocol.org  
   Inspect the cryptographic Intent Mandate and Cart Mandate structures that prove human-present vs. human-absent authorization for dispute defense.
2. **[RFC 9421: HTTP Message Signatures](https://www.rfc-editor.org/info/rfc9421)** — Spec · IETF RFC Editor  
   Learn how request headers and bodies are cryptographically signed end-to-end—the foundation for verifying agent identity and non-repudiation.
3. **[RFC 7517: JSON Web Key (JWK)](https://www.rfc-editor.org/info/rfc7517)** — Spec · IETF RFC Editor  
   Review key rotation, kid headers, and JWKS publication used by UCP, AP2, and OAuth servers to verify signatures without shared secrets.
4. **[How Will My Agent Pay for Things? (Agent Payments Stack)](https://a16z.com/newsletter/agent-payments-stack/)** — Industry Report · Andreessen Horowitz (a16z)  
   Compare card-network tokenization, virtual cards, ACH/net-terms, and stablecoin rails against chargeback liability in autonomous purchasing.

## 5. Self-Check Questions

1. How does an AP2 Cart Mandate protect an established merchant (Case C) during a friendly-fraud chargeback where a buyer claims their AI agent bought the wrong server rack?
2. What exact parameters must a merchant validate before accepting a Stripe Shared Payment Token, and why must those checks happen server-side against the canonical order?
3. In what B2B or high-frequency API scenario does x402 outperform card tokenization, and where do card/net-terms rails still win?
4. How do RFC 9421 signatures and JWKS rotation work together to prevent replay attacks without sharing symmetric secrets with every buyer agent?

## 6. Applied Mini-Lab: Design a Multi-Rail Payment & Delegation Sequence

_Grounded in Case C (IT Hardware VAR with Corporate & Guest Buyers)._

1. **Map two buyer flows** — Trace sequence diagrams for (1) a first-time buyer agent paying via Stripe SPT / AP2 Cart Mandate and (2) an existing enterprise account agent paying via OAuth 2.1 + Net-30 credit limit.
2. **Define verification middleware** — Specify the exact RFC 9421 signature headers, timestamp skew window, JWKS cache policy, and idempotency checks enforced before order creation.
3. **Specify audit evidence** — Define the immutable JSON audit record persisted per transaction to survive card-network disputes and B2B invoice audits.

---

[← Previous: Ch. 2 Discovery & Commerce Protocols](02-discovery-commerce-protocols.md) · [Syllabus](../README.md) · [Next: Ch. 4 Canonical Commerce Core →](04-canonical-commerce-core.md)
