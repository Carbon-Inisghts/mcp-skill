# CarbonInsights MCP — Workflows

Step-by-step playbooks for common LLM tasks. Endpoint names in examples are illustrations — verify via `list_endpoints`.

---

## Session bootstrap

```
1. get_analysis_rules()            → desk policy, profiles, resources, prompts (step 1)
2. list_endpoints()                → endpoints for THIS key + quick_start / discovery_workflow (step 2)
3. get_docs({ doc: "knowledge" })  → EU ETS primer + bias / answer rules (step 3)
4. Pick a profile                  → carboninsights://docs/profiles or prompt profile-router
5. [Answer user question]          → run tools before quoting figures
```

Describe the data from tool output, not memory — check `date_coverage` before commenting on coverage or freshness (`get_coverage_status` for a fast pre-flight).

If `verify_api_token` fails → guide the user to [setup.md](setup.md). Never ask for an API key in chat.

---

## Ultimate path (finished product)

**Triggers:** "morning brief", "give me the read", "board summary", "build me a report"

```
build_intelligence_product({ product: "trader_briefing", window: "28d" })
  products: trader_briefing | analyst_report | executive_insight |
            dashboard_pack | smart_alert | research_finding
```

Present the returned headline, computed trend regimes, research verdict, memory hits, actions, and windows. If `window_sensitive`, report both 7d and 28d.

---

## Full EUA desk (default for broad questions)

**Triggers:** "desk report", "EUA overview", "fundamentals read", "all tables", "full carbon picture"

```
1. multi_table_desk_briefing({})
2. Lead with unified_eua_read.composite_bias (or "insufficient coverage" if withheld)
3. For each domain in signals_by_domain:
   - Δ metric and eua_bias (demand direction) as separate columns
   - primary_metric, change_pct, date_range, comparison_method
4. 1 chart per major domain from get_chart_series
5. Coverage: succeeded / skipped / failed endpoints with errors
6. End: Source: CarbonInsights
```

Do not substitute a single-table call. Use `canonical_scoreboard` / `composite_bias` (one vote per family) for the headline, not raw `desk_signals`.

---

## Single dataset analysis

**Triggers:** "analyze power emissions", "show me industry data", user names one table

```
1. suggest_dataset({ topic: "..." })   → if table unknown
2. recommendation.preferred_tool:
   analyze_power_emissions | analyze_industry_emissions | analyze_aviation |
   analyze_maritime | analyze_forecast | analyze_fuel_switch | analyze_table
3. Omit from/to for the latest window
4. headline → chart → statistics → breakdown → EUA demand implication → coverage
```

Industry: daily values are monthly totals allocated across days — compare whole months and require ≥2 complete months before calling a trend.

---

## Executive / stakeholder report

```
1. build_intelligence_product({ product: "executive_insight" })
   OR executive_briefing({ table })  → follow required_output_format
2. Headline → 3–5 numbers → implication → caveats → Source (max 1–2 charts)
```

---

## Historical period / YoY / WoW / seasonality

```
analyze_table({ table, from, to })        → explicit history
compare_periods({ table, period_a_*, period_b_* })
compare_recent_weeks({ table })           → last 7d vs prior 7d
compare_yoy({ table, window_days: 7 })    → same window last year
get_seasonal_baseline({ domain: "power" })→ vs same period 1–3 years back
```

Cite `date_coverage`; state the EUA demand read for that period only. Report `truncation_warning` if a period hit the row cap.

---

## Countries

```
compare_countries({ domain: "power" })       → WoW + YoY by country (Europe total separate)
rank_countries({ table, group_by: "country_code" })
get_country_series({ country: "DE", domain: "power", window: "90d" })
```

---

## Morning desk note

Prompt: `morning-desk-note` · Template: [templates/daily-desk-brief.md](templates/daily-desk-brief.md)

```
1. desk_alert_scan({ threshold_pct: 10 })   → alerts; caution_alerts = data-quality warnings
2. multi_table_desk_briefing({})
3. get_recent_window_read({})               → 7d vs 28d consistency
4. get_chart_series × 2–3
5. Optional: EUA price fetched with your own tools — separate, sourced line
```

---

## Fundamentals vs EUA price

Prompt: `fundamentals-vs-price`

```
1. get_recent_window_read({})               → CarbonInsights demand read
2. Fetch the EUA price move yourself (web search / other data tool / user input)
   — live, with source + timestamp; if unavailable, say so and stop at fundamentals
3. Lead with the alignment / divergence flag
4. Price in its own line — never attributed to CarbonInsights, never changes eua_bias
```

---

## Market context (COT · auctions · supply)

Profile: Market context (`indicators`) · Prompts: `indicator-signals-desk`, `eua-market-analysis`

```
1. list_endpoints                           → COT, auction, registry / balance tables
2. get_supply_calendar({})                  → upcoming auctions + recent results (neutral supply)
3. get_latest_snapshot({ table: "<cot table>", rows: 1 }) → latest week
   analyze_table({ table: "<cot table>" })  → positioning trend
4. Registry / holdings / TNAC: get_latest_snapshot / analyze_table → neutral context
5. multi_table_desk_briefing({})            → demand-side read
6. Separate section: positioning (bias_for: positioning — shorts ↑ bearish / longs ↑ bullish)
   and supply; flag positioning vs fundamentals divergence
```

COT reports refer to the prior Friday — state the report date. There is no regime, sentiment, or intraday signal product; if asked, offer this workflow plus `classify_market_intelligence` anomalies.

---

## Research & memory

```
1. search_research_memory({ query })        → prior findings
2. run_research_study({ table_a, table_b?, window: "90d", save: true })
3. Report readiness, overlap, correlation / lead-lag, validation, verdict,
   claim_checks, limitations, finding_id
4. Later: revalidate_research_finding({ finding_id })
```

Direction claims need significance or |r| ≥ 0.2. `classify_market_intelligence` gives computed trend classification (e.g. `rising_low_vol`), anomalies, forecast calibration, and confidence — an overlay, not a price forecast.

---

## Fuel switch

```
1. analyze_fuel_switch({})
2. Gas vs coal % change; coal→gas switching lowers CO₂ per MWh
3. EUA intensity implication; grouped bar chart
```

---

## Dashboards

```
build_intelligence_product({ product: "dashboard_pack" })
  OR build_dashboard_bundle({ days: 14 }) / get_dashboard_data({})
  + get_chart_series for extra series
```

Scoreboard columns: Δ metric | EUA demand bias | window. List every failed endpoint error; never invent points when `charts[].error` is set.

---

## Raw data export

```
1. get_table_structure({ table })                 → confirm columns
2. query_table({ table, filters, group_by?, agg? })  → filter BEFORE limit
   OR get_table_data({ table, limit, sort, order })
3. export_csv({ source: "table" | "scoreboard" | "coverage" })
```

---

## Error handling

| Error | Action |
|-------|--------|
| 401 / MISSING_API_TOKEN | Guide to OAuth connector or MCP config — see setup.md |
| 403 on table | Not on this key — `list_endpoints`, pick an allowed name |
| 403 PRICE_DATA_NOT_LICENSED | Price is out of scope — fetch it yourself or continue with fundamentals |
| 429 | Reduce `limit`, paginate, or wait |
| No accessible endpoints | User enables endpoints in Dashboard → API Keys |
| Unknown table name | Never guess — `list_endpoints` or `suggest_dataset` |

---

## Output fields to cite

| Field | Use |
|-------|-----|
| `insights` / `numeric_summary` | Findings and statistics (mean, trend, change_pct) |
| `group_breakdown` | Top countries, ports, segments |
| `date_coverage` | Actual period analysed — always state it |
| `comparison_method` | `split_half_within_window` (desk / dashboard / alerts) vs `period_over_period` (`get_recent_window_read`) |
| `eua_bias` / `eua_bias_rule` | Demand direction per dataset — never relabel |
| `unified_eua_read` / `canonical_scoreboard` | Composite desk read |
| `window_sensitive` | 7d and 28d disagree — report both |
| `caution_alerts` | Incomplete / revised days — data-quality warning |
| `truncation_warning`, failed / skipped endpoints | Coverage limits — report plainly |
