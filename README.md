<img src="assets/icon.png" width="72" alt="SIRIUS" />

# SIRIUS for Claude

Plan a RAG chatbot or AI agent project inside Claude and get a price range from
[SIRIUS](https://syrius.pages.dev/en/), a Korean AI development studio.

## What you get

- **MCP server** `https://syrius.pages.dev/mcp` (public, read-only, no login)
  - `list_services`: services and the published price list
  - `list_case_studies`, `get_case_study`: past projects with results
  - `estimate_project`: fixed-scope range (KRW and USD) and hours at USD 20 / hour
  - `get_track_record`: Upwork profile (100% job success), recent client work
  - `get_contact`: email, phone, Upwork, LinkedIn and a pre-filled email link (nothing is sent)
- **Skill** `/sirius:scope-ai-project`: turns an idea into a one-page brief with a price range

## Install

Claude Code:

```
/plugin marketplace add umidjon-ziyatdinov/sirius-claude-plugin
/plugin install sirius@sirius
```

Claude.ai or Claude Desktop (MCP only): Settings → Connectors → Add custom connector →
`https://syrius.pages.dev/mcp`

## Privacy

The server is public and needs no login. It keeps anonymous usage statistics for
90 days (tool name, arguments except free text, country, client name) and makes no
outbound calls. Full policy: https://syrius.pages.dev/en/privacy/ Contact: uziyatdinov@gmail.com

## Rates

USD 20 / hour, or a fixed price per scope agreed after a free 3–5 day POC.
