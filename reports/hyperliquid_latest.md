# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-17T11:57:44+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-101.9 bps (z = -0.48)** · mean -79.4 · σ 46.7 · 90% range [-151.1, -11.7]
- Mean reversion: AR(1) φ=0.997 → half-life ≈ 1354 min
- Dislocations |z|>2: 8 events · P(convergence in 4h) = 88% · avg convergence +10.5 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.009, "-10min": -0.004, "-5min": 0.057, "+0min": 0.928, "+5min": -0.007, "+10min": -0.003, "+15min": -0.012}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 19 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.80** · avg |weekend move| 31 bps

## Funding
- Current +10.4% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~1.3% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._