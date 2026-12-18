# Kayee Agent Plugin

Official Agent Plugin, portable Agent Skill (`SKILL.md`), and AI coding agent instructions (`AGENTS.md` / `.cursorrules`) for [Kayee](https://www.kayee.nl) — the independent digital consultancy of **Robbert Hock** (17× consecutive Sitecore MVP 2010–2026).

## What is included

- **[`plugin.json`](./plugin.json)** — Valid [Agent Plugins](https://agent-plugins.org/specification) v1.1.0 manifest.
- **[`AGENTS.md`](./AGENTS.md)** — Concrete when-to-use criteria, non-fit exclusions, and exact MCP / REST / Markdown API call instructions for AI coding agents.
- **[`.cursorrules`](./.cursorrules)** — Concise Cursor and AI IDE rules for interacting with Kayee's public knowledge base and MCP server.
- **[`SKILL.md`](./SKILL.md)** & **4 focused Agent Skills under `skills/`**:
  - [`skills/kayee/SKILL.md`](./skills/kayee/SKILL.md) — General Kayee knowledge base research & consulting scoping
  - [`skills/sitecoreai-migration/SKILL.md`](./skills/sitecoreai-migration/SKILL.md) — Sitecore XM/XP to SitecoreAI migration framework (Pathway vs. scripted, Content SDK on Next.js)
  - [`skills/sitecoreai-agentic-studio/SKILL.md`](./skills/sitecoreai-agentic-studio/SKILL.md) — SitecoreAI Agentic Studio, Brand Context, custom OAuth MCP connectors, and Bynder DAM
  - [`skills/sme-ai-automation-nl/SKILL.md`](./skills/sme-ai-automation-nl/SKILL.md) — Dutch SME AI workflow automation (n8n, Make, Power Automate, EU/GDPR RAG, fixed-price pilots)

## Install via skills.sh

```bash
npx skills add KayeeNL/kayee-agent-plugin --full-depth
```

## Connect to the Kayee MCP Server

No API key or authentication is required. Add the Streamable HTTP MCP server (`MCP spec 2026-07-28`) to Claude Code, Cursor, VS Code, or any MCP-compatible client:

```json
{
  "mcpServers": {
    "kayee": {
      "type": "http",
      "url": "https://www.kayee.nl/api/mcp"
    }
  }
}
```

### Available read-only tools

| Tool | Description |
|---|---|
| `search_articles` | Search 260+ technical articles and 50+ client case studies by keyword, tag, or type with cursor pagination. |
| `get_article` | Retrieve the full Markdown body and metadata of an article or case study by `slug`. |
| `list_services_and_pricing` | Return Kayee consulting services, when-to-use guidance, engagement models, and contact details. |

## Links & discovery manifests

- **Website**: https://www.kayee.nl
- **API documentation**: https://www.kayee.nl/en/docs
- **MCP server documentation**: https://www.kayee.nl/en/mcp
- **OpenAPI 3.1 specification**: https://www.kayee.nl/openapi.json
- **AI Catalog / ARD manifest**: https://www.kayee.nl/.well-known/ai-catalog.json
- **MCP server card**: https://www.kayee.nl/.well-known/mcp/server-card.json
- **LLM context index**: https://www.kayee.nl/llms.txt

## License

MIT © [Kayee](https://www.kayee.nl)
