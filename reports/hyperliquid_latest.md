# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-16T16:21:23+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-80.4 bps (z = -0.03)** · mean -79.2 · σ 46.9 · 90% range [-151.1, -11.7]
- Mean reversion: AR(1) φ=0.997 → half-life ≈ 1364 min
- Dislocations |z|>2: 6 events · P(convergence in 4h) = 100% · avg convergence +14.2 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.008, "-10min": -0.003, "-5min": 0.056, "+0min": 0.928, "+5min": -0.007, "+10min": -0.002, "+15min": -0.011}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 19 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.80** · avg |weekend move| 31 bps

## Funding
- Current +6.1% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~1.3% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._