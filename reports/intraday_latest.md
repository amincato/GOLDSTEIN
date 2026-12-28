# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-28T14:54:08+00:00 · 5m bars · 544 days (138036 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.1 | 798 |
| london | 20.3% | 41.6 | 827 |
| overlap | 29.7% | 64.5 | 1591 |
| ny | 21.2% | 41.2 | 983 |
| late | 21.4% | 36.1 | 407 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1388 trades · win 40% · PF 0.89 · expectancy -2.11 ticks (-0.07R) · PnL $-9657 · maxDD -48.7%
- **OOS**: 749 trades · win 41% · PF 0.90 · expectancy -6.17 ticks (-0.04R) · PnL $-4460 · maxDD -21.8%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1757 trades · win 55% · PF 0.86 · expectancy -2.51 ticks (-0.07R) · PnL $-12268 · maxDD -56.4%
- **OOS**: 970 trades · win 51% · PF 0.77 · expectancy -9.10 ticks (-0.11R) · PnL $-10569 · maxDD -42.7%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1091 trades · win 36% · PF 0.95 · expectancy -1.53 ticks (-0.04R) · PnL $-4348 · maxDD -31.0%
- **OOS**: 839 trades · win 33% · PF 0.88 · expectancy -5.04 ticks (-0.08R) · PnL $-6871 · maxDD -29.2%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 324 trades · win 17% · PF 1.31 · expectancy 3.13 ticks (0.26R) · PnL $10594 · maxDD -16.6%
- **OOS**: 182 trades · win 13% · PF 0.92 · expectancy -4.00 ticks (-0.05R) · PnL $-1431 · maxDD -9.8%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.95 | -3.14 | -3.84 | -4.50 | -5.93 |
| vwap_reversion | -1.75 | -3.67 | -4.46 | -5.16 | -6.48 |
| momentum_burst | -1.04 | -2.42 | -3.05 | -3.87 | -5.23 |
| session_drift | -10.68 | -11.75 | -12.29 | -12.83 | -15.21 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._