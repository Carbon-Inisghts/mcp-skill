# Daily EUA Desk Brief — Template

Use MCP prompt: `morning-desk-note` (or `build_intelligence_product({ product: "trader_briefing" })` for a finished product).

## Tools to call (in order)

1. `desk_alert_scan({ threshold_pct: 10 })`
2. `multi_table_desk_briefing({})`
3. `get_recent_window_read({})` — 7d vs 28d consistency
4. `get_chart_series` × 2–3 — `table` and `metric` from `list_endpoints` / tool output
5. Optional: `get_supply_calendar({})` for this week's auctions

## Output structure

```markdown
## [Headline — composite EUA demand bias + key alert]

### Alerts (≥10% moves)
| Table | Metric | Δ metric | EUA demand direction |
|---|---|---|---|
Caution alerts (incomplete / revised days): [list, or "none"]

[Chart: alert bar chart or top series line from get_chart_series]

### Fundamentals
- Composite: [bullish / bearish / neutral / insufficient coverage]
- Power: [figure, window]
- Industry (whole months) / aviation: [figure, window]
- Maritime: [figure, window]

### 7d vs 28d
- [aligned / window_sensitive — report both readings]

### Supply & positioning (context)
- Auctions this week: [from get_supply_calendar]
- COT: [latest week, report date] — reported separately from demand

### EUA price (optional, external)
- [price + source + timestamp, fetched with your own tools — or omit]

### EUA demand implication
[Data-grounded read — 2–3 sentences]

### Coverage
[date_coverage, comparison_method, failed / skipped endpoints]

*Source: CarbonInsights.* [+ external price source if used]
```

## Rules

- CarbonInsights figures from tools only; any external price is fetched live, labelled, and kept in its own section
- Default to **latest dates** — omit `from`/`to` unless the user asks for history
- Always include 1–3 charts from tool points
- State coverage and data-quality notes plainly
