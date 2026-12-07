# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-07T17:36:33+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-151.0 bps (z = -1.56)** · mean -76.9 · σ 47.6 · 90% range [-151.5, -10.9]
- Mean reversion: AR(1) φ=0.998 → half-life ≈ 1439 min
- Dislocations |z|>2: 5 events · P(convergence in 4h) = 100% · avg convergence +18.3 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.005, "-10min": -0.001, "-5min": 0.056, "+0min": 0.928, "+5min": -0.012, "+10min": 0.0, "+15min": -0.006}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 18 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.79** · avg |weekend move| 31 bps

## Funding
- Current +11.0% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~1.1% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._