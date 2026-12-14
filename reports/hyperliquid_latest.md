# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-14T23:31:36+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-109.5 bps (z = -0.65)** · mean -78.9 · σ 47.2 · 90% range [-151.2, -11.4]
- Mean reversion: AR(1) φ=0.998 → half-life ≈ 1385 min
- Dislocations |z|>2: 6 events · P(convergence in 4h) = 100% · avg convergence +15.3 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.009, "-10min": -0.004, "-5min": 0.057, "+0min": 0.929, "+5min": -0.008, "+10min": -0.001, "+15min": -0.012}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 19 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.80** · avg |weekend move| 31 bps

## Funding
- Current +11.0% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~1.4% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._