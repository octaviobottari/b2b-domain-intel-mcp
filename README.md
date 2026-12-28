# B2B Domain & Lead Intelligence MCP Server

[![AgentGrid B2B Domain Intel MCP connector](https://glama.ai/mcp/connectors/io.github.octaviobottari/b2b-domain-intel-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.octaviobottari/b2b-domain-intel-mcp)

Hosted, zero-browser, read-only **Model Context Protocol (MCP)** server for business email verification (MX + typo detection), DNS/SPF/DKIM/DMARC/BIMI/TLS audits, official RDAP domain age, website tech-stack detection, and unified B2B lead enrichment.

- **Apify Store Listing:** [https://apify.com/agentgrid/b2b-domain-intel-mcp](https://apify.com/agentgrid/b2b-domain-intel-mcp)
- **MCPize Marketplace:** [https://mcpize.com/mcp/b2b-domain-intel-mcp](https://mcpize.com/mcp/b2b-domain-intel-mcp)
- **Hosted Endpoint:** `https://agentgrid--b2b-domain-intel-mcp.apify.actor/mcp`
- **Free n8n Workflow Included:** [`n8n-template.json`](./n8n-template.json)

---

## Connect in 30 Seconds

### Claude Desktop / Cursor (`mcp.json`)
```json
{
  "mcpServers": {
    "b2b-domain-intel": {
      "url": "https://agentgrid--b2b-domain-intel-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### n8n / HTTP (`POST /mcp`)
Import [`n8n-template.json`](./n8n-template.json) or call the endpoint directly:
```bash
curl -X POST "https://agentgrid--b2b-domain-intel-mcp.apify.actor/mcp" \
  -H "Authorization: Bearer <YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"enrich_b2b_lead","arguments":{"domainOrEmail":"apify.com"}}}'
```

---

## Available MCP Tools & Pricing

Pure Pay-Per-Event pricing on Apify Store (`$0.00` on invalid inputs, SSRF blocks, or errors; Bronze 10% / Silver 20% / Gold 30% volume discounts):

| Tool | Description | Price / 1,000 |
| :--- | :--- | :---: |
| `verify_email` | Syntax, typo suggestions, 250+ disposable domains, free/role flags, live MX & mail provider | **$1.50** |
| `audit_domain_security` | DNS, SPF, 8 DKIM selectors, DMARC, BIMI, TLS expiry, headers, and official RDAP age | **$3.00** |
| `inspect_company_website` | Metadata, JSON-LD org schema, tech stack, key pages, social links & public emails | **$4.00** |
| `enrich_b2b_lead` | All 3 combined with `leadQualityScore` and `outreachReadiness` verdict | **$7.00** |

---

> **Note:** This repository provides the public MCP configuration, Smithery/Glama metadata, and free n8n workflow template pointing to the hosted `agentgrid` server on Apify Store. Proprietary server source code is not included here.

## License
MIT
