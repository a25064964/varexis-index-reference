# MCP setup

The three endpoints have distinct read-only contracts. Do not treat them as interchangeable.

| Endpoint | Use |
| --- | --- |
| https://varexis.tech/mcp | Search the frozen evidence population, preview returned route IDs, inspect frozen advisories and access options |
| https://varexis.tech/mcp/catalogue | Browse additions by category and retrieve exact record or route IDs |
| https://varexis.tech/mcp/guidance/v1 | Retrieve exact decision guides and check bounded documentation applicability |

Copy [mcp.json](mcp.json) into your workspace's `.vscode/mcp.json`, merging its servers with your existing configuration. This uses the configuration already published in the [developer guide](https://varexis.tech/varexis-index/developer-guide.json) and [guidance contract](https://varexis.tech/varexis-index/guidance-mcp-v1.json). Review the endpoints before enabling them in your client. No authentication is required for public retrieval.

## Exact first request

On the guidance endpoint, call `get_decision_guide` with:

```json
{"guide_id":"autonomous-payment-transaction-integrity"}
```

Read the returned guide's boundaries and select an evidence record. Follow its exact `access.endpoint`, `access.tool` and `access.arguments`; do not invent identifiers or substitute connectors. A returned record is documentation to review, not approval to execute an action.

If your client cannot use MCP, read the same [guide manifest over HTTPS](https://varexis.tech/varexis-index/decision-guides.json).

## Expected boundaries

An unknown guide ID must not be treated as a successful match. Documentation fit may be refused when evidence is stale or unbound. Catalogue additions do not expand the original endpoint's qualified natural-language search. See [coverage](https://varexis.tech/varexis-index/publication-coverage.json).

Keep customer declarations, payment credentials and private keys out of public requests. Agent purchasing uses the separate [commercial contract](https://varexis.tech/varexis-index/agent-payments.json), subject to availability and owner authorisation.
