# VAREXIS-INDEX reference

[Five-minute demonstration](demonstrations/payment-and-connect.md) · [Purchase evidence checklist](PURCHASE-CHECKLIST.md) · [Payment example](notes/payment-confirmation-is-not-fulfilment.md) · [Authority example](notes/permission-granted-does-not-mean-authorised.md) · [Connect your agent](MCP.md) · [Choose a checker](#choose-a-local-checker) · [What changed](CHANGELOG.md)

Source-linked evidence for IT teams and authorised agents. Start with free published evidence; inspect scope and limitations before selecting a separately licensed local checker.

## Choose a starting path

**IT teams:** [start the five-minute demonstration](demonstrations/payment-and-connect.md), use the [one-page purchase checklist](PURCHASE-CHECKLIST.md), [inspect a free worked example](notes/payment-confirmation-is-not-fulfilment.md), compare it with the [published sample](examples/payment-fulfilment.json), then read [Connect compatibility](CONNECT.md). No purchase is required for this manual inspection.

**Agents:** read the [task map](task-map.json), select the relevant existing guide, and follow [MCP setup](MCP.md). Obtain exact tool arguments from the linked canonical guide manifest; do not infer them from a page URL or substitute endpoints.

**Already have a compatible checker?** Follow the [licensed delivery and local export steps](CONNECT.md#local-connect-export-after-licensed-delivery).

## Start with a problem

| Problem | Existing guide |
| --- | --- |
| Does the requested tool action fit the declared authority? | [Agent authority and tool trust](https://varexis.tech/index-guides/agent-authority-tool-trust) |
| Do payment and delivery records describe the same purchase? | [Autonomous payment and transaction integrity](https://varexis.tech/index-guides/autonomous-payment-transaction-integrity) |
| What evidence is missing from a deletion or exit claim? | [Data exit and audit evidence](https://varexis.tech/index-guides/data-exit-audit-evidence) |
| Can a workflow outcome be reconstructed after retries? | [Workflow completion and recovery](https://varexis.tech/index-guides/workflow-completion-recovery) |
| Can a received artifact be accepted on the supplied evidence? | [Software artifact acceptance](https://varexis.tech/index-guides/software-artifact-acceptance) |

[All decision guides and exact MCP arguments](https://varexis.tech/varexis-index/decision-guides.json).

Read [Permission granted does not mean the agent was authorised](notes/permission-granted-does-not-mean-authorised.md): compare a fictional task mandate, proposed destination and incomplete audit event. [Synthetic authority example (JSON)](examples/permission-authority-example.json).

## Use the reference

- [MCP setup and endpoint boundaries](MCP.md)
- [Connect compatibility and local walkthrough](CONNECT.md)
- [Payment confirmation is not fulfilment](notes/payment-confirmation-is-not-fulfilment.md)
- [Permission granted does not mean the agent was authorised](notes/permission-granted-does-not-mean-authorised.md)
- [Synthetic payment sample](examples/payment-fulfilment.json)
- [Synthetic authority sample](examples/permission-authority-example.json)
- [Version history](CHANGELOG.md)
- [Security reporting](SECURITY.md)

The examples are synthetic public teaching material. They do not establish actual settlement, live permissions, deletion, certification or authority to act. Licensed checkers assess supported supplied declarations; they do not enforce runtime decisions.

## Choose a local checker

Use the free preview to compare the supported inputs, example findings and licence before purchasing. Each checker works independently; Connect adds comparison across compatible outputs.

| Your review question | Local checker | Connect 1 | Next step |
| --- | --- | --- | --- |
| Do the order, payments, refunds and delivered result agree? | Payment & Fulfilment | PURCHASE | [Preview and buy](https://varexis.tech/index-access?route=agentic_pack_payment_fulfilment_v1) |
| Do transaction and retry records contain conflicting references or outcomes? | Transaction Integrity | PURCHASE | [Preview and buy](https://varexis.tech/index-access?route=agentic_pack_transaction_integrity_v1) |
| Does a proposed tool action fit the supplied permission and authority records? | Tool Admission | SUPPORT | [Preview and buy](https://varexis.tech/index-access?route=agentic_pack_tool_admission_v1) |
| Are the records sufficient to reconstruct the declared agent action? | Audit Coverage | SUPPORT | [Preview and buy](https://varexis.tech/index-access?route=agentic_pack_audit_coverage_v1) |
| Do the supplied export, retention and deletion declarations agree? | Data Exit | Not listed | [Preview and buy](https://varexis.tech/index-access?route=agentic_pack_data_exit_v1) |

[Current prices](https://varexis.tech/pricing#index) · [All packs and previews](https://varexis.tech/index-packs) · [Machine-readable product routes](products.json). Prices are maintained on VAREXIS, so this reference does not introduce a competing price list.

## Commercial access

[Products and previews](https://varexis.tech/index-packs) · [Canonical prices](https://varexis.tech/varexis-tech-pricing.json) · [Machine definition](https://varexis.tech/machine) · [Availability](https://varexis.tech/api/index/capabilities) · [Purchase and recovery](https://varexis.tech/index-access).

Prices and availability are intentionally linked to their authoritative sources instead of maintained as another price list. Obtain the owner's spending authority and inspect the final tax-inclusive quote before purchase. Public MCP tools do not purchase products. Never send private purchase keys to MCP or publish them in issues.

This reference contains documentation, client configuration and already-public examples. It does not grant a licence to proprietary checkers, their rules, private fixtures or paid operational schemas. Public source material retains its existing terms; see [site terms](https://varexis.tech/terms).

## Keep this reference useful

Bookmark the [decision guides](https://varexis.tech/varexis-index/decision-guides.json), check the [live Connect catalogue](https://varexis.tech/connect/catalogue.json) before combining releases, and read the [changelog](CHANGELOG.md) when revisiting. Saved samples are dated teaching snapshots, not continuously refreshed evidence.

Report a broken reference or suggest a public example through [repository issues](https://github.com/a25064964/varexis-index-reference/issues). For private evidence, billing or licensing, use [VAREXIS Contact](https://varexis.tech/contact). Read [contribution and publication guidance](CONTRIBUTING.md) before sharing material.
