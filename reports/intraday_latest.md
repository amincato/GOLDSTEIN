# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-08T17:14:34+00:00 · 5m bars · 528 days (134629 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.1 | 811 |
| london | 20.4% | 41.6 | 839 |
| overlap | 29.8% | 64.5 | 1612 |
| ny | 21.1% | 41.1 | 995 |
| late | 21.5% | 36.0 | 412 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1408 trades · win 35% · PF 0.91 · expectancy -0.35 ticks (-0.07R) · PnL $-9377 · maxDD -58.6%
- **OOS**: 762 trades · win 35% · PF 0.90 · expectancy -6.84 ticks (-0.06R) · PnL $-4939 · maxDD -23.1%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1701 trades · win 54% · PF 0.84 · expectancy -3.62 ticks (-0.07R) · PnL $-14020 · maxDD -56.4%
- **OOS**: 959 trades · win 52% · PF 0.83 · expectancy -6.75 ticks (-0.10R) · PnL $-8077 · maxDD -38.5%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1066 trades · win 36% · PF 0.95 · expectancy -1.07 ticks (-0.03R) · PnL $-3824 · maxDD -31.0%
- **OOS**: 802 trades · win 33% · PF 0.86 · expectancy -6.54 ticks (-0.09R) · PnL $-8039 · maxDD -34.4%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 314 trades · win 18% · PF 1.36 · expectancy 7.08 ticks (0.30R) · PnL $11803 · maxDD -16.6%
- **OOS**: 179 trades · win 13% · PF 0.93 · expectancy -5.44 ticks (-0.03R) · PnL $-1204 · maxDD -14.2%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.88 | -2.94 | -3.65 | -4.36 | -5.79 |
| vwap_reversion | -1.53 | -3.52 | -4.31 | -5.02 | -6.34 |
| momentum_burst | -1.58 | -2.98 | -3.62 | -4.35 | -5.67 |
| session_drift | -9.65 | -10.73 | -11.27 | -11.81 | -14.22 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._