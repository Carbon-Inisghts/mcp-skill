# CarbonInsights — Dataset Catalog

> Datasets are **per API key**. Always call `list_endpoints` to see names, domains, and preferred tools for this user. **Do not guess or hardcode table names** — copy from `list_endpoints` or use domain tools that auto-resolve. Example names below are illustrations only (verify via `list_endpoints`).

## Power

| Dataset type | Example name | Preferred tool | Typical group_by |
|--------------|--------------|----------------|------------------|
| Daily power CO₂ | `power-emission-daily` | `analyze_power_emissions` | `country_code` |
| Generation / fuel mix + load | `power-gen-load-daily` | `analyze_fuel_switch` / `analyze_power_emissions` | `country_code` |
| Power / CO₂ forecast | `power-forecast-daily` | `analyze_forecast` | — |

**Demand read:** emissions / load / fossil generation ↑ → bullish; renewables ↑ → bearish (displacement); gas replacing coal lowers intensity — check `analyze_fuel_switch`. Forecasts are forward-looking and excluded from the realised composite.

## Industry

| Dataset type | Example name | Preferred tool | Typical group_by |
|--------------|--------------|----------------|------------------|
| Industry CO₂ (monthly allocated to days) | `industry-emission-daily` | `analyze_industry_emissions` | — |
| Industrial gas consumption | `gas-generation-daily` | `analyze_table` | `country_code` |
| Aggregate daily emissions | `emission-daily` | `analyze_table` | sector column if present |

**Demand read:** industry / industrial gas ↑ → bullish. Compare **whole-month totals**; need ≥2 complete months for a trend. Industrial gas is EU industry gas use, not power generation; recent days are often revised. `total_industry` excludes aviation.

## Aviation

| Dataset type | Example name | Preferred tool |
|--------------|--------------|----------------|
| Aviation CO₂ + flights | `aviation-emission-daily` | `analyze_aviation` |

**Demand read:** aviation ↑ → bullish, ↓ → bearish. Keep separate from industry.

## Maritime

| Dataset type | Example name | Preferred tool | Typical group_by |
|--------------|--------------|----------------|------------------|
| EU ETS-scope maritime emissions / distance by vessel type | `maritime-emission-daily` | `analyze_maritime` | vessel type |
| Voyage trip costs (if on key) | from `list_endpoints` | `analyze_maritime` | port / route |

**Demand read:** maritime ↑ → bullish. Never add the fleet total to the vessel types.

## Market & supply context

| Dataset type | Example name | Tool | Role |
|--------------|--------------|------|------|
| COT positioning | `cot-report` | `get_latest_snapshot` (latest week) · `analyze_table` (trend) | `bias_for: positioning` — shorts ↑ bearish / longs ↑ bullish, reported separately |
| Auction calendar | `eua-auction-calendar` | `get_supply_calendar` | Supply context — neutral |
| Auction results | `eua-auction-results` | `get_supply_calendar` · `analyze_table` | Volume / bids / cover neutral |
| Registry holdings | `eua-holdings` | `get_latest_snapshot` · `analyze_table` | Context — neutral |
| ETS balance / TNAC | `eu-ets-balance-yearly` | `get_latest_snapshot` · `analyze_table` | Context — neutral (yearly series do not vote) |

There is no regime, sentiment, or intraday signal product; `indicator_products` from `list_endpoints` is normally `[]`. EUA price / futures data is not licensed on this server — fetch it yourself if needed. Playbook: [domains/indicators.md](domains/indicators.md).

## Tool selection by question

| User asks | Tool |
|-----------|------|
| Finished brief | `build_intelligence_product` |
| Full desk | `multi_table_desk_briefing` |
| What moved / alerts | `desk_alert_scan` |
| 7d vs 28d | `get_recent_window_read` |
| Data freshness | `get_coverage_status` |
| Gas vs coal | `analyze_fuel_switch` |
| Aviation only | `analyze_aviation` |
| YoY / seasonality | `compare_yoy` / `get_seasonal_baseline` |
| Countries | `compare_countries` / `rank_countries` / `get_country_series` |
| Auctions / supply | `get_supply_calendar` |
| COT / registry | `get_latest_snapshot` / `analyze_table` |
| Chart data (exact points) | `get_chart_series` |
| Which dataset? | `suggest_dataset` / `list_endpoints` |
