# Getting Started — CarbonInsights MCP

## 5-minute setup

### 1. Get your API key
1. Sign in at [carboninsights.net](https://carboninsights.net)
2. Dashboard → **API Keys** → generate key
3. Enable the endpoints you need (power, industry, aviation, maritime, forecasts, supply & positioning)

### 2. Connect your client

**Claude / ChatGPT** — add the CarbonInsights connector (`https://mcp.carboninsights.net/mcp`) and sign in via OAuth. No API key in chat.

**Cursor (remote)** — OAuth Sign In, or an API key header:
```json
{
  "mcpServers": {
    "carboninsights": {
      "url": "https://mcp.carboninsights.net/mcp",
      "headers": {
        "X-API-Key": "${env:CARBONINSIGHT_API_TOKEN}"
      }
    }
  }
}
```

**Local stdio** — set `CARBONINSIGHT_API_TOKEN` in the MCP env. Details: [setup.md](setup.md).

### 3. Session init
```
get_analysis_rules()
list_endpoints()
get_docs({ doc: "knowledge" })
```

### 4. Run your first briefing
```
build_intelligence_product({ product: "trader_briefing" })
```
or the raw full desk:
```
multi_table_desk_briefing({})
```

### 5. Morning desk workflow
```
desk_alert_scan({ threshold_pct: 10 })
multi_table_desk_briefing({})
get_recent_window_read({})
```

## What you get

- **42 MCP tools** — discovery, desk aggregation, domain analysis, comparisons, supply calendar, charts / dashboards, raw export, Research Engine + Research Memory, intelligence products
- **24 MCP prompts** — session init, profile router, morning desk, intelligence desk, research hypothesis, market context, domain deep-dives, dashboards
- **11 docs** via `get_docs` / `carboninsights://docs/*` — knowledge, profiles, research, research-memory, dashboard, llm-rules, indicators, ui-palette, analysis-guide, client-setup, skill
- **Profiles** — trader, analyst, executive, dashboard, researcher, market context

Bias labels describe EUA allowance **demand**, not price. Price data isn't returned — fetch it yourself if needed and label it separately.

## Next steps

- [datasets.md](datasets.md) — dataset catalog
- [tools.md](tools.md) — full tool reference
- [workflows.md](workflows.md) — step-by-step playbooks
- [templates/daily-desk-brief.md](templates/daily-desk-brief.md) — report template
