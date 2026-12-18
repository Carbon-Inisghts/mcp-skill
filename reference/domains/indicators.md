# Market Context — positioning · auctions · supply

Profile id `indicators` · doc `carboninsights://docs/indicators` · prompt `indicator-signals-desk`

CarbonInsights is **fundamentals-first**. There is **no regime, sentiment, or intraday signal product** — don't describe, request, or invent one. `list_endpoints` normally returns `indicator_products: []`; if a key ever returns entries, use `get_latest_snapshot` on those exact names.

Market context comes from data tables on the key and is reported **separately** from the emissions-demand read.

> **Never hardcode table names.** Use `list_endpoints` for this API key; names below are examples to verify.

## What exists

| Context | Example endpoint (verify) | Tool | Bias role |
|---------|---------------------------|------|-----------|
| COT positioning | `cot-report` | `get_latest_snapshot` (latest week) · `analyze_table` (trend) | `bias_for: positioning` — shorts ↑ bearish · longs ↑ bullish |
| Auction calendar | `eua-auction-calendar` | `get_supply_calendar` | Supply context — neutral |
| Auction results | `eua-auction-results` | `get_supply_calendar` · `analyze_table` | Volume / bids neutral |
| Registry / holdings / balances | `eua-holdings`, `eu-ets-balance-yearly`, TNAC tables | `get_latest_snapshot` · `analyze_table` | Context — neutral |
| Anomaly-led alerts | all fundamentals | `build_intelligence_product({product:"smart_alert"})` · `desk_alert_scan` | Per signal |

COT is released Wednesday mornings and refers to the prior Friday — state the report date.

## Workflow

1. `list_endpoints` → pick COT / auction / registry tables by exact name
2. `get_supply_calendar({})` — upcoming auctions + latest results
3. `get_latest_snapshot({ table, rows: 1 })` on COT; `analyze_table` for its trend
4. `multi_table_desk_briefing({})` — demand-side read
5. Present market context in its own section; flag where positioning diverges from fundamentals

Format with [ui-palette.md](../ui-palette.md). EUA **bias** from desk tools means **allowance demand**, not price.

## Don't

- Claim regime, sentiment, intraday, or "ML signal" outputs
- Publish hit rates, thresholds, model types, or feature lists
- Merge positioning or supply into the emissions-demand composite
- Quote EUA prices from memory — if needed, fetch them yourself, label source + timestamp, keep them separate

*Source: CarbonInsights.*
