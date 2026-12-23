# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-23T12:43:57+00:00 · 5m bars · 541 days (137618 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.2 | 799 |
| london | 20.4% | 41.6 | 828 |
| overlap | 29.8% | 64.5 | 1595 |
| ny | 21.3% | 41.2 | 985 |
| late | 21.5% | 36.1 | 408 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1380 trades · win 40% · PF 0.90 · expectancy -1.89 ticks (-0.07R) · PnL $-9342 · maxDD -48.7%
- **OOS**: 751 trades · win 41% · PF 0.91 · expectancy -6.33 ticks (-0.04R) · PnL $-4286 · maxDD -22.1%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1746 trades · win 55% · PF 0.86 · expectancy -2.91 ticks (-0.07R) · PnL $-12950 · maxDD -56.4%
- **OOS**: 976 trades · win 52% · PF 0.80 · expectancy -8.07 ticks (-0.10R) · PnL $-9539 · maxDD -40.7%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1081 trades · win 36% · PF 0.95 · expectancy -1.34 ticks (-0.04R) · PnL $-4129 · maxDD -31.0%
- **OOS**: 837 trades · win 33% · PF 0.89 · expectancy -5.13 ticks (-0.07R) · PnL $-6655 · maxDD -29.7%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 322 trades · win 17% · PF 1.32 · expectancy 3.74 ticks (0.27R) · PnL $10783 · maxDD -16.6%
- **OOS**: 182 trades · win 13% · PF 0.92 · expectancy -4.19 ticks (-0.05R) · PnL $-1411 · maxDD -10.7%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.87 | -3.07 | -3.77 | -4.43 | -5.86 |
| vwap_reversion | -1.72 | -3.64 | -4.43 | -5.13 | -6.45 |
| momentum_burst | -1.10 | -2.48 | -3.12 | -3.94 | -5.30 |
| session_drift | -10.61 | -11.69 | -12.23 | -12.77 | -15.15 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._