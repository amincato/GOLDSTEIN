# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-04T06:24:10+00:00 · 5m bars · 525 days (133935 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.0 | 813 |
| london | 20.5% | 41.6 | 842 |
| overlap | 29.7% | 64.4 | 1615 |
| ny | 21.1% | 41.1 | 997 |
| late | 21.2% | 35.9 | 413 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1403 trades · win 35% · PF 0.90 · expectancy -1.01 ticks (-0.07R) · PnL $-10309 · maxDD -58.6%
- **OOS**: 748 trades · win 35% · PF 0.92 · expectancy -5.87 ticks (-0.05R) · PnL $-4019 · maxDD -21.4%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1695 trades · win 54% · PF 0.84 · expectancy -3.39 ticks (-0.07R) · PnL $-13608 · maxDD -56.4%
- **OOS**: 949 trades · win 52% · PF 0.82 · expectancy -7.32 ticks (-0.10R) · PnL $-8457 · maxDD -38.1%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1063 trades · win 36% · PF 0.95 · expectancy -1.54 ticks (-0.04R) · PnL $-4317 · maxDD -31.0%
- **OOS**: 787 trades · win 33% · PF 0.88 · expectancy -5.23 ticks (-0.08R) · PnL $-6707 · maxDD -31.8%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 313 trades · win 17% · PF 1.35 · expectancy 6.30 ticks (0.29R) · PnL $11550 · maxDD -16.6%
- **OOS**: 178 trades · win 13% · PF 0.94 · expectancy -5.14 ticks (-0.02R) · PnL $-1084 · maxDD -14.9%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.91 | -3.07 | -3.77 | -4.44 | -5.92 |
| vwap_reversion | -1.58 | -3.53 | -4.32 | -5.06 | -6.39 |
| momentum_burst | -0.94 | -2.34 | -2.98 | -3.81 | -5.28 |
| session_drift | -9.12 | -10.20 | -10.74 | -11.28 | -13.70 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._