# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-25T12:41:01+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-106.4 bps (z = -0.57)** · mean -80.2 · σ 45.9 · 90% range [-150.8, -12.0]
- Mean reversion: AR(1) φ=0.997 → half-life ≈ 1305 min
- Dislocations |z|>2: 15 events · P(convergence in 4h) = 80% · avg convergence +7.4 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.009, "-10min": -0.005, "-5min": 0.057, "+0min": 0.927, "+5min": -0.008, "+10min": -0.003, "+15min": -0.011}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 20 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.80** · avg |weekend move| 30 bps

## Funding
- Current +11.0% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~1.4% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._