# Power Domain — Trader Interpretation

## Datasets (discover via `list_endpoints`)

- Daily power CO₂ by country (e.g. `power-emission-daily`)
- Generation by fuel + load (e.g. `power-gen-load-daily`)
- Power and CO₂ forecasts (e.g. `power-forecast-daily`)

Example names are illustrations — use `suggest_dataset({ topic: "power emissions" })` or `analyze_power_emissions({})` to auto-select from accessible tables.

## Tools

| Question | Tool |
|----------|------|
| Power emissions trend | `analyze_power_emissions` |
| Gas vs coal switch | `analyze_fuel_switch` |
| Country movers (WoW + YoY) | `compare_countries({ domain: "power" })` |
| Country ranking | `rank_countries` |
| One country | `get_country_series({ country: "DE", domain: "power" })` |
| Seasonality | `get_seasonal_baseline({ domain: "power" })` |
| Forward outlook | `analyze_forecast` |
| Chart series | `get_chart_series` |

## EUA demand linkage

| Signal | Demand direction |
|--------|------------------|
| Power emissions ↑ / ↓ | Bullish / bearish |
| Load ↑ / ↓ | Bullish / bearish |
| Fossil generation (gas, coal, lignite) ↑ | Bullish |
| Solar / wind / hydro / nuclear ↑ | Bearish (displaces fossil; raw Δ is +) |
| Coal → gas switch | Lower CO₂ per MWh → bearish intensity — check `analyze_fuel_switch` |
| CO₂ forecast ↑ | Bullish (forward, not realised) |

## Presentation

Lead with country breakdown (DE, PL, FR, IT, ES) from tool output. Chart: emissions line + fuel-mix grouped bar. Show Δ metric and demand direction separately; state `date_coverage` and country coverage gaps.
