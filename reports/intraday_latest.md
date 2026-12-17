# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-17T11:57:43+00:00 · 5m bars · 536 days (136503 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.2 | 804 |
| london | 20.4% | 41.7 | 832 |
| overlap | 29.8% | 64.6 | 1602 |
| ny | 21.3% | 41.3 | 989 |
| late | 21.5% | 36.2 | 410 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1372 trades · win 40% · PF 0.90 · expectancy -1.62 ticks (-0.07R) · PnL $-8953 · maxDD -48.7%
- **OOS**: 742 trades · win 41% · PF 0.91 · expectancy -6.52 ticks (-0.04R) · PnL $-4147 · maxDD -22.7%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1728 trades · win 54% · PF 0.85 · expectancy -3.13 ticks (-0.07R) · PnL $-13277 · maxDD -56.4%
- **OOS**: 970 trades · win 52% · PF 0.81 · expectancy -7.41 ticks (-0.10R) · PnL $-8736 · maxDD -39.6%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1072 trades · win 36% · PF 0.95 · expectancy -1.39 ticks (-0.04R) · PnL $-4170 · maxDD -31.0%
- **OOS**: 829 trades · win 33% · PF 0.87 · expectancy -5.94 ticks (-0.09R) · PnL $-7844 · maxDD -34.1%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 319 trades · win 17% · PF 1.34 · expectancy 4.88 ticks (0.28R) · PnL $11137 · maxDD -16.6%
- **OOS**: 181 trades · win 13% · PF 0.92 · expectancy -5.02 ticks (-0.05R) · PnL $-1372 · maxDD -12.0%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.72 | -2.76 | -3.46 | -4.17 | -5.59 |
| vwap_reversion | -1.57 | -3.54 | -4.33 | -5.04 | -6.36 |
| momentum_burst | -1.60 | -2.99 | -3.63 | -4.35 | -5.58 |
| session_drift | -10.26 | -11.33 | -11.87 | -12.41 | -14.81 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._