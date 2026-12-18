# Maritime Domain — EU ETS

## Datasets (discover via `list_endpoints`)

- EU ETS-scope maritime emissions and distance by vessel type, with a fleet total (e.g. `maritime-emission-daily`)
- Voyage-level emissions / EU ETS trip costs, where enabled on the key

Example names are illustrations — use `analyze_maritime({})` to auto-select from accessible maritime tables.

## Tools

| Question | Tool |
|----------|------|
| Maritime analysis | `analyze_maritime` |
| Port / vessel-type ranking | `analyze_maritime` with `group_by` |
| Country movers | `compare_countries({ domain: "maritime" })` |
| Alert on emissions spike | `desk_alert_scan` |

## EUA demand linkage

| Signal | Demand direction |
|--------|------------------|
| Maritime emissions ↑ / ↓ | Bullish / bearish |
| EU ETS-scope distance ↑ | Bullish (more covered activity) |
| Trip compliance costs ↑ | Reflects higher covered emissions — bullish demand |

## Presentation

Rank top departure ports or vessel types. Never add the fleet total to vessel types. Cite `date_coverage` — maritime windows can be short; say so.
