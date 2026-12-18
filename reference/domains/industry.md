# Industry & Aviation Domain

## Datasets (discover via `list_endpoints`)

- Industry CO₂ — monthly totals allocated to days (e.g. `industry-emission-daily`)
- Industrial gas consumption (e.g. `gas-generation-daily`)
- Aggregate daily emissions (e.g. `emission-daily`)
- Aviation emissions and flights (e.g. `aviation-emission-daily`)

Example names are illustrations — use `analyze_industry_emissions`, `analyze_aviation`, or `suggest_dataset`.

## Tools

| Question | Tool |
|----------|------|
| Industry trend | `analyze_industry_emissions` |
| Month-over-month / YoY | `compare_periods` on whole months · `compare_yoy` |
| Aviation | `analyze_aviation` · `compare_countries({ domain: "aviation" })` |
| Sector deep-dive | `analyze_table` with `group_by` if available |

## Industry methodology (repeat to users)

- Industry emissions are reported **monthly**; the daily endpoint allocates monthly totals across calendar days.
- Short months (e.g. February) can show higher daily averages without any activity change.
- Compare **whole-month totals**; require **≥2 complete months** for a trend (`insufficient_complete_months` otherwise).
- `total_industry` excludes aviation. Industrial gas is EU industry gas use, not power generation; recent days are often revised.

## EUA demand linkage

| Signal | Demand direction |
|--------|------------------|
| Industry emissions ↑ / ↓ | Bullish / bearish |
| Industrial gas consumption ↑ / ↓ | Bullish / bearish |
| Aviation emissions ↑ / ↓ | Bullish / bearish |

## Presentation

Keep aviation separate from stationary industry. Cite flight counts alongside CO₂. Treat `caution_alerts` on industrial gas as data-quality warnings.
