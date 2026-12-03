# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-03T05:40:00+00:00 · 5m bars · 524 days (133639 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.0 | 814 |
| london | 20.4% | 41.6 | 842 |
| overlap | 29.6% | 64.3 | 1615 |
| ny | 21.1% | 41.1 | 998 |
| late | 21.2% | 35.9 | 413 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1400 trades · win 35% · PF 0.91 · expectancy -0.55 ticks (-0.07R) · PnL $-9657 · maxDD -58.6%
- **OOS**: 748 trades · win 35% · PF 0.90 · expectancy -6.70 ticks (-0.06R) · PnL $-4637 · maxDD -22.0%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1690 trades · win 55% · PF 0.85 · expectancy -3.02 ticks (-0.07R) · PnL $-12966 · maxDD -56.4%
- **OOS**: 948 trades · win 52% · PF 0.81 · expectancy -8.12 ticks (-0.11R) · PnL $-9206 · maxDD -39.0%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1062 trades · win 36% · PF 0.95 · expectancy -1.43 ticks (-0.04R) · PnL $-4197 · maxDD -31.0%
- **OOS**: 783 trades · win 33% · PF 0.87 · expectancy -5.71 ticks (-0.09R) · PnL $-7172 · maxDD -31.9%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 312 trades · win 17% · PF 1.36 · expectancy 6.70 ticks (0.30R) · PnL $11669 · maxDD -16.6%
- **OOS**: 178 trades · win 13% · PF 0.92 · expectancy -5.34 ticks (-0.04R) · PnL $-1409 · maxDD -15.3%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.88 | -3.04 | -3.74 | -4.41 | -5.89 |
| vwap_reversion | -1.62 | -3.57 | -4.37 | -5.11 | -6.44 |
| momentum_burst | -0.99 | -2.38 | -3.03 | -3.86 | -5.33 |
| session_drift | -8.90 | -9.98 | -10.52 | -11.06 | -13.49 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._