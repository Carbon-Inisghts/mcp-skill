# EUA Fundamental Reasoning — External Research Validation

CarbonInsights desk rules (allowance demand → `eua_bias`) align with EU ETS market structure and peer-reviewed / industry literature. Use this when explaining **why** a signal is labelled bullish or bearish.

> `eua_bias` describes **allowance-demand direction**, not EUA price. Price can diverge short-term (positioning, policy, liquidity). This MCP returns no price data — if you bring in a price, fetch it yourself and label it separately.

---

## Core law (validated)

**Higher emissions / compliance demand → bullish allowance demand. Lower emissions / demand → bearish.**

| Source | Finding |
|--------|---------|
| [European Commission — About the EU ETS](https://climate.ec.europa.eu/eu-action/carbon-markets/about-eu-ets_en) | Cap-and-trade: declining cap; operators surrender allowances equal to verified emissions, so emissions drive allowance demand. |
| [ABN AMRO Carbon Market Strategist (2026)](https://www.abnamro.com/research/en/our-research/carbon-market-strategist-supply-uncertainty-and-weaker-demand-reshape-carbon) | Weaker emissions **demand** outlook contributed to softer EUA prices; traders cut longs as demand expectations fell. |
| [ETC/EIONET ETS Report 2025](https://www.eionet.europa.eu/etcs/etc-cm/products/etc-cm-report-2025-06/) | Verified emissions vs allowance supply balance drives market tightness; power-sector decarbonisation reduced emissions. |

**Desk rule:** Power / industry / aviation / maritime **emissions ↑** → **Bullish** demand. **Emissions ↓** → **Bearish** demand (subject to the small-move noise floor).

---

## Power load ↑ → bullish

| Source | Finding |
|--------|---------|
| [Eslahi et al. — electricity demand & EUA (Ecological Economics, 2023)](https://ideas.repec.org/a/eee/ecolec/v214y2023ics0921800923002483.html) | Electricity demand among the most important predictors of EUA prices across EU ETS phases. |
| [Erasmus MSc thesis — demand drivers Phase IV](https://thesis.eur.nl/pub/69970/Master-Thesis-526197-.pdf) | Higher electricity demand → more fossil dispatch → more allowance demand. |

**Desk rule:** Load ↑ → **Bullish** demand.

---

## Solar / renewables ↑ → bearish (displacement)

| Source | Finding |
|--------|---------|
| [ScienceDirect — EU ETS & renewables (2025)](https://www.sciencedirect.com/science/article/abs/pii/S014098832500475X) | EU ETS increased renewable share and reduced fossil share in the electricity mix. |
| [Renewable Energy Institute column (2024)](https://www.renewable-ei.org/en/activities/column/REupdate/20241219.php) | Higher RE + nuclear output **reduces fossil generation**, lowering **demand for emission allowances**. |
| [Eurelectric — What is an ETS?](https://www.eurelectric.org/in-detail/what-is-an-emission-trading-system/) | Merit order ranks renewables first; wind / solar displace fossil hours → lower power-sector emissions. |

**Desk rule:** Solar ↑ → raw metric **+**, demand direction **Bearish**. Show both columns.

---

## Fossil gas / coal generation ↑ → bullish (with fuel-switch nuance)

| Source | Finding |
|--------|---------|
| [Cambridge EPRG — fuel switching & merit order](https://www.jbs.cam.ac.uk/wp-content/uploads/2023/12/eprg-wp1107.pdf) | Carbon + fuel prices determine coal vs gas merit-order switch; switching changes emissions and allowance demand. |
| [KU Leuven — Fuel switching in EU ETS](https://www.mech.kuleuven.be/en/tme/research/energy_environment/pdf/WPEN2007-04) | Coal→gas switch **lowers** emissions per MWh. |
| [Montel — Carbon prices & merit order](https://montel.energy/resources/blog/how-carbon-prices-shape-power-markets) | Higher carbon costs push coal down the merit order; gas vs coal breakeven drives dispatch. |

**Desk rule:** Fossil generation ↑ (absolute) → **Bullish** demand.

**Nuance:** Gas **replacing** coal can lower net emissions (bearish demand). Use `analyze_fuel_switch` — don't score gas and coal rows in isolation for a fuel-switch question.

---

## Aviation / maritime ↑ → bullish

| Source | Finding |
|--------|---------|
| [European Commission — Aviation allocation](https://climate.ec.europa.eu/eu-action/carbon-markets/eu-emissions-trading-system-eu-ets/free-allocation/allocation-aviation-sector_en) | Aviation operators surrender allowances for verified CO₂. |
| [EASA — EU ETS aviation](https://www.easa.europa.eu/en/domains/environment/eaer/market-based-measures/eu-emissions-trading-system) | Higher aviation activity increases EUA purchases. |
| [Transport & Environment ETS Report 2026](https://uploads.transportenvironment.org/production/files/TE-ETS-Report-2026_08.05.2026.pdf) | Aviation exceeds sector cap → net importer of general EUAs. |

**Desk rule:** Aviation or maritime emissions ↑ → **Bullish**; ↓ → **Bearish**. Keep both separate from industry.

---

## Forward CO₂ forecast ↑ → bullish

| Source | Finding |
|--------|---------|
| ABN AMRO / BNEF demand projections (2026 outlook) | Forward emissions trajectory is a primary driver of medium-term allowance demand. |
| EC ETS cap trajectory | Expected compliance needs vs cap set market balance. |

**Desk rule:** Forecast CO₂ ↑ → **Bullish**, ↓ → **Bearish** — a forward outlook, excluded from the realised-demand composite.

---

## COT / positioning — separate from emissions demand

| Source | Finding |
|--------|---------|
| [Homaio — COT in EU ETS](https://www.homaio.com/post/what-is-the-commitment-of-traders-report-in-the-eu-ets) | Weekly positioning report; net long / short reflects market positioning. |
| [Homaio — COT & EUA prices 2024](https://www.homaio.com/post/the-commitment-of-traders-report-and-eua-prices-in-2024) | Investment-fund net shorts coincided with price declines; short covering with rebounds. |

**Desk rule:** `bias_for: positioning` — shorts ↑ bearish / longs ↑ bullish, reported in its own block, never merged into the emissions-demand composite.

---

## Supply context — neutral

Auction volume / bids / cover, TNAC, MSR, free allocation, registry holdings, and outages shape the market balance but are **not emissions demand** — label them neutral context (`get_supply_calendar`, `get_latest_snapshot`).

---

## Known limitations (state in desk answers)

1. **Fundamentals ≠ price short-term** — policy (MSR, ETS review), liquidity, and positioning can move EUA against the demand trend ([ABN AMRO 2026](https://www.abnamro.com/research/en/our-research/carbon-market-strategist-supply-uncertainty-and-weaker-demand-reshape-carbon)).
2. **Fuel switch** — gas↑ coal↓ can lower net emissions; use `analyze_fuel_switch`.
3. **Industry** — monthly totals allocated to days; compare whole months.
4. **CarbonInsights figures** come from MCP tool output for this user; external research validates the **logic**, not specific numbers.

---

## Scoreboard mistakes

| Row | Wrong | Correct | Why |
|-----|-------|---------|-----|
| Emissions +5% | Bearish | **Bullish** | More allowances must be surrendered ([EC ETS](https://climate.ec.europa.eu/eu-action/carbon-markets/about-eu-ets_en)) |
| Solar +19% | Bullish | **Bearish** demand (Δ +19%) | RE displaces fossil ([REI 2024](https://www.renewable-ei.org/en/activities/column/REupdate/20241219.php)) |
| Aviation −13% | Bullish | **Bearish** | Fewer aviation EUAs required ([EASA](https://www.easa.europa.eu/en/domains/environment/eaer/market-based-measures/eu-emissions-trading-system)) |
| Auction volume +30% | Bearish | **Neutral** | Supply activity, not demand |

Use `eua_bias` + `eua_bias_rule` from tool output — do not relabel.
