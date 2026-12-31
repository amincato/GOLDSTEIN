# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-31T13:31:32+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-83.6 bps (z = -0.07)** · mean -80.4 · σ 45.2 · 90% range [-150.6, -12.4]
- Mean reversion: AR(1) φ=0.997 → half-life ≈ 1252 min
- Dislocations |z|>2: 19 events · P(convergence in 4h) = 84% · avg convergence +6.5 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.008, "-10min": -0.005, "-5min": 0.059, "+0min": 0.926, "+5min": -0.008, "+10min": -0.003, "+15min": -0.009}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 20 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.80** · avg |weekend move| 30 bps

## Funding
- Current +11.0% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~1.4% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._