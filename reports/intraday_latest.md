# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-16T01:37:00+00:00 · 5m bars · 535 days (136101 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.3% | 45.2 | 806 |
| london | 20.4% | 41.7 | 834 |
| overlap | 29.8% | 64.6 | 1604 |
| ny | 21.3% | 41.3 | 991 |
| late | 21.5% | 36.2 | 410 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1372 trades · win 40% · PF 0.90 · expectancy -1.62 ticks (-0.07R) · PnL $-8953 · maxDD -48.7%
- **OOS**: 738 trades · win 41% · PF 0.90 · expectancy -6.93 ticks (-0.04R) · PnL $-4486 · maxDD -22.4%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1728 trades · win 54% · PF 0.85 · expectancy -3.13 ticks (-0.07R) · PnL $-13277 · maxDD -56.4%
- **OOS**: 960 trades · win 52% · PF 0.80 · expectancy -7.65 ticks (-0.10R) · PnL $-9084 · maxDD -39.3%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1072 trades · win 36% · PF 0.95 · expectancy -1.39 ticks (-0.04R) · PnL $-4170 · maxDD -31.0%
- **OOS**: 823 trades · win 33% · PF 0.87 · expectancy -5.63 ticks (-0.08R) · PnL $-7192 · maxDD -31.9%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 319 trades · win 17% · PF 1.34 · expectancy 4.88 ticks (0.28R) · PnL $11137 · maxDD -16.6%
- **OOS**: 180 trades · win 13% · PF 0.93 · expectancy -4.64 ticks (-0.04R) · PnL $-1178 · maxDD -12.0%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.71 | -2.84 | -3.54 | -4.20 | -5.70 |
| vwap_reversion | -1.52 | -3.45 | -4.24 | -4.98 | -6.30 |
| momentum_burst | -1.08 | -2.47 | -3.11 | -3.93 | -5.29 |
| session_drift | -10.15 | -11.23 | -11.77 | -12.31 | -14.70 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._