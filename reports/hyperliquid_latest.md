# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-08T17:14:35+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-110.7 bps (z = -0.70)** · mean -77.4 · σ 47.6 · 90% range [-151.4, -11.1]
- Mean reversion: AR(1) φ=0.998 → half-life ≈ 1442 min
- Dislocations |z|>2: 6 events · P(convergence in 4h) = 100% · avg convergence +17.7 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.005, "-10min": -0.002, "-5min": 0.056, "+0min": 0.928, "+5min": -0.012, "+10min": -0.001, "+15min": -0.006}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 18 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.79** · avg |weekend move| 31 bps

## Funding
- Current +11.0% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~0.3% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._