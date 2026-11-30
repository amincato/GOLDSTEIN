# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-11-30T17:29:13+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-96.6 bps (z = -0.44)** · mean -75.4 · σ 48.2 · 90% range [-151.8, -10.5]
- Mean reversion: AR(1) φ=0.998 → half-life ≈ 1491 min

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.005, "-10min": -0.001, "-5min": 0.055, "+0min": 0.925, "+5min": -0.015, "+10min": 0.001, "+15min": -0.006}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 17 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.70** · avg |weekend move| 27 bps

## Funding
- Current +11.0% APR (mean +8.4%, p90 +11.0%)
- **Cost of holding 50x: ~0.8% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._