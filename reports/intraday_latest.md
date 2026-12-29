# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-29T14:00:58+00:00 · 5m bars · 545 days (138303 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.1% | 45.1 | 797 |
| london | 20.3% | 41.6 | 826 |
| overlap | 29.7% | 64.4 | 1589 |
| ny | 21.2% | 41.2 | 981 |
| late | 21.4% | 36.0 | 407 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1391 trades · win 40% · PF 0.89 · expectancy -2.16 ticks (-0.07R) · PnL $-9732 · maxDD -48.7%
- **OOS**: 747 trades · win 41% · PF 0.89 · expectancy -6.38 ticks (-0.05R) · PnL $-4822 · maxDD -22.6%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1763 trades · win 55% · PF 0.87 · expectancy -2.38 ticks (-0.07R) · PnL $-12062 · maxDD -56.4%
- **OOS**: 972 trades · win 51% · PF 0.77 · expectancy -9.38 ticks (-0.12R) · PnL $-10831 · maxDD -42.8%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1093 trades · win 36% · PF 0.94 · expectancy -1.70 ticks (-0.04R) · PnL $-4540 · maxDD -31.0%
- **OOS**: 837 trades · win 33% · PF 0.88 · expectancy -5.30 ticks (-0.08R) · PnL $-7215 · maxDD -32.0%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 325 trades · win 17% · PF 1.31 · expectancy 2.94 ticks (0.26R) · PnL $10477 · maxDD -16.6%
- **OOS**: 182 trades · win 13% · PF 0.92 · expectancy -3.00 ticks (-0.05R) · PnL $-1368 · maxDD -9.8%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.96 | -2.99 | -3.69 | -4.41 | -5.82 |
| vwap_reversion | -1.70 | -3.66 | -4.45 | -5.15 | -6.47 |
| momentum_burst | -1.41 | -2.79 | -3.42 | -4.08 | -5.30 |
| session_drift | -10.77 | -11.85 | -12.39 | -12.93 | -15.30 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._