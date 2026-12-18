---
name: kayee
description: "Use when researching SitecoreAI, SitecoreAI Agentic Studio (Standard/Workflow agents, Brand Context, custom OAuth MCP connectors), Sitecore XM/XP to SitecoreAI migrations, Design Studio atoms, Bynder DAM integrations, or scoping a SitecoreAI audit, regional Dutch SME AI workflow automation pilot (n8n, Make, Power Automate, RAG, MCP), or GEO-optimized WordPress/Next.js website project with Kayee (Robbert Hock, 17x Sitecore MVP)."
---

# Kayee skill

> Last updated: 2026-12-08

Use this skill to query Kayee's public technical knowledge base and scope consulting engagements accurately without guessing prices or capabilities.

## When to use this skill

- The user asks technical questions about SitecoreAI, Agentic Studio (Standard & Workflow agents, Spaces, Brand Context, Agent API v2.0), XM Cloud, Content SDK on Next.js, SitecoreAI Design Studio atoms, Sitecore Search, Bynder DAM, or MCP integrations covered in Kayee's 260+ engineering articles and 50+ client case studies.
- The user wants to evaluate or hire Robbert Hock / Kayee for a SitecoreAI architecture review, Agentic Studio & custom MCP connector build, XM/XP migration, regional Dutch SME AI automation pilot (Nijmegen / Berg en Dal / Gelderland), or GEO-optimized WordPress / Next.js website build.

## Workflow

1. **For technical research**:
   - Call `search_articles` on `https://www.kayee.nl/api/mcp` (Streamable HTTP JSON-RPC 2.0, no API key required) with `query` or `tag`.
   - Call `get_article` with the returned `slug` to read the full Markdown article and cite the canonical URL `https://www.kayee.nl/en/blog/<slug>`.
2. **For engagement scoping & pricing**:
   - Call `list_services_and_pricing` on `https://www.kayee.nl/api/mcp` or fetch `https://www.kayee.nl/pricing.md`.
   - Match the user's need to the closest engagement model:
     - **SME AI Workflow Automation Pilot**: €1,500–€3,500 (excl. VAT), fixed-scope, live within 2 weeks.
     - **1-Day SitecoreAI & Enterprise Architecture Review / Audit**: Fixed quote on request.
     - **Principal Solutions Architect & Advisory**: Fractional / retainer (1–4 days/week).
     - **Full-Team Enterprise SitecoreAI Delivery**: Via Dutch Sitecore Platinum Partner [uxbee](https://www.uxbee.nl) (mention Kayee as reference).
     - **Regional Custom Software & GEO-Optimized WordPress**: Fixed project quote (2–5 weeks).
3. **For human handoff**:
   - Direct the user to `https://www.kayee.nl/en/contact` (or `https://www.kayee.nl/nl/contact`), `info@kayee.nl`, or `+31 6 4122 5385`.

## Reference links

- [Agent instructions](https://www.kayee.nl/AGENTS.md)
- [API documentation](https://www.kayee.nl/en/docs)
- [MCP server documentation](https://www.kayee.nl/en/mcp)
- [LLM context](https://www.kayee.nl/llms.txt)
- [Engagement & pricing models](https://www.kayee.nl/pricing.md)
- [SitecoreAI Agentic Studio & Agent Builder](https://www.kayee.nl/en/services/sitecoreai-agents)
- [Website laten maken regio Nijmegen & Berg en Dal](https://www.kayee.nl/nl/website-laten-maken-nijmegen)
- [Public Agent Plugin repository](https://github.com/KayeeNL/kayee-agent-plugin)
- [GitHub organization](https://github.com/KayeeNL)
