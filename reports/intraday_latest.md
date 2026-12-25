# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-25T12:41:01+00:00 · 5m bars · 542 days (137846 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.1 | 799 |
| london | 20.4% | 41.6 | 828 |
| overlap | 29.8% | 64.5 | 1592 |
| ny | 21.2% | 41.2 | 983 |
| late | 21.5% | 36.1 | 407 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1386 trades · win 40% · PF 0.90 · expectancy -1.92 ticks (-0.07R) · PnL $-9396 · maxDD -48.7%
- **OOS**: 748 trades · win 41% · PF 0.90 · expectancy -6.53 ticks (-0.05R) · PnL $-4722 · maxDD -22.0%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1751 trades · win 55% · PF 0.86 · expectancy -2.73 ticks (-0.07R) · PnL $-12640 · maxDD -56.4%
- **OOS**: 973 trades · win 52% · PF 0.79 · expectancy -8.51 ticks (-0.11R) · PnL $-9967 · maxDD -41.2%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1086 trades · win 36% · PF 0.94 · expectancy -1.61 ticks (-0.04R) · PnL $-4429 · maxDD -31.0%
- **OOS**: 838 trades · win 33% · PF 0.88 · expectancy -4.96 ticks (-0.08R) · PnL $-6794 · maxDD -29.4%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 323 trades · win 17% · PF 1.32 · expectancy 3.41 ticks (0.27R) · PnL $10682 · maxDD -16.6%
- **OOS**: 182 trades · win 13% · PF 0.92 · expectancy -3.97 ticks (-0.05R) · PnL $-1419 · maxDD -10.2%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.93 | -3.13 | -3.83 | -4.49 | -5.91 |
| vwap_reversion | -1.73 | -3.65 | -4.44 | -5.14 | -6.46 |
| momentum_burst | -1.08 | -2.46 | -3.09 | -3.91 | -5.27 |
| session_drift | -10.61 | -11.69 | -12.23 | -12.77 | -15.15 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._