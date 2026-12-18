# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-18T11:39:49+00:00 · 5m bars · 537 days (136776 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.2 | 803 |
| london | 20.4% | 41.7 | 831 |
| overlap | 29.8% | 64.6 | 1600 |
| ny | 21.3% | 41.3 | 988 |
| late | 21.5% | 36.1 | 410 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1375 trades · win 40% · PF 0.90 · expectancy -1.67 ticks (-0.07R) · PnL $-9022 · maxDD -48.7%
- **OOS**: 742 trades · win 41% · PF 0.90 · expectancy -6.74 ticks (-0.04R) · PnL $-4373 · maxDD -22.6%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1734 trades · win 54% · PF 0.85 · expectancy -3.08 ticks (-0.07R) · PnL $-13206 · maxDD -56.4%
- **OOS**: 969 trades · win 52% · PF 0.81 · expectancy -7.60 ticks (-0.10R) · PnL $-8940 · maxDD -39.7%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1075 trades · win 36% · PF 0.95 · expectancy -1.19 ticks (-0.03R) · PnL $-3967 · maxDD -31.0%
- **OOS**: 827 trades · win 33% · PF 0.87 · expectancy -6.11 ticks (-0.09R) · PnL $-7826 · maxDD -34.4%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 320 trades · win 17% · PF 1.33 · expectancy 4.49 ticks (0.28R) · PnL $11017 · maxDD -16.6%
- **OOS**: 181 trades · win 13% · PF 0.92 · expectancy -4.74 ticks (-0.05R) · PnL $-1377 · maxDD -11.5%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.79 | -2.83 | -3.53 | -4.24 | -5.66 |
| vwap_reversion | -1.59 | -3.57 | -4.36 | -5.06 | -6.38 |
| momentum_burst | -1.58 | -2.97 | -3.61 | -4.33 | -5.55 |
| session_drift | -10.34 | -11.41 | -11.95 | -12.49 | -14.88 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._