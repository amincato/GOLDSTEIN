# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-28T14:54:08+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-92.8 bps (z = -0.27)** · mean -80.3 · σ 45.8 · 90% range [-150.8, -12.1]
- Mean reversion: AR(1) φ=0.997 → half-life ≈ 1293 min
- Dislocations |z|>2: 15 events · P(convergence in 4h) = 80% · avg convergence +7.0 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.008, "-10min": -0.005, "-5min": 0.058, "+0min": 0.927, "+5min": -0.007, "+10min": -0.003, "+15min": -0.01}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 20 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.80** · avg |weekend move| 30 bps

## Funding
- Current +4.3% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~1.2% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._