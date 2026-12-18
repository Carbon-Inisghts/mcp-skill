# CarbonInsights MCP — Tools Reference

All **42** tools are **read-only** (Research Memory writes are scoped to your API key). Authentication is optional per call when OAuth, an `X-API-Key` header, or the stdio env token is configured — never paste a key into chat.

Table names below are placeholders: always copy exact names from `list_endpoints` for **this** key. Shared optional params on most analysis tools: `window` (e.g. `"7d"`, `"28d"`, `30`, `"2026-11-01..2026-12-01"`), `from` / `to` (ISO dates — only for explicit history), `limit`.

---

## Session init & discovery

### `get_analysis_rules`

CarbonInsights playbook for every MCP host: desk framing, knowledge essentials, profiles, resources, prompts, skill URL.

| When | **Session init step 1** — before the first data answer |
| Next | `list_endpoints` → `get_docs({ doc: "knowledge" })` → profile |

```json
{}
```

### `list_endpoints` ⭐

Discover **this** API key's data access. Returns `catalog[]` (endpoint, domain, `preferred_tool`, `how_to_use`), `by_domain`, `quick_start`, `discovery_workflow`, `indicator_products` (normally `[]`).

| When | **Session init step 2**, and whenever access may have changed |
| Never | Invent table names from memory, docs, or other clients |

```json
{}
```

### `list_tables`

Compact alias of `list_endpoints` (names, domains, preferred tools). Prefer `list_endpoints`.

### `verify_api_token`

Validate the token and list accessible endpoints. Use on first session or auth errors.

### `get_docs`

Fetch agent playbooks on any host (works even when `resources/list` is stale). Omit `doc` to list.

```json
{ "doc": "knowledge" }
```

Doc ids: `knowledge` · `profiles` · `research` · `research-memory` · `dashboard` · `llm-rules` · `indicators` (market context) · `ui-palette` · `analysis-guide` · `client-setup` · `skill`.

### `suggest_dataset`

Match a vague topic to the best **accessible** endpoint; returns `recommendation.how_to_use` + `discovery_workflow`.

```json
{ "topic": "power emissions" }
```

### `get_table_structure`

Column names and types for one table — only needed before custom `get_table_data` / `query_table` calls.

```json
{ "table": "<name from list_endpoints>" }
```

### `get_coverage_status`

Fast pre-flight: freshness, `last_date`, `row_count`, and failure reason for every accessible table (optional `tables` subset).

---

## Ultimate path

### `build_intelligence_product` ⭐⭐

Layer 6 orchestrator: coverage quality + computed trend classification + synchronized 7d/28d desk read + Research Engine + Research Memory (+ optional supply / dashboard) → one versioned product.

```json
{ "product": "trader_briefing", "window": "28d" }
```

| Param | Notes |
|-------|-------|
| `product` | `trader_briefing` (default) · `analyst_report` · `executive_insight` · `dashboard_pack` · `smart_alert` · `research_finding` |
| `question` / `hypothesis` | Optional research question |
| `table_a` / `table_b`, `metric_a` / `metric_b` | Optional research tables (auto-picked if omitted) |
| `research_window`, `memory_query`, `tables` | Research window, memory search, desk subset |
| `save`, `project_name`, `title`, `tags` | Persist finding (default `save: true`) |
| `include_supply` (default true), `include_dashboard` | Optional legs |

If `window_sensitive` is returned, report both the 7d and 28d readings.

---

## Desk (multi-endpoint)

### `multi_table_desk_briefing` ⭐

Full EUA fundamentals desk across every accessible endpoint (or a subset). Returns `unified_eua_read` (composite bullish / bearish / neutral **demand** read, withheld as `insufficient coverage` when too few endpoints answer), `desk_signals`, `dataset_summaries`, `signals_by_domain`, succeeded / skipped / failed endpoints.

```json
{}
```

```json
{ "window": "28d", "tables": ["<optional subset>"], "max_tables": 12 }
```

Do **not** answer full-desk questions from a single-table call. Comparison method: `split_half_within_window`.

### `get_recent_window_read`

One fundamentals read where every daily dataset uses identical synchronized windows (default 7v7d and 28v28d, `period_over_period`). Withholds bias as `insufficient coverage` when fewer than 3 signal families answer.

```json
{ "short_days": 7, "medium_days": 28 }
```

### `desk_alert_scan`

Scan all accessible endpoints for large % moves (default ≥10%). Returns ranked `alerts` (severity, EUA bias), `caution_alerts` (moves driven by incomplete / revised days — data-quality warnings, not structural moves), coverage, and `failed_tables[].error`.

```json
{ "threshold_pct": 10 }
```

### `explain_bias_conflicts`

Every raw signal that disagrees with the composite read, the window each used, and why it was kept or dropped (`window_conflict`, `method_conflict`). Supports `window`.

### `build_dashboard_bundle`

One-shot dashboard payload: deduped weighted bias, `canonical_scoreboard`, `charts[]`, coverage, `failed_tables[{table,domain,error}]`. Use `composite_bias` + `canonical_scoreboard` only; never invent points when `charts[].error` is set.

```json
{ "days": 14 }
```

### `get_dashboard_data`

Live dashboard payload as plain rows (`scoreboard_rows`, composite read, `coverage_rows`, `chart_series`). Default **28d** split-half window; pass `window` / `from` / `to` to override.

---

## Single-table analysis

### `analyze_table` ⭐

Primary single-table tool: executive summary, statistics (mean / min / max / median / trend per numeric column), group breakdown, `date_coverage`, sample rows.

```json
{ "table": "<name from list_endpoints>", "group_by": "country_code" }
```

| Param | Notes |
|-------|-------|
| `table` | Required — exact name from `list_endpoints` |
| `window` / `from` / `to` | Omit for the **latest** rows (default) |
| `limit` | Default 500 (10–1000) |
| `group_by`, `metrics` | Auto-detected if omitted |

### `executive_briefing`

Full analysis + polished briefing template (headline metrics, summary bullets, `required_output_format`). Best for stakeholder reports.

```json
{ "table": "<name from list_endpoints>" }
```

### `get_latest_snapshot`

Most recent rows (date desc, `rows` default 5, max 50) — latest COT week, last auction result, registry balance, or emissions day. For trend use `analyze_table` on the same table.

```json
{ "table": "<cot table from list_endpoints>", "rows": 1 }
```

---

## Domain presets

Auto-select the best matching accessible table (optional `table` override; shared `window`, `from`, `to`, `limit`, `group_by`).

| Tool | Domain | Notes |
|------|--------|-------|
| `analyze_power_emissions` | EU power CO₂ | Country rankings, fuel trends |
| `analyze_industry_emissions` | Industry CO₂ | Monthly totals allocated to days — compare whole months; excludes aviation |
| `analyze_aviation` | Aviation CO₂ + flights | Keep separate from industry |
| `analyze_maritime` | Maritime EU ETS emissions / costs | Never add the fleet total to vessel types |
| `analyze_forecast` | Power / CO₂ forecast | Forward outlook — not realised demand |
| `analyze_fuel_switch` | Gas vs coal generation | Merit-order shift and intensity implication |

---

## Comparisons & countries

| Tool | What | Key params |
|------|------|------------|
| `compare_periods` | Two explicit date ranges (reports `truncation_warning` at the 1000-row cap) | `table`, `period_a_from/to`, `period_b_from/to` |
| `compare_recent_weeks` | Last 7 days vs prior 7 | `table`, `end_date?` |
| `compare_yoy` | Latest N-day window vs same window a year earlier | `table`, `window_days` (default 7) |
| `get_seasonal_baseline` | Latest window vs same calendar period 1–3 years back | `table` or `domain`, `window_days` (28), `years` (3) |
| `rank_countries` | Country / segment ranking | `table`, `metric?`, `group_by?` |
| `compare_countries` | WoW + YoY by country, Europe total separate | `domain` (power / aviation / maritime / industry), `window_days`, `top_n` |
| `get_country_series` | One country's daily series | `country` (e.g. `"DE"`, `"Germany"`), `table` or `domain`, `window` / `days` |

```json
{
  "table": "<name from list_endpoints>",
  "period_a_from": "2026-11-01", "period_a_to": "2026-11-07",
  "period_b_from": "2026-11-08", "period_b_to": "2026-11-14"
}
```

---

## Supply & market context

### `get_supply_calendar`

Upcoming EUA auctions (date, volume, platform) beside recent auction results and cover ratios. Supply context — volume / bids are **neutral** for the demand read.

```json
{ "upcoming_limit": 10, "recent_limit": 10 }
```

COT positioning and registry / holdings / TNAC / balance tables: `get_latest_snapshot` (latest) and `analyze_table` (trend) on the exact names from `list_endpoints`. Positioning is `bias_for: positioning` (shorts ↑ bearish / longs ↑ bullish) and is reported separately; registry and balances are neutral context. There is no regime, sentiment, or intraday signal product — see [domains/indicators.md](domains/indicators.md).

