# Ad Intel — Competitor Google Ads Transparency, EU DSA Forensics & CAPI X-Ray MCP Server

[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20x402-F59E0B?style=flat-square)](https://mcp-ads.novrana.com/mcp)
[![Live Inspector](https://img.shields.io/badge/Live%20Inspector-ads.novrana.com-10B981?style=flat-square)](https://ads.novrana.com)
[![RapidAPI](https://img.shields.io/badge/RapidAPI-Ad%20Intel%20API-0055FF?style=flat-square)](https://rapidapi.com/shikiv-ZkrHCuwAa/api/ad-intel-google-ads-transparency-eu-dsa-capi)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-Ad%20Intel%20Actor-97D700?style=flat-square)](https://apify.com/shikitoka/ad-intel-competitor-spy)

> **Try it live**: [Interactive Competitor Ad & CAPI Inspector](https://ads.novrana.com) · [Leaderboard](https://ads.novrana.com/leaderboard)
> **Embeddable SVG Badge**: `![Ad Maturity](https://ads.novrana.com/badge/linear.app.svg)`

Autonomous **Competitor Paid Media, Verified Advertiser Legal Entity, EU Digital Services Act (DSA) Impression & Targeting Forensics, Evergreen Creative Winner (>60d / >180d), and First-Party Server-Side CAPI DNS X-Ray** for AI Agents, Growth Teams, Performance Agencies, and n8n Pipelines.

Part of the **Novrana B2B Intelligence Suite**:
- **Domain Intel**: [domain.novrana.com](https://domain.novrana.com) — Tech Stack, DNS Shadow SaaS & AI-Readiness
- **Vendor Trust Intel**: [trust.novrana.com](https://trust.novrana.com) — Privacy, AI-Training Clauses & TPRM
- **Ad Intel**: [ads.novrana.com](https://ads.novrana.com) — Competitor Paid Ads, EU DSA Forensics & CAPI Attribution

---

## Remote MCP Configuration (`x402` USDC on Base or Bearer Key)

Add to Claude Desktop, Cursor, Windsurf, or any Streamable HTTP MCP client:

```json
{
  "mcpServers": {
    "ad-intel": {
      "url": "https://mcp-ads.novrana.com/mcp"
    }
  }
}
```

Discovery manifests: [/.well-known/agent.json](https://ads.novrana.com/.well-known/agent.json) · [/.well-known/mcp/server-card.json](https://ads.novrana.com/.well-known/mcp/server-card.json) · [/llms.txt](https://ads.novrana.com/llms.txt) · [/openapi.json](./openapi.json)

## 7 MCP Tools & Tiered `x402` Micro-Pricing

| Tool | Price (USDC) | Capabilities |
| :--- | :---: | :--- |
| `audit_advertiser` | `$0.010` | Full advertiser legal entity, Evergreen (>60d) & Flagship (>180d) creative metrics, EU DSA geo/surface sample, 14 ad pixels, DNS CNAME Server-Side CAPI detection, and SDR/agency pitch hooks |
| `inspect_creatives_dsa` | `$0.015` | Deep Google Ads creative feed filtered by longevity/format + EU DSA country impression bands, Search/YouTube/Shopping surface split, targeting/exclusion flags, and Beneficiary/Payer agency detection |
| `xray_pixels_capi` | `$0.010` | Fast 14-network pixel ID extraction + DoH DNS CNAME probe (`sgtm`, `ss`, `track`, `capi`) for Stape, Cloud Run sGTM, Meta CAPI Gateway, Segment, Elevar |
| `compare_advertisers` | `$0.025` | Side-by-side 2–5 competitor paid-media battlecard matrix |
| `generate_growth_audit` | `$0.025` | Ready-to-send CMO / Performance Agency paid-media blindspot memo & cold outreach draft |
| `audit_advertisers_batch` | `$0.010` / domain | Up to 25 advertiser domains audited in parallel |
| `watch_competitor_ads` | `$0.015` | Register a continuous webhook alert for newly launched or killed evergreen competitor ads |

## n8n AI-Agent Workflow Template

- [`n8n/competitor-ad-spy-ai-agent.workflow.json`](./n8n/competitor-ad-spy-ai-agent.workflow.json) — 18-node AI Paid-Media Strategist pipeline chaining `/v1/audit` -> `/v1/compare` -> `/v1/pitch-pack` + LangChain AI Agent + Slack & Google Sheets Competitor Ad Ledger.

## License

MIT (Documentation, OpenAPI Specification, MCP Configuration & n8n Workflow Templates).
