# GOLDSTEIN — Leveraged Gold Analysis
_Generated 2026-12-30T13:13:56+00:00 · instrument: **COMEX gold futures (GC/MGC)** · capital: 10,000_

> ℹ️ Gold data is real, but these auxiliary series fell back to synthetic: REAL10Y — the related macro components carry less weight of evidence.

## Market snapshot
- Last price: **3,535.60** (2026-12-30)
- 1m / 1y return: -2.5% / -19.4%
- Drawdown from high: -33.5%
- Drift estimate (shrunk): 11.3%/yr

## Volatility forecast (annualized)
| EWMA | GARCH(1,1) | HAR-RV | **Blend** |
|---|---|---|---|
| 24.7% | 23.5% | 20.8% | **23.0%** |

GARCH persistence 0.988, long-run vol 18.0%.
Blend weights (rolling out-of-sample QLIKE): EWMA 0.34 / GARCH 0.32 / HAR 0.34.
Bootstrap 5-95% band on the blend: 12.7% – 33.5%.
HAR runs on true 5m realized variance from 2025-01-02 (squared-return proxy, bias-adjusted, before that).

## Regime
- Statistical (HMM): **normal** (typical duration ~5 days)
- Macro: **hostile** (score -0.47; components: real_yield_trend -0.79, dollar_trend -0.75, risk_aversion +0.14)

## Signal
- Ensemble score: **-0.70** → **SHORT**
- Components: mom_3m -0.88, mom_6m -0.82, mom_12m -0.93, trend_50_200 -1.00, mean_reversion +0.47, macro_regime -0.47, cross_asset -0.38

## Cross-asset picture
- Confirmation score: **-0.38** (components: silver_momentum -0.99, gold_silver_ratio -0.50, miners_leadership +0.70, dollar_headwind -0.73)
- Gold/silver ratio z-score (1y): +2.09 (positive = gold rich vs silver)
- Miners (GDX) 6m momentum vs gold: 13.0%

| Asset | corr 63d | corr 252d | beta vs gold |
|---|---|---|---|
| XAGUSD | +0.91 | +0.84 | +1.95 |
| GDX | +0.82 | +0.80 | +1.42 |
| DXY | -0.23 | -0.37 | -0.07 |
| SPX | +0.49 | +0.35 | +0.19 |
| WTI | -0.36 | -0.18 | -0.35 |
| BTC | +0.15 | +0.20 | +0.32 |

Gold returns vs lagged real-yield changes: lag 0d: -0.14, lag 1d: +0.03, lag 2d: -0.02, lag 5d: +0.03, lag 10d: -0.03

## Leverage recommendation
### → **0.00x SHORT**
- Full Kelly: 1.32x — recommendation uses fractional Kelly ∧ vol-target ∧ drawdown governor ∧ conviction scaling
- Expected log growth at recommendation: 4.3%/yr
- Binding caps: fractional_kelly=0.66, vol_target=0.65, instrument_max=20.00, global_max=3.00, drawdown_multiplier=0.00, signal_conviction=0.70

## Monte Carlo (2000 block-bootstrap paths, 252d, 0.01x)
- Terminal wealth p5/p50/p95: 1.00x / 1.00x / 1.00x
- P(loss) 23.0% · P(DD>25%) 0.0% · P(DD>50%) 0.0% · **P(ruin) 0.0%**
- Expected max drawdown: -0.2%

## Leverage sweep (empirical Kelly curve)
| Lev | median growth/yr | P(loss) | P(DD>50%) | P(ruin) | E[maxDD] |
|---|---|---|---|---|---|
| 0.5x | 5.6% | 24.5% | 0.0% | 0.0% | -7.8% |
| 1.0x | 10.2% | 26.6% | 0.0% | 0.0% | -15.2% |
| 1.5x | 11.9% | 31.3% | 0.7% | 0.0% | -22.5% |
| 2.0x | 12.8% | 34.5% | 4.4% | 0.0% | -29.4% |
| 2.5x | 13.0% | 37.4% | 14.5% | 0.0% | -35.7% |
| 3.0x | 12.2% | 39.8% | 25.4% | 0.0% | -41.6% |
| 4.0x | 8.4% | 45.1% | 51.4% | 0.2% | -52.0% |
| 5.0x | 1.0% | 49.4% | 73.7% | 0.9% | -60.8% |

## Stress tests (at recommended leverage, min 1x)
- Survives all historical scenarios: **YES** · worst: `secular_bear_1980_99` (-61.9% equity)
- Survives all CENTURY scenarios (1974-76, 1980-82, 1980-99, 2011-15, era financing included): **NO**
| Scenario | Asset move | Equity | Margin call |
|---|---|---|---|
| gfc_2008_liquidation | -18.1% | 0.82x | no |
| april_2013_crash | -13.8% | 0.86x | no |
| taper_2013_grind | -18.1% | 0.82x | no |
| covid_2020_margin_cascade | -12.4% | 0.88x | no |
| rate_shock_2022 | -14.7% | 0.85x | no |
| bretton_shock_1974_76 | -32.5% | 0.67x | no |
| volcker_collapse_1980_82 | -53.3% | 0.47x | no |
| secular_bear_1980_99 | -61.9% | 0.38x | no |
| post_qe_grind_2011_15 | -39.3% | 0.61x | no |
| overnight_gap_3% | -3.0% | 0.97x | no |
| overnight_gap_5% | -5.0% | 0.95x | no |
| overnight_gap_8% | -8.0% | 0.92x | no |
| overnight_gap_12% | -12.0% | 0.88x | no |
| overnight_gap_20% | -20.0% | 0.80x | no |

## Daily-reset ETP decay (annualized drag vs static leverage)
| Asset vol | 2x drag | 3x drag |
|---|---|---|
| 10% | 1.0% | 3.0% |
| 15% | 2.2% | 6.8% |
| 20% | 4.0% | 12.0% |
| 25% | 6.2% | 18.8% |
| 30% | 9.0% | 27.0% |
| 40% | 16.0% | 48.0% |

## Strategy backtest (10y: vol-target × signal vs buy & hold)
| Metric | Strategy | Buy & hold |
|---|---|---|
| cagr | 7.2% | 12.1% |
| ann_vol | 9.6% | 17.3% |
| sharpe | 0.33 | 0.50 |
| sortino | 0.38 | 0.64 |
| max_drawdown | -28.5% | -33.9% |
| calmar | 0.25 | 0.36 |

---
_Research tooling, not investment advice. Leverage can lose more than the initial capital. All estimates are model outputs with material uncertainty._