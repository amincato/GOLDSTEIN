# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-04T06:24:11+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-101.0 bps (z = -0.53)** · mean -76.0 · σ 47.4 · 90% range [-151.6, -10.9]
- Mean reversion: AR(1) φ=0.998 → half-life ≈ 1439 min
- Dislocations |z|>2: 5 events · P(convergence in 4h) = 100% · avg convergence +18.3 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.005, "-10min": -0.002, "-5min": 0.057, "+0min": 0.926, "+5min": -0.014, "+10min": 0.0, "+15min": -0.006}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 17 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.70** · avg |weekend move| 27 bps

## Funding
- Current +8.9% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~1.5% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._