# Agent purchase evidence checklist

**VAREXIS-INDEX · v1.0 · 28 December 2026**

Use this checklist before an agent purchase and when reviewing its outcome. Keep a private working copy. For each item, record **confirmed / missing / conflicting / not applicable**, an evidence reference and any follow-up owner. A tick alone is not evidence.

**Review record:** order/reference ___ · reviewer ___ · reviewed at (UTC) ___

## Seven checks

- [ ] **Authority.** Identify who authorised the agent, the permitted seller and product, spending limit, currency and validity period. Check the exact tax-inclusive quote and whether authority was changed or withdrawn before the action.
- [ ] **Expected result.** Record the agreed item, version or plan, licence scope, recipient and delivery deadline. Keep the accepted quote or order so the delivered result has something specific to be compared with.
- [ ] **Payment identity.** Link order and provider references, amounts, currency and timestamps. Separate attempted, pending, confirmed and refunded events. Two notices may describe one payment; two references alone do not prove two settlements.
- [ ] **Retries and uncertainty.** Preserve the original request, idempotency reference where supported, and timeout/retry sequence. Check provider status and the original recovery route before retrying. Do not buy again merely to recover an uncertain purchase.
- [ ] **Delivery.** Match the received item and recipient to the order; check version, timing and an authoritative hash where supplied. A payment confirmation does not establish correct delivery. Missing delivery evidence does not prove nothing arrived.
- [ ] **Refunds and reconciliation.** Link each refund to its payment; distinguish requested from confirmed refunds. Compare gross, refunded and net amounts with the order. A refund does not by itself resolve an incorrect or missing delivery.
- [ ] **Evidence and recovery.** Retain dated source records, unresolved conflicts and the original recovery reference securely. Record what the evidence supports and what remains unknown. Keep credentials and purchase keys out of public issues and MCP requests.

**Review outcome:** supported by supplied records / unresolved / conflicting. Record the reason and next action. Escalate missing authority or conflicting records to the responsible owner; this checklist grants no purchasing or execution authority.

## Try it without buying

Follow the [five-minute demonstration](demonstrations/payment-and-connect.md) with questions and revealable answers.

In [the worked payment example](notes/payment-confirmation-is-not-fulfilment.md), order AGT-817 has two declared £480 payment references and the wrong dataset delivered after its deadline. Compare it with the repeated-notice and missing-delivery controls in the [synthetic JSON](examples/payment-fulfilment.json). Inspect the supplied outputs locally; this exercise does not run a checker.

## When a local checker helps

[Payment & Fulfilment](https://varexis.tech/index-access?route=agentic_pack_payment_fulfilment_v1) compares order, payment, refund and delivery declarations. [Transaction Integrity](https://varexis.tech/index-access?route=agentic_pack_transaction_integrity_v1) examines supported transaction and retry records. Both have **Connect 1 PURCHASE** roles.

[Tool Admission](https://varexis.tech/index-access?route=agentic_pack_tool_admission_v1) and [Audit Coverage](https://varexis.tech/index-access?route=agentic_pack_audit_coverage_v1) provide **SUPPORT** evidence. Support evidence cannot establish a payment link. Review [Connect compatibility](CONNECT.md), each product's free preview and [current prices](https://varexis.tech/pricing#index) before purchase.

**Scope:** a free evidence-review aid, not certification, independent settlement verification or runtime enforcement. Licensed checkers assess supported supplied declarations; independent source checks remain necessary.
