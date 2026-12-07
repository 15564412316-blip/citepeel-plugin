# CitePeel Plugin — GEO & AI Search Citation Auditor (MCP + Agent Skill)

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-com.citepeel%2Fcitepeel-111111?style=flat-square&labelColor=FFE14D&color=111111)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.citepeel/citepeel)
[![Remote Streamable HTTP MCP](https://img.shields.io/badge/Endpoint-https%3A%2F%2Fcitepeel.com%2Fmcp-111111?style=flat-square)](https://citepeel.com/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-FFE14D?style=flat-square&labelColor=111111&color=FFE14D)](./LICENSE)

**Peel back why ChatGPT, Perplexity, Claude, and Google AI Overviews cite your competitors instead of your website.**

`citepeel-plugin` is a **4-in-1 universal Agent Plugin & MCP bundle** supporting **Google Antigravity**, **Claude Code / Claude Desktop**, **OpenAI Codex**, **Cursor**, **Cline**, and **`skills.sh`**. Zero API keys are required for the core 6-tool live diagnostic suite.

- **Website & 6-Dimension Visual Teardowns**: [https://citepeel.com](https://citepeel.com)
- **Empirical 50-Site AI Citation Study**: [https://citepeel.com/research/ai-citation-benchmark-2026/](https://citepeel.com/research/ai-citation-benchmark-2026/)
- **Remote Streamable HTTP MCP**: `https://citepeel.com/mcp`

---

## Quick Install Across Platforms

### 1. Universal Agent Skill (`skills.sh` — Claude Code, Cursor, Codex, Antigravity)
```bash
npx skills add 15564412316-blip/citepeel-plugin
```

### 2. Claude Code Plugin Marketplace
```bash
/plugin marketplace add 15564412316-blip/citepeel-plugin
/plugin install citepeel@citepeel-marketplace
```
Or register the remote MCP directly via CLI:
```bash
claude mcp add --transport http citepeel-mcp https://citepeel.com/mcp
```

### 3. Google Antigravity
Clone into your Antigravity plugins directory (`~/.gemini/config/plugins/citepeel`):
```bash
git clone https://github.com/15564412316-blip/citepeel-plugin.git ~/.gemini/config/plugins/citepeel
```

### 4. OpenAI Codex / Cursor / Windsurf / Cline (`mcp.json`)
Add to your MCP configuration:
```json
{
  "mcpServers": {
    "citepeel-mcp": {
      "type": "http",
      "url": "https://citepeel.com/mcp"
    }
  }
}
```

---

## Bundled MCP Tools (All Strictly Read-Only & Non-Destructive)

| Tool | Purpose | Auth Required |
|---|---|---|
| `check_my_geo_gap` | Live no-JS SSR audit, 280-word bot view preview, extracted prices, `<head>` byte cliff check, 10 AI crawlers (`/robots.txt`), `/llms.txt` spec validator, and 4 AI-404 routes (`/pricing`, `/plans`, `/faq`, `/free`) | Free (`0` keys) |
| `check_serp_and_competitor_gap` | 1v1 live technical & buyer-heading diff against an AI-cited competitor (`posthog.com`, `peec.ai`, or any URL) + optional live US Google Top-10 & AI Overview SERP | Free 1v1 diff; `research_token` for live Google SERP |
| `scan_offsite_consensus` | Parallel entity & mention audit across Wikidata, Hacker News Algolia, and GitHub repositories (+ optional YouTube & Reddit deep scan) | Free core scan; `research_token` for YouTube/Reddit |
| `get_winner_playbook` | Unlocked 6-dimension winner playbooks (`posthog.com`, `peec.ai`), 5-vertical cohort benchmarks, and 8 empirical GEO engineering laws | Free (`0` keys) |
| `get_citation_signals` | Deterministic domain signal breakdown combining CitePeel's audited dataset with live no-JS probe fallback | Free (`0` keys) |
| `list_cited_pages` | Filter CitePeel's 50 audited commercial AI-cited pages by vertical or technical gaps caught | Free (`0` keys) |

---

## Starter Prompts

- *"Audit `https://yourproduct.com` with CitePeel to see what ChatGPT and Perplexity crawlers actually read without JavaScript, and fix any `/llms.txt` or AI-404 gaps."*
- *"Compare `https://yourproduct.com/pricing` 1v1 against `https://posthog.com/pricing` and list the missing buyer H2/H3 sub-questions."*
- *"Scan off-site brand consensus for `YourBrand` (`yourproduct.com`) across Wikidata, Hacker News, and GitHub."*

---

## License

MIT © [CitePeel Research](https://citepeel.com)
