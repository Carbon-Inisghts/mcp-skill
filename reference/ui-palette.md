# CarbonInsights UI Response Palette

**Match the CarbonInsights webapp dashboard** when formatting trader-facing answers,
Mermaid charts, HTML artifacts, and Cursor Canvases. Tokens mirror the webapp theme
(light / dark).

Do **not** invent a second palette. Prefer MCP resource `carboninsights://docs/ui-palette`
or `get_docs({ doc: "ui-palette" })`.

## Brand tokens (webapp `--ci-*`)

| Token | Light (`:root`) | Dark (`.dark`) | Use |
|-------|-----------------|----------------|-----|
| `--ci-primary` / `--ci-green` | `#2FAA50` | `#3DC85F` | Brand green, power, bullish |
| `--ci-secondary` | `#76f549` | `#86efac` | Highlights |
| `--ci-tertiary` | `#1480cf` | `#38bdf8` | Info, links |
| `--ci-accent` | `#d97706` | `#f59e0b` | Aviation, warnings |
| `--ci-dark` | `#2c3e50` | `#94a3b8` | Industry |
| `--ci-muted` | `#64748b` | `#94a3b8` | Secondary labels |
| `--ci-red` | `#dc2626` | `#ef4444` | Bearish / down |
| `--ci-text` | `#0f172a` | `#f1f5f9` | Body |
| `--ci-background` | `#ffffff` | `#0f172a` | Chart canvas |
| `--ci-tealDark` | `#0d9488` | `#2dd4bf` | Maritime |
| `--ci-purple` | `#7c3aed` | `#a78bfa` | Series 5 |

## Directional signals

| Signal | Label | Light → Dark |
|--------|-------|--------------|
| Up / + | **+X%** | `#2FAA50` → `#3DC85F` |
| Down / − | **−X%** | `#dc2626` → `#ef4444` |
| EUA bullish | **BULLISH** | Brand green (allowance **demand** ↑) |
| EUA bearish | **BEARISH** | Brand red (allowance **demand** ↓) |
| Neutral | **→ Neutral** | Amber `#d97706` / `#f59e0b` or muted |

Keep **Δ metric** and **EUA bias** in separate columns — e.g. solar **+19%** (green Δ) is **BEARISH** demand (red pill). EUA bias = allowance demand, not price.

## Sector colors

| Sector | Light | Dark |
|--------|-------|------|
| Power | `#2FAA50` | `#3DC85F` |
| Industry | `#2c3e50` | `#94a3b8` |
| Aviation | `#d97706` | `#f59e0b` |
| Maritime | `#0d9488` | `#2dd4bf` |

## Chart series (order)

1. `#3b82f6` · 2. `#2FAA50` · 3. `#f59e0b` · 4. `#ef4444` · 5. `#8b5cf6`

## Supply deltas (scenario / balance)

| Direction | Light | Dark |
|-----------|-------|------|
| Tightening | `#dc2626` | `#f87171` |
| Loosening | `#2FAA50` | `#3DC85F` |

## Agent layout

1. Headline (composite bias + window)
2. Signal badges (webapp colors only — never legacy newsletter navy / old greens)
3. 1–3 charts from tool points
4. Scoreboard (Δ | EUA bias)
5. `*Source: CarbonInsights.*` with the date window

Never invent hit rates, model types, thresholds, or price levels.

## MCP resource

Server injects this palette at `carboninsights://docs/ui-palette`.