---

## Charts

### `get_chart_series`

Downsampled time-series JSON — exact CarbonInsights points for charts, Canvas, or Mermaid.

```json
{ "table": "<name from list_endpoints>", "metric": "<column>", "days": 14, "max_points": 60 }
```

Params: `metric` or `metrics[]`, `window` / `from` / `to` / `days`, `group_by`, `max_points` (default 60).

---

## Raw data & export

| Tool | What | Notes |
|------|------|-------|
| `get_table_data` | Raw rows | `limit` (API default 1000, max 10000), `offset`, `sort`, `order`, `all`, `nocache` |
| `query_table` | Filters / grouping / aggregation applied **before** the row limit | `filters` (e.g. `{ "country_code": "DE" }`), `group_by`, `agg`, `metric`, `limit` (50), `scan_limit` |
| `export_csv` | RFC 4180 CSV + download link | `source`: `table` / `scoreboard` / `coverage`; `filters`, `columns`, `limit` |

For analysis questions prefer `analyze_table`.

---

## Research & intelligence

| Tool | What |
|------|------|
| `run_research_study` | 6-step Research Engine: planner → readiness → preparation → statistics (correlation, OLS, lead/lag, computed trend regimes, anomalies) → split-sample validation → verdict (`supported` / `refuted` / `inconclusive`). Params: `table_a`, `table_b?`, `metric_a/b?`, `window`, `max_lag` (7), `z_threshold` (2.0), `save`, `project_name`, `tags` |
| `classify_market_intelligence` | Computed trend classification per core domain (e.g. `rising_low_vol`) from fundamentals, z-score anomalies, forecast accuracy (bias / MAE), data-quality readiness, confidence. An overlay — not a price forecast or indicator product |
| `save_research_finding` | Persist a versioned finding (`title`, `verdict`, `summary`, `confidence?`, `limitations?`, `evidence_refs?`, `tags?`) |
| `search_research_memory` | Search findings by `query`, `tag`, `verdict`, `table` |
| `revalidate_research_finding` | Re-run a stored finding on fresh data (`finding_id`, `window?`) and record a new version |
| `get_research_memory_status` | Which memory backend is active, tenant scope for this key, totals |

A direction claim passes only when the sign matches **and** the relationship is meaningful (significant or |r| ≥ 0.2). Report `claim_checks`, sample size, and limitations — not only the verdict. Research Memory is private to each API key.

---

## Tool workflow summary

| Goal | Tool |
|------|------|
| Session init | `get_analysis_rules` → `list_endpoints` → `get_docs({doc:"knowledge"})` |
| **Finished product** | **`build_intelligence_product`** |
| **Full EUA desk** | **`multi_table_desk_briefing`** |
| 7d vs 28d consistency | `get_recent_window_read` (+ `explain_bias_conflicts`) |
| What moved | `desk_alert_scan` |
| Data freshness | `get_coverage_status` |
| Pick a dataset | `suggest_dataset` |
| Single table | `analyze_table` / `executive_briefing` |
| Domain deep-dive | `analyze_power_emissions` / `analyze_industry_emissions` / `analyze_aviation` / `analyze_maritime` / `analyze_forecast` / `analyze_fuel_switch` |
| Periods / countries | `compare_periods` / `compare_recent_weeks` / `compare_yoy` / `compare_countries` / `rank_countries` / `get_country_series` |
| Seasonality | `get_seasonal_baseline` |
| Auctions & supply | `get_supply_calendar` |
| COT positioning / registry | `get_latest_snapshot` / `analyze_table` on the `list_endpoints` table |
| Charts / dashboards | `get_chart_series` / `build_dashboard_bundle` / `get_dashboard_data` |
| Raw / filtered / CSV | `get_table_data` / `query_table` / `export_csv` |
| Hypothesis testing | `run_research_study` |
| Prior findings | `search_research_memory` → `revalidate_research_finding` |
| Anomalies / trend classification / quality | `classify_market_intelligence` |

EUA prices, futures, and news are not returned by any tool (`403 PRICE_DATA_NOT_LICENSED`). Fetch them yourself if needed — see [persona-and-rules.md](persona-and-rules.md#external-data-your-own-tools).

See [domains/indicators.md](domains/indicators.md) and [ui-palette.md](ui-palette.md).
