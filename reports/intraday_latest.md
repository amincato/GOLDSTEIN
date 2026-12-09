# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-09T19:29:19+00:00 · 5m bars · 529 days (134933 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.3% | 45.1 | 810 |
| london | 20.5% | 41.7 | 838 |
| overlap | 29.8% | 64.5 | 1610 |
| ny | 21.2% | 41.1 | 993 |
| late | 21.5% | 36.0 | 412 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1409 trades · win 35% · PF 0.91 · expectancy -0.58 ticks (-0.07R) · PnL $-9705 · maxDD -58.6%
- **OOS**: 767 trades · win 35% · PF 0.91 · expectancy -6.20 ticks (-0.05R) · PnL $-4277 · maxDD -22.8%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1707 trades · win 54% · PF 0.85 · expectancy -2.94 ticks (-0.07R) · PnL $-12877 · maxDD -56.4%
- **OOS**: 960 trades · win 52% · PF 0.80 · expectancy -7.89 ticks (-0.10R) · PnL $-9242 · maxDD -40.2%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1066 trades · win 36% · PF 0.95 · expectancy -1.07 ticks (-0.03R) · PnL $-3824 · maxDD -31.0%
- **OOS**: 807 trades · win 33% · PF 0.86 · expectancy -6.35 ticks (-0.09R) · PnL $-7863 · maxDD -34.4%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 315 trades · win 17% · PF 1.36 · expectancy 6.52 ticks (0.30R) · PnL $11634 · maxDD -16.6%
- **OOS**: 179 trades · win 13% · PF 0.93 · expectancy -4.73 ticks (-0.03R) · PnL $-1133 · maxDD -14.0%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.85 | -2.91 | -3.61 | -4.33 | -5.76 |
| vwap_reversion | -1.48 | -3.47 | -4.26 | -4.97 | -6.29 |
| momentum_burst | -1.54 | -2.93 | -3.57 | -4.30 | -5.62 |
| session_drift | -9.74 | -10.81 | -11.35 | -11.89 | -14.30 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._