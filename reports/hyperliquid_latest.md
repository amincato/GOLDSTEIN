# GOLDSTEIN — Hyperliquid Gold Perp vs Reference
_Generated 2026-12-02T00:27:05+00:00 · coin: PAXG_

## Basis (perp vs reference, market-open hours)
- Current: **-80.3 bps (z = -0.10)** · mean -75.6 · σ 47.9 · 90% range [-151.7, -10.7]
- Mean reversion: AR(1) φ=0.998 → half-life ≈ 1470 min

## Lead-lag (corr of perp return vs reference return shifted)
`{"-15min": -0.006, "-10min": -0.001, "-5min": 0.055, "+0min": 0.925, "+5min": -0.015, "+10min": 0.001, "+15min": -0.008}`
(positive at +5min ⇒ the perp LEADS the reference by ~one bar)

## Weekend behaviour
- 17 independent weekends · corr(perp weekend move, Monday reference gap) = **+0.70** · avg |weekend move| 27 bps

## Funding
- Current -4.9% APR (mean +8.4%, p90 +11.0%)
- **Cost of holding 50x: ~0.2% of equity per day in funding alone**
- Taker fees at 50x: 4.5% of equity per round trip

---
_Research tooling, not investment advice._