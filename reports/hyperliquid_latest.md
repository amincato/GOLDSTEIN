# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-11T22:28:25+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-127.4 bps (z = -1.03)** · mean -78.5 · σ 47.3 · 90% range [-151.3, -11.4]
- Mean reversion: AR(1) φ=0.998 → half-life ≈ 1393 min
- Dislocations |z|>2: 7 events · P(convergence in 4h) = 100% · avg convergence +16.4 bps

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.01, "-10min": -0.003, "-5min": 0.058, "+0min": 0.929, "+5min": -0.006, "+10min": -0.001, "+15min": -0.013}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 19 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.80** · avg |weekend move| 31 bps

## Funding
- Current +11.0% APR (mean +8.3%, p90 +11.0%)
- **Cost of holding 50x: ~1.5% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._