# CarbonInsights MCP Skill

Public knowledge base for LLMs using the CarbonInsights MCP server. Teaches the **senior EUA trader-analyst persona**, grounding and transparency rules, tool selection, and presentation standards.

**This repository:** [github.com/Carbon-Inisghts/mcp-skill](https://github.com/Carbon-Inisghts/mcp-skill) · **Start here:** [SKILL.md](https://github.com/Carbon-Inisghts/mcp-skill/blob/main/SKILL.md)

## What this repo is

| File | Purpose |
|------|---------|
| [SKILL.md](SKILL.md) | **Main entry** — Agent Skill + LLM quick reference |
| [reference/operational-role.md](reference/operational-role.md) | Identity, scope, persistence, conflict handling |
| [reference/persona-and-rules.md](reference/persona-and-rules.md) | Demand-bias rules, external data, coverage transparency, charts, presentation |
| [reference/tools.md](reference/tools.md) | All 42 MCP tools with params and when-to-use |
| [reference/prompts.md](reference/prompts.md) | All 24 MCP prompt templates |
| [reference/workflows.md](reference/workflows.md) | Step-by-step playbooks |
| [reference/getting-started.md](reference/getting-started.md) | Client onboarding (5 min) |
| [reference/datasets.md](reference/datasets.md) | Dataset types + tool mapping |
| [reference/domains/](reference/domains/) | Power, industry, maritime, market context playbooks |
| [reference/eua-fundamentals-research.md](reference/eua-fundamentals-research.md) | Literature behind the demand-bias rules |
| [reference/templates/daily-desk-brief.md](reference/templates/daily-desk-brief.md) | Morning desk report template |
| [reference/ui-palette.md](reference/ui-palette.md) | Webapp colors for badges and charts |
| [reference/setup.md](reference/setup.md) | Client auth configuration |
| [examples.md](examples.md) | Good vs bad LLM responses |

## How to use

### As an Agent Skill (Cursor or similar)

Copy or symlink into your project:

```
.cursor/skills/carboninsights-mcp/SKILL.md
```

Or install personally:

```
~/.cursor/skills/carboninsights-mcp/SKILL.md
```

The agent auto-discovers skills from the `description` in SKILL.md frontmatter. Skills are optional mirrors — the MCP server delivers the same pack to every host.

### Via the MCP server (any host)

The live server exposes the same rules through `get_analysis_rules`, `get_docs({ doc })`, and resources:

- `carboninsights://docs/knowledge` — EU ETS primer + answer rules (read at session start)
- `carboninsights://docs/profiles` · `research` · `research-memory` · `dashboard`
- `carboninsights://docs/llm-rules` · `indicators` (market context) · `ui-palette`
- `carboninsights://docs/analysis-guide` · `client-setup` · `skill`

### As LLM system context

Paste `SKILL.md` or `reference/persona-and-rules.md` into system instructions when building custom agents on top of CarbonInsights MCP.

## Core principles

1. **Session init:** `get_analysis_rules` → `list_endpoints` → `get_docs({doc:"knowledge"})`
2. **Discover, don't assume:** only endpoint names from `list_endpoints` for this key
3. **Bias = EUA allowance demand**, not price — show Δ metric and demand direction separately
4. **Transparency:** state `date_coverage`, units, comparison method, truncation, failed endpoints
5. **Ultimate path:** `build_intelligence_product`; full desk: `multi_table_desk_briefing`
6. **Charts:** only from `get_chart_series` / `build_dashboard_bundle` points
7. **External data:** price / futures / news aren't on this server — fetch them yourself, label source + timestamp, keep separate
8. **Attribution:** end with *Source: CarbonInsights.*

## MCP server

- **Production URL:** `https://mcp.carboninsights.net/mcp`
- **Tools:** 42 (read-only analysis, desk, research, and data tools)
- **Prompts:** 24 workflow templates
- **Docs / resources:** 11 (`get_docs` ids above)

## License

Same license as CarbonInsights platform repos. Use freely as LLM reference material.
