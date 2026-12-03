# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-03T05:40:01+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-95.9 bps (z = -0.42)** · mean -75.8 · σ 47.6 · 90% range [-151.6, -10.7]
- Mean reversion: AR(1) φ=0.998 → half-life ≈ 1458 min

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.007, "-10min": 0.0, "-5min": 0.054, "+0min": 0.926, "+5min": -0.016, "+10min": 0.002, "+15min": -0.008}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 17 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.70** · avg |weekend move| 27 bps

## Funding
- Current -1.4% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~0.2% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._