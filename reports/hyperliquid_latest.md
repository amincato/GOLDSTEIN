# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-16T01:37:00+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-105.2 bps (z = -0.55)** · mean -79.1 · σ 47.0 · 90% range [-151.2, -11.6]
- Mean reversion: AR(1) φ=0.997 → half-life ≈ 1373 min
- Dislocations |z|>2: 6 events · P(convergence in 4h) = 100% · avg convergence +14.3 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.008, "-10min": -0.004, "-5min": 0.057, "+0min": 0.929, "+5min": -0.008, "+10min": -0.002, "+15min": -0.011}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 19 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.80** · avg |weekend move| 31 bps

## Funding
- Current +3.2% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~0.9% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._