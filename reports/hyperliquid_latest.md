# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-22T13:00:51+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-103.4 bps (z = -0.51)** · mean -80.0 · σ 46.2 · 90% range [-150.9, -11.9]
- Mean reversion: AR(1) φ=0.997 → half-life ≈ 1318 min
- Dislocations |z|>2: 14 events · P(convergence in 4h) = 79% · avg convergence +7.0 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.008, "-10min": -0.005, "-5min": 0.057, "+0min": 0.927, "+5min": -0.008, "+10min": -0.003, "+15min": -0.011}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 20 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.80** · avg |weekend move| 30 bps

## Funding
- Current -18.9% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~0.2% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._