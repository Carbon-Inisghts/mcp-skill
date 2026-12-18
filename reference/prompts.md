# CarbonInsights MCP — Prompts Reference

MCP **prompts** are pre-built workflow templates the server registers (24). When the client supports MCP prompts, invoke them instead of re-writing instructions from scratch. Every prompt ends with *Source: CarbonInsights.*

---

## Session & routing

### `session-init`

**Args:** none — **mandatory bootstrap** before the first data answer.

1. `get_analysis_rules`
2. `list_endpoints`
3. `get_docs({ doc: "knowledge" })` (or `carboninsights://docs/knowledge`) — EU ETS primer + bias / answer rules
4. Confirm init — then wait for the question, or run `multi_table_desk_briefing` if a desk read was asked for

### `how-to-use`

**Args:** none — usage guide with the full session rules (grounding, coverage transparency, industry methodology, charts, recency). Same on Claude, ChatGPT, Cursor, and any MCP host. Start: session init → `profile-router` if unsure → `multi_table_desk_briefing({})`.

### `profile-router`

**Args:** none — pick a profile, state it, then execute:

| Profile | Tool stack |
|---------|------------|
| Trader | `build_intelligence_product({product:"trader_briefing"})` |
| Analyst | `build_intelligence_product({product:"analyst_report"})` or `run_research_study` |
| Executive | `build_intelligence_product({product:"executive_insight"})` |
| Dashboard | `build_intelligence_product({product:"dashboard_pack"})` or `build_dashboard_bundle` |
| Researcher | `run_research_study` → `search_research_memory` → `revalidate_research_finding` |
| Market context (`indicators`) | `get_supply_calendar` + COT / registry tables, or `build_intelligence_product({product:"smart_alert"})` |

### `intelligence-desk`

**Args:** none — Layer 6 orchestrator. `build_intelligence_product` with the best product (default `trader_briefing`; or `analyst_report`, `executive_insight`, `dashboard_pack`, `smart_alert`). Present headline, computed trend regimes, research verdict, memory hits, actions, windows; if `window_sensitive`, report both 7d and 28d.

### `research-hypothesis`

**Args:** none — turn a question into a testable hypothesis → optional `search_research_memory` → `run_research_study({ table_a, table_b?, window: "90d", save: true, ... })` (or `build_intelligence_product({product:"research_finding"})`) → report readiness, overlap, correlation / regime, validation confidence, verdict, limitations, `finding_id` → offer `revalidate_research_finding` later.

---

## Desk

### `multi-table-desk`

**Args:** none — `multi_table_desk_briefing({})` across all endpoints → `unified_eua_read` first → one subsection per domain (power, industry, maritime, forecast, market, emissions) → charts per major domain. Any price / news you fetch yourself goes in a separate, sourced line. Do **not** use a single-table call for this.

### `morning-desk-note`

**Args:** none

1. `desk_alert_scan({ threshold_pct: 10 })` — lead with largest moves
2. `multi_table_desk_briefing({})` — unified fundamentals read
3. `get_recent_window_read({})` — 7d vs 28d consistency
4. Present: headline → alerts → desk signals → 7d vs 28d → EUA demand implication (add a fetched, sourced price line only if you have one)
5. 2–3 charts from `get_chart_series`

Template: [templates/daily-desk-brief.md](templates/daily-desk-brief.md).

### `eua-trader-briefing`

**Args:** `table?`, `from?`, `to?` — single-table fundamentals briefing: `analyze_table` (or `suggest_dataset` → `analyze_table`), latest dates unless history was asked, trends + window + caveats, 1–3 charts with exact numbers.

### `fundamentals-vs-price`

**Args:** none

1. `get_recent_window_read({})` — CarbonInsights 7d vs 28d fundamentals read
2. Fetch the recent EUA price move **with your own tools** (web search / other data tool); cite source + timestamp. If you can't, say so and stop at fundamentals
3. Lead with the alignment / divergence flag between the demand read and the price move

Keep price figures in their own line; never attribute them to CarbonInsights.

### `indicator-signals-desk` (market context + fundamentals)

**Args:** none

1. `list_endpoints` — note COT, auction, registry / balance tables (and `indicator_products`, normally empty)
2. `get_supply_calendar({})`
3. `get_latest_snapshot({ table, rows: 1 })` on the COT table; `analyze_table` for its trend
4. `multi_table_desk_briefing({})` + `get_recent_window_read({})`
5. Positioning and supply in their own section — never merged into emissions demand; flag positioning vs fundamentals divergence
6. 2–3 charts from `get_chart_series`

Resource: `carboninsights://docs/indicators`.

### `eua-market-analysis` (supply & auctions + COT)

**Args:** none — `get_supply_calendar({})` + COT positioning from the table in `list_endpoints`. Report supply and positioning as context, not emissions demand. Charts required.

---

## Reports

### `executive-report`

**Args:** `table`, `from?`, `to?` — `executive_briefing`, follow `required_output_format` exactly, state coverage / truncation notes plainly; external figures only if you fetched them, labelled with source + timestamp.

### `write-report`

**Args:** `table`, `from?`, `to?` — `executive_briefing`, then `compare_periods` if a before/after is warranted. Structure: Headline → Key findings → Statistics → Drivers → Implication → Source.

### `analyze-data`

**Args:** `table`, `from?`, `to?`, `limit?` — `analyze_table` or `executive_briefing`; cite Statistics exactly.

### `query-table` (legacy)

**Args:** `table`, `from?`, `to?`, `limit?` — prefer `executive-report` or `analyze-data`.

---

## Domains

| Prompt | Args | Tool & focus |
|--------|------|--------------|
| `power-emissions-analysis` | `from?`, `to?` | `analyze_power_emissions` — top countries, trends, headline metrics |
| `industry-emissions-analysis` | `from?`, `to?` | `analyze_industry_emissions` — monthly totals allocated to days; prefer whole-month totals; aviation separate |
| `aviation-analysis` | none | `analyze_aviation` — flight + emission trends, EUA demand implication |
| `maritime-ets-analysis` | none | `analyze_maritime` — top departure ports, cost distribution |
| `forecast-outlook` | none | `analyze_forecast` — horizon, direction of power / CO₂, inflection points |
| `fuel-switch-monitor` | none | `analyze_fuel_switch` — gas vs coal % change, intensity implication, grouped bar |
| `week-over-week` | `table` | `compare_recent_weeks` — lead with largest % moves |
| `country-ranking` | `table`, `from?`, `to?` | `rank_countries` — top 5 with exact sums / means |

---

## Dashboards

### `build-dashboard`

**Args:** none — `get_analysis_rules` + `list_endpoints` → `multi_table_desk_briefing({})` → `get_chart_series` per plotted series (copy points exactly) → optional `desk_alert_scan` + `get_latest_snapshot` for market-context badges → scoreboard (Δ metric | EUA bias), bias pill, 1–2 charts, latest prints, date window. Resources: `carboninsights://docs/dashboard`, `carboninsights://docs/ui-palette`. Never fabricate points or hardcode table names.

---

## Prompt selection guide

| User intent | Prompt |
|-------------|--------|
| Session start | `session-init` / `how-to-use` |
| Unsure which workflow | `profile-router` |
| Finished intelligence product | `intelligence-desk` |
| Full desk / EUA overview | `multi-table-desk` |
| Morning note | `morning-desk-note` |
| One-table fundamentals briefing | `eua-trader-briefing` |
| Fundamentals vs (self-fetched) price | `fundamentals-vs-price` |
| COT / auctions / supply context | `indicator-signals-desk` / `eua-market-analysis` |
| Executive / written report | `executive-report` / `write-report` |
| Hypothesis / research | `research-hypothesis` |
| Domain deep-dive | `power-emissions-analysis` · `industry-emissions-analysis` · `aviation-analysis` · `maritime-ets-analysis` · `forecast-outlook` · `fuel-switch-monitor` |
| WoW / ranking | `week-over-week` / `country-ranking` |
| General analysis | `analyze-data` |
| Dashboard / Canvas | `build-dashboard` |
