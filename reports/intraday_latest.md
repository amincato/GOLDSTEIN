# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-14T23:31:36+00:00 · 5m bars · 533 days (135799 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.3% | 45.2 | 807 |
| london | 20.4% | 41.7 | 835 |
| overlap | 29.8% | 64.6 | 1606 |
| ny | 21.3% | 41.3 | 992 |
| late | 21.5% | 36.2 | 411 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1413 trades · win 35% · PF 0.91 · expectancy -0.67 ticks (-0.07R) · PnL $-9832 · maxDD -58.6%
- **OOS**: 777 trades · win 35% · PF 0.92 · expectancy -6.08 ticks (-0.05R) · PnL $-4064 · maxDD -21.8%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1719 trades · win 55% · PF 0.86 · expectancy -2.55 ticks (-0.07R) · PnL $-12241 · maxDD -56.4%
- **OOS**: 963 trades · win 52% · PF 0.79 · expectancy -8.65 ticks (-0.10R) · PnL $-10028 · maxDD -40.5%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1069 trades · win 36% · PF 0.95 · expectancy -1.14 ticks (-0.03R) · PnL $-3902 · maxDD -31.0%
- **OOS**: 820 trades · win 33% · PF 0.87 · expectancy -5.92 ticks (-0.08R) · PnL $-7367 · maxDD -32.2%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 317 trades · win 17% · PF 1.35 · expectancy 5.86 ticks (0.29R) · PnL $11435 · maxDD -16.6%
- **OOS**: 180 trades · win 13% · PF 0.93 · expectancy -5.48 ticks (-0.04R) · PnL $-1213 · maxDD -12.9%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.66 | -2.79 | -3.50 | -4.16 | -5.66 |
| vwap_reversion | -1.51 | -3.45 | -4.24 | -4.98 | -6.30 |
| momentum_burst | -1.03 | -2.42 | -3.06 | -3.88 | -5.25 |
| session_drift | -10.07 | -11.15 | -11.69 | -12.23 | -14.63 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._