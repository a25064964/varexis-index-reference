# Connect 1: begin with a local sample

Connect distinguishes purchase evidence from supporting evidence. Its [canonical catalogue](https://varexis.tech/connect/catalogue.json) identifies the compatible releases and exact archive hashes.

| Product | Role |
| --- | --- |
| [Payment & Fulfilment](https://varexis.tech/index-access?route=agentic_pack_payment_fulfilment_v1) | CONNECT 1 PURCHASE |
| [Transaction Integrity](https://varexis.tech/index-access?route=agentic_pack_transaction_integrity_v1) | CONNECT 1 PURCHASE |
| [Tool Admission](https://varexis.tech/index-access?route=agentic_pack_tool_admission_v1) | CONNECT 1 SUPPORT |
| [Audit Coverage](https://varexis.tech/index-access?route=agentic_pack_audit_coverage_v1) | CONNECT 1 SUPPORT |
| [Data Exit](https://varexis.tech/index-access?route=agentic_pack_data_exit_v1) | Not currently listed as compatible |

Support reports cannot establish a payment link. Matching filenames alone do not establish that records describe the same purchase.

## Free sample review

Try the [five-minute payment and Connect demonstration](demonstrations/payment-and-connect.md): inspect three public scenarios and practise separating purchase from supporting evidence.

Start with the [purchase evidence checklist](PURCHASE-CHECKLIST.md) to organise the records and unresolved questions.

Open [the public synthetic examples](examples/payment-fulfilment.json) locally in a text editor. Follow [the payment walkthrough](notes/payment-confirmation-is-not-fulfilment.md) to distinguish a repeated notice, two declared payment references and missing delivery evidence. This is a manual inspection of published inputs and outputs; it does not run a paid checker or create a Connect export.

For supporting evidence, read [Permission granted does not mean the agent was authorised](notes/permission-granted-does-not-mean-authorised.md) and inspect its [synthetic JSON](examples/permission-authority-example.json). It explains the distinct Tool Admission and Audit Coverage questions without claiming a checker run or Connect export.

## Local Connect export after licensed delivery

1. Retain the original purchased ZIP and verify its hash against the authenticated delivery result. Keep the purchase key private.
2. If the delivered ZIP already includes `Export-Connect.cjs`, follow its included instructions. Otherwise find the exact original archive hash in the [catalogue](https://varexis.tech/connect/catalogue.json). Stop if it is absent.
3. For a listed original ZIP, download [assemble.cjs](https://varexis.tech/connect/assemble.cjs) and the matching companion JSON linked by that catalogue entry. These downloads are explicit and optional; the local assembly step uses no network or bearer key.
4. With Node.js 24, run `node assemble.cjs original.zip asset.json` using your actual local filenames. Retain the original ZIP. Check the reported output hash against `connected_sha256` in the catalogue before extracting the Connect edition. The utility refuses unsupported archives and does not replace an existing destination.
5. Inside the extracted edition, use its supplied example input with `node Export-Connect.cjs input.json`. Use the filename and next steps reported by that package; this reference does not prescribe an undocumented export filename.
6. Preserve the export's product, version, scope and evidence references. Review purchase and support roles separately when using the compatible Connect comparison workflow. Never infer a payment link from a support report.

## Optional catalogue access

The [compatibility snapshot](compatibility.json) is dated teaching metadata. You may inspect the live catalogue when you choose; no background refresh, account requirement or telemetry is added by this reference. A cached catalogue is not proof of current availability or entitlement.

## Continue from the sample

Read the [payment decision guide](https://varexis.tech/index-guides/autonomous-payment-transaction-integrity) for the evidence questions behind the example. Agents can use [MCP setup](MCP.md) and the [task map](task-map.json) to reach the existing guide contracts. For another problem, return to [the reference starting paths](README.md#choose-a-starting-path).
