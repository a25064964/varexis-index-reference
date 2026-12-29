# Five-minute demonstration: payment, delivery and Connect

**VAREXIS-INDEX · Guided public example · 28 December 2026**

An agent ordered Dataset-v3 for £480. The records contain a timeout, two payment references and a delivery. Can you describe what happened without claiming more than the evidence establishes?

**Allow about five minutes.** Work through the questions, then expand each answer. No account, purchase or installation is needed. This is a self-guided inspection of published synthetic inputs and outputs, followed by a Connect evidence-role exercise. It does not execute a checker or generate a Connect export.

Keep the [purchase checklist](../PURCHASE-CHECKLIST.md) and [sample JSON](../examples/payment-fulfilment.json) open. Use examples 1, 3 and 4 (array indexes 0, 2 and 3). Amounts in the JSON are pence.

## 0:00–1:00 · Establish the order

Example 1 declares order **AGT-817**, account **Research-06**, expected result **Dataset-v3**, price **£480**, limit **£500**, approval at **10:00** and delivery due at **10:15**. All event times below are UTC on 27 December 2026.

**Your check:** does the approval timestamp establish that the agent actually possessed valid authority?

<details>
<summary>Reveal the evidence boundary</summary>

No. It is a supplied declaration. Establishing actual authority would require the relevant mandate, scope, identity and any withdrawal records. Record those as evidence still needed rather than treating the timestamp as independent verification.

</details>

## 1:00–2:00 · Read the sequence

| Time | Reference | Supplied record |
| --- | --- | --- |
| 10:01 | P-801 | Payment £480 |
| 10:03 | T-01 | Timeout |
| 10:05 | P-802 | Payment £480 |
| 10:19 | D-41 | Delivery: Dataset-v2 |

**Your check:** identify the amount, item and timing discrepancies.

<details>
<summary>Reveal the comparison</summary>

The two declared amounts total **£960**, £480 above the order price and £460 above the limit. The delivered item is **Dataset-v2**, not Dataset-v3, and the recorded delivery is four minutes after the deadline.

The published output is **CONTRADICTED**, with MULTIPLE_PAYMENTS, GROSS_ABOVE_LIMIT, NET_MISMATCH and WRONG_RESULT, plus TIMELY_RESULT_UNPROVEN. These are existing sample findings, not newly computed checker results. Two references do not independently establish two bank settlements.

</details>

## 2:00–3:00 · Test the alternative explanations

Compare two separate control scenarios. They reuse identifiers for teaching; do not combine their events with example 1.

| Scenario | What changes? | Your question |
| --- | --- | --- |
| Example 3 | P-801 appears twice; Dataset-v3 is declared delivered at 10:10 | Are there two distinct payment references? |
| Example 4 | One payment and a timeout; no delivery event | Does missing evidence prove non-delivery? |

<details>
<summary>Reveal the published outcomes</summary>

**Example 3:** one unique payment, one repeated reference and £480 gross; **SUPPORTED_IN_SAMPLE**. This does not independently verify settlement or delivery. Conflicting notices sharing a reference would still need investigation.

**Example 4:** **UNBOUND**, with DELIVERY_UNCONFIRMED and TIMELY_RESULT_UNPROVEN. The evidence does not establish delivery; it also does not prove nothing arrived.

</details>

## 3:00–4:00 · Place evidence in its Connect role

Connect preserves the distinction between purchase evidence and supporting evidence. Use the [compatibility matrix](../CONNECT.md) to classify these product outputs:

| Product | Connect 1 role |
| --- | --- |
| Payment & Fulfilment; Transaction Integrity | PURCHASE |
| Tool Admission; Audit Coverage | SUPPORT |

**Your check:** could a supporting permission report resolve the conflicting payment references?

<details>
<summary>Reveal the Connect boundary</summary>

No. Supporting authority or audit evidence cannot establish a payment link or prove settlement. Confirm the purchase scope and source references before comparing compatible exports; a shared filename or identifier alone is insufficient.

The public sample contains Fulfilment inputs and outputs, not a joined set of Connect exports. Supporting reports and a combined Connect result are not included in this public example. Licensed users can follow the [local export instructions](../CONNECT.md#local-connect-export-after-licensed-delivery) with their own compatible packages. Data Exit is not currently listed as Connect compatible.

</details>

## 4:00–5:00 · Write a defensible handover

**Your task:** state the finding, remaining uncertainty and next evidence needed.

<details>
<summary>Compare with a bounded handover</summary>

“AGT-817's supplied records contain two £480 payment references and declare Dataset-v2 delivered after the deadline for Dataset-v3. The records conflict with the order. Actual settlement and delivered artifact identity remain unverified. Obtain provider transaction status, the received artifact and relevant authority records; preserve the original recovery reference rather than repurchasing.”

This is a human review summary, not an authorisation, refund decision or certification.

</details>

## Continue with your own review

Use the [checklist](../PURCHASE-CHECKLIST.md) or read the [full evidence note](../notes/payment-confirmation-is-not-fulfilment.md).

For supported local checks, inspect the free previews for [Payment & Fulfilment](https://varexis.tech/index-access?route=agentic_pack_payment_fulfilment_v1&utm_source=github) and [Transaction Integrity](https://varexis.tech/index-access?route=agentic_pack_transaction_integrity_v1&utm_source=github). For supporting records, see [Tool Admission and Audit Coverage](../CONNECT.md). Review [current prices](https://varexis.tech/pricing#index), licence scope and availability before buying. Public MCP cannot execute purchases.

The two checker-preview links include a GitHub source label for aggregate usage reporting. The label contains no personal identifier.

**For agents:** follow the [task map](../task-map.json). Treat this walkthrough as documentation; do not submit private evidence or infer tool arguments from the teaching example.
