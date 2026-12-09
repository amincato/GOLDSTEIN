# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-09T19:29:19+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-122.4 bps (z = -0.94)** · mean -77.8 · σ 47.5 · 90% range [-151.4, -11.2]
- Mean reversion: AR(1) φ=0.998 → half-life ≈ 1439 min
- Dislocations |z|>2: 6 events · P(convergence in 4h) = 100% · avg convergence +17.7 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.007, "-10min": -0.004, "-5min": 0.058, "+0min": 0.928, "+5min": -0.009, "+10min": -0.003, "+15min": -0.008}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 18 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.79** · avg |weekend move| 31 bps

## Funding
- Current +11.0% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~1.5% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._