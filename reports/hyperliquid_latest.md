# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-18T11:39:50+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-101.1 bps (z = -0.46)** · mean -79.5 · σ 46.6 · 90% range [-151.0, -11.8]
- Mean reversion: AR(1) φ=0.997 → half-life ≈ 1340 min
- Dislocations |z|>2: 10 events · P(convergence in 4h) = 70% · avg convergence +7.8 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.008, "-10min": -0.005, "-5min": 0.057, "+0min": 0.928, "+5min": -0.007, "+10min": -0.004, "+15min": -0.011}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 19 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.80** · avg |weekend move| 31 bps

## Funding
- Current +11.0% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~1.4% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._