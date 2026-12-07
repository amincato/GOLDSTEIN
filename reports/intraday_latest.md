# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-07T17:36:32+00:00 · 5m bars · 527 days (134357 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.1 | 812 |
| london | 20.4% | 41.7 | 841 |
| overlap | 29.8% | 64.5 | 1613 |
| ny | 21.1% | 41.1 | 996 |
| late | 21.5% | 36.0 | 413 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1408 trades · win 35% · PF 0.91 · expectancy -0.35 ticks (-0.07R) · PnL $-9377 · maxDD -58.6%
- **OOS**: 756 trades · win 35% · PF 0.90 · expectancy -6.88 ticks (-0.06R) · PnL $-4958 · maxDD -23.1%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1701 trades · win 54% · PF 0.84 · expectancy -3.62 ticks (-0.07R) · PnL $-14020 · maxDD -56.4%
- **OOS**: 954 trades · win 52% · PF 0.83 · expectancy -6.89 ticks (-0.10R) · PnL $-8056 · maxDD -38.5%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1066 trades · win 36% · PF 0.95 · expectancy -1.07 ticks (-0.03R) · PnL $-3824 · maxDD -31.0%
- **OOS**: 796 trades · win 33% · PF 0.85 · expectancy -6.55 ticks (-0.09R) · PnL $-8112 · maxDD -34.4%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 314 trades · win 18% · PF 1.36 · expectancy 7.08 ticks (0.30R) · PnL $11803 · maxDD -16.6%
- **OOS**: 178 trades · win 13% · PF 0.93 · expectancy -5.06 ticks (-0.02R) · PnL $-1131 · maxDD -14.2%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.87 | -2.93 | -3.63 | -4.35 | -5.74 |
| vwap_reversion | -1.53 | -3.52 | -4.32 | -5.03 | -6.35 |
| momentum_burst | -1.53 | -2.92 | -3.56 | -4.29 | -5.62 |
| session_drift | -9.56 | -10.64 | -11.17 | -11.71 | -14.13 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._