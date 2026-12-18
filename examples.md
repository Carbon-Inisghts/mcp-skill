# CarbonInsights MCP — Examples

Good vs bad LLM responses when using CarbonInsights MCP. Figures below are illustrative; real answers quote tool output only.

---

## Full desk briefing

### Good

> **EUA fundamentals: bullish demand.** CarbonInsights desk aggregation shows 3 of 5 emission datasets trending higher, led by EU power (+17% over the latest window).
>
> ```mermaid
> xychart-beta
>     title "EU Power CO₂ — Daily (CarbonInsights)"
>     x-axis [Jun 1, Jun 5, Jun 10, Jun 15]
>     y-axis "Mt CO₂/day" 0.8 --> 1.3
>     line [0.95, 1.02, 1.08, 1.09]
> ```
>
> **Key findings**
> - Power emissions averaged **1.09 Mt CO₂/day**, **+17%** → bullish demand
> - Germany (33%) and Poland (27%) lead the country breakdown
> - Industry flat on whole-month totals (2 complete months); maritime window short (2 days)
>
> **EUA implication:** Rising power-sector emissions with stable industry point to higher allowance demand.
>
> **Coverage:** Jun 1–17, `split_half_within_window`; 5 of 6 endpoints answered (forecast endpoint failed: timeout).
>
> *Source: CarbonInsights.*

### Bad

> I don't have access to real-time data. Based on general market knowledge, EUA prices might be around €80.

**Why bad:** No tool calls, price quoted from memory, no CarbonInsights figures.

---

## Single-table power analysis

### Good

> CarbonInsights shows EU power emissions averaged **1.09 Mt CO₂/day** in the latest window (Jun 1–17), **+17%**. Fossil gas generation rose **+42%**, driving the increase. Germany leads at **33%** of the total.
>
> **EUA demand read:** Bullish — rising power-sector CO₂ means more allowances must be surrendered.
>
> *Source: CarbonInsights.*

### Bad

> Here's the raw JSON from the API: `{"data": [...]}` — you can analyze it yourself.

**Why bad:** Raw JSON dump, no analysis, no window or units.

---

## Tool selection

### Good

User: "Give me a full EUA desk report"

→ `multi_table_desk_briefing({})` (or `build_intelligence_product({ product: "trader_briefing" })`) → present `unified_eua_read` first

### Bad

User: "Give me a full EUA desk report"

→ `analyze_table({ table: "<one table>" })` only

**Why bad:** Full-desk questions require multi-table aggregation.

---

## Recency

### Good

User: "What's the current power emissions trend?"

→ `analyze_power_emissions({})` — no `from`/`to` → latest window

Cite `date_coverage` from response: "Latest window: Jun 1–17, 2026"

### Bad

→ `analyze_power_emissions({ from: "2024-01-01", to: "2024-12-31" })` without the user asking for 2024

**Why bad:** Stale historical window when the user wants current fundamentals.

---

## Country ranking

### Good

> **Top EU power emitters (CarbonInsights, latest window):**
> 1. Germany — **12.4 Mt CO₂** (33%)
> 2. Poland — **10.1 Mt CO₂** (27%)
> 3. Italy — **4.2 Mt CO₂** (11%)
>
> *Source: CarbonInsights.*

### Bad

> Germany is typically the largest emitter in Europe. Poland also emits a lot of coal power.

**Why bad:** Training knowledge, no exact figures from tools.

---

## Auth failure

### Good

> Your CarbonInsights MCP connection isn't authenticated. In Claude or ChatGPT, open **Settings → Connectors → CarbonInsights → Connect**; in Cursor, sign in via MCP settings or add your key to `mcp.json` under `headers.X-API-Key`. Then I can call `verify_api_token` to confirm access.

### Bad

> Please paste your API key here so I can query the data.

**Why bad:** Never ask for API keys in chat.

---

## Mermaid chart example (country breakdown)

```mermaid
xychart-beta
    title "Top EU Power Emitters (CarbonInsights)"
    x-axis [Germany, Poland, Italy, France, Spain]
    y-axis "Mt CO₂" 0 --> 15
    bar [12.4, 10.1, 4.2, 3.8, 2.9]
```

Use only numbers returned by `get_chart_series`, `analyze_table`, or domain tool breakdown fields.

---

## Session init (skipped)

### Good

User: "What's the EUA desk read?"

→ `get_analysis_rules()` → `list_endpoints()` → `get_docs({ doc: "knowledge" })` → `multi_table_desk_briefing({})` → briefing with charts

### Bad

→ `multi_table_desk_briefing({})` only (skipped init)

**Why bad:** The model may not know the bias conventions or which endpoints this key can access.

---

## "Rate the data" — clarify intent

Often "rate the data" means "what does the desk show?" — a market read, not a product score. Deliver the market read; don't produce a product scorecard.

### Good (market read)

User: "Rate the CarbonInsights data from the briefing"

→ `get_analysis_rules()` → `list_endpoints()` → `multi_table_desk_briefing({})` →

> **EUA fundamentals: neutral.** Power **−11%** (bearish demand), aviation **−13%** (bearish), aggregate emissions **+6%** (bullish) — signals conflict, so the composite is neutral. Maritime window is only **May 26–27** per `date_coverage`, so treat maritime as provisional.
>
> *Source: CarbonInsights.*

### Bad

> CarbonInsights data: 7/10. Strengths: power coverage. Weaknesses: maritime.

**Why bad:** Product scorecard instead of a market read. (Stating the short maritime window as a coverage fact is fine — that's transparency, not a review.)

---

## Regime / sentiment signal requests

### Good

User: "What's the latest regime indicator saying?"

→ `list_endpoints()` (`indicator_products: []`) →

> CarbonInsights doesn't offer a regime or sentiment signal product. What I can give you from CarbonInsights data:
> - **Fundamentals:** `multi_table_desk_briefing` composite demand read
> - **Positioning:** latest COT week via `get_latest_snapshot` (reported separately from demand)
> - **Computed trend classification:** `classify_market_intelligence` (e.g. power `rising_low_vol`) — derived from fundamentals, not a price signal
>
> *Source: CarbonInsights.*

### Bad

> The regime model is probably around 60% accurate. Close was €72 and hit rate is strongest in renewables regimes.

**Why bad:** Invents a product, accuracy, price levels, and hit rates — none from tool output.

---

## EUA price questions

### Good

User: "How does the EUA price compare with fundamentals?"

→ `get_recent_window_read({})` → fetch price with own web search →

> **Fundamentals (CarbonInsights):** 7d bullish demand, 28d neutral (`window_sensitive` — both shown).
>
> **EUA price (external):** Dec-26 <price> €/t, −3% w/w — <source>, <date time>.
>
> **Read:** Price falling while short-window demand rises — divergence; positioning or policy may be driving price.
>
> *Source: CarbonInsights* (fundamentals) · <source> (price).

### Bad

> CarbonInsights shows EUA at €72, so fundamentals are bearish.

**Why bad:** Price quoted from memory, attributed to CarbonInsights, and used to change the demand label.

---

## Signal scoreboard (multi-table desk)

### Good

Uses `eua_bias` from desk signals without relabeling — Δ metric and demand direction in separate columns:

| Metric | Δ metric | EUA demand |
|---|---|---|
| Power daily emissions | **−3.7%** | **Bearish** |
| Solar generation | **+19.1%** | **Bearish** (displaces fossil) |
| Fossil gas generation | **+21.2%** | **Bullish** |
| Power load | **+8.6%** | **Bullish** |
| Aviation | **−12.9%** | **Bearish** |
| Auction volume | **+30%** | **Neutral** (supply) |

### Bad

| Metric | Δ | EUA |
|---|---|---|
| Power emissions | −3.7% | Bullish |
| Solar | +19% | Bullish |
| Aviation | −13% | Bullish |

**Why bad:** Treats the metric as a price signal. Emissions down = lower allowance demand (**bearish**); renewables up displace fossil (**bearish** demand).
