# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-30T13:13:28+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-72.9 bps (z = +0.17)** · mean -80.5 · σ 45.4 · 90% range [-150.7, -12.2]
- Mean reversion: AR(1) φ=0.997 → half-life ≈ 1266 min
- Dislocations |z|>2: 18 events · P(convergence in 4h) = 83% · avg convergence +7.0 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.008, "-10min": -0.005, "-5min": 0.057, "+0min": 0.926, "+5min": -0.008, "+10min": -0.003, "+15min": -0.01}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 20 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.80** · avg |weekend move| 30 bps

## Funding
- Current +2.3% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~0.4% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._