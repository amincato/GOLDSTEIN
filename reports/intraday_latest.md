# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-22T13:00:51+00:00 · 5m bars · 540 days (137345 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.2 | 801 |
| london | 20.4% | 41.6 | 829 |
| overlap | 29.8% | 64.5 | 1596 |
| ny | 21.3% | 41.3 | 986 |
| late | 21.5% | 36.1 | 409 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1380 trades · win 40% · PF 0.90 · expectancy -1.89 ticks (-0.07R) · PnL $-9342 · maxDD -48.7%
- **OOS**: 746 trades · win 41% · PF 0.90 · expectancy -6.34 ticks (-0.04R) · PnL $-4294 · maxDD -22.1%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1746 trades · win 55% · PF 0.86 · expectancy -2.91 ticks (-0.07R) · PnL $-12950 · maxDD -56.4%
- **OOS**: 970 trades · win 52% · PF 0.79 · expectancy -8.17 ticks (-0.11R) · PnL $-9640 · maxDD -40.7%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1081 trades · win 36% · PF 0.95 · expectancy -1.34 ticks (-0.04R) · PnL $-4129 · maxDD -31.0%
- **OOS**: 831 trades · win 33% · PF 0.88 · expectancy -5.34 ticks (-0.08R) · PnL $-7068 · maxDD -29.7%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 322 trades · win 17% · PF 1.32 · expectancy 3.74 ticks (0.27R) · PnL $10783 · maxDD -16.6%
- **OOS**: 181 trades · win 13% · PF 0.92 · expectancy -3.99 ticks (-0.04R) · PnL $-1291 · maxDD -10.7%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.84 | -3.04 | -3.74 | -4.40 | -5.82 |
| vwap_reversion | -1.72 | -3.65 | -4.43 | -5.14 | -6.45 |
| momentum_burst | -1.13 | -2.51 | -3.14 | -3.96 | -5.32 |
| session_drift | -10.55 | -11.63 | -12.17 | -12.71 | -15.09 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._