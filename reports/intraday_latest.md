# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-11-30T17:29:12+00:00 · 5m bars · 521 days (132973 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 44.9 | 816 |
| london | 20.4% | 41.6 | 844 |
| overlap | 29.6% | 64.3 | 1617 |
| ny | 21.1% | 41.1 | 1001 |
| late | 21.3% | 36.0 | 415 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1392 trades · win 35% · PF 0.91 · expectancy -0.75 ticks (-0.07R) · PnL $-9762 · maxDD -58.6%
- **OOS**: 744 trades · win 35% · PF 0.90 · expectancy -6.51 ticks (-0.06R) · PnL $-4787 · maxDD -21.9%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1680 trades · win 55% · PF 0.85 · expectancy -3.04 ticks (-0.07R) · PnL $-13006 · maxDD -56.4%
- **OOS**: 947 trades · win 52% · PF 0.81 · expectancy -8.13 ticks (-0.10R) · PnL $-8982 · maxDD -38.3%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1054 trades · win 36% · PF 0.94 · expectancy -1.73 ticks (-0.04R) · PnL $-4558 · maxDD -31.0%
- **OOS**: 779 trades · win 33% · PF 0.87 · expectancy -5.44 ticks (-0.09R) · PnL $-7091 · maxDD -31.5%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 310 trades · win 17% · PF 1.37 · expectancy 7.09 ticks (0.31R) · PnL $11930 · maxDD -16.6%
- **OOS**: 177 trades · win 13% · PF 0.91 · expectancy -5.85 ticks (-0.04R) · PnL $-1503 · maxDD -15.5%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.89 | -3.05 | -3.76 | -4.42 | -5.86 |
| vwap_reversion | -1.69 | -3.64 | -4.44 | -5.18 | -6.51 |
| momentum_burst | -0.94 | -2.34 | -2.97 | -3.81 | -5.28 |
| session_drift | -9.14 | -10.22 | -10.76 | -11.30 | -13.73 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._