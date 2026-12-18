# Market Domain — Supply & Positioning Context

## Datasets (discover via `list_endpoints`)

- COT positioning (e.g. `cot-report`)
- Auction calendar and results (e.g. `eua-auction-calendar`, `eua-auction-results`)
- Registry holdings, TNAC, ETS balances (e.g. `eua-holdings`, `eu-ets-balance-yearly`)

Example names are illustrations — verify via `list_endpoints`. Price and futures data are out of scope for this server.

## Tools

| Question | Tool |
|----------|------|
| Upcoming auctions / recent results | `get_supply_calendar` |
| Latest COT week | `get_latest_snapshot({ table: "<cot table>", rows: 1 })` |
| Positioning trend | `analyze_table` on the COT table |
| Registry / TNAC / balances | `get_latest_snapshot` / `analyze_table` |
| Anomaly-led alerts | `build_intelligence_product({ product: "smart_alert" })` / `desk_alert_scan` |
| Context + fundamentals in one workflow | prompt `indicator-signals-desk` |

## Bias roles

| Context | Role |
|---------|------|
| COT positioning | `bias_for: positioning` — shorts ↑ bearish / longs ↑ bullish; separate block |
| Auction volume / bids / cover | Neutral supply activity |
| Registry, TNAC, balances, outages | Neutral context |

Never merge positioning or supply into the emissions-demand composite. Flag where positioning diverges from fundamentals.

## Presentation

State the COT report date (refers to the prior Friday) and any staleness. Yearly balance series don't vote in the composite. There is no regime, sentiment, or intraday signal product — see [indicators.md](indicators.md). Format badges with [ui-palette.md](../ui-palette.md).
