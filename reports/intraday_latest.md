# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-21T13:35:59+00:00 · 5m bars · 539 days (137075 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.2 | 802 |
| london | 20.4% | 41.6 | 830 |
| overlap | 29.8% | 64.5 | 1598 |
| ny | 21.3% | 41.3 | 987 |
| late | 21.5% | 36.1 | 409 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1378 trades · win 40% · PF 0.90 · expectancy -1.96 ticks (-0.07R) · PnL $-9432 · maxDD -48.7%
- **OOS**: 745 trades · win 41% · PF 0.90 · expectancy -6.35 ticks (-0.04R) · PnL $-4326 · maxDD -22.3%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1740 trades · win 55% · PF 0.86 · expectancy -2.74 ticks (-0.07R) · PnL $-12632 · maxDD -56.4%
- **OOS**: 968 trades · win 52% · PF 0.80 · expectancy -8.21 ticks (-0.10R) · PnL $-9509 · maxDD -40.6%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1078 trades · win 36% · PF 0.95 · expectancy -1.08 ticks (-0.03R) · PnL $-3851 · maxDD -31.0%
- **OOS**: 830 trades · win 33% · PF 0.87 · expectancy -6.17 ticks (-0.09R) · PnL $-7857 · maxDD -33.8%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 321 trades · win 17% · PF 1.33 · expectancy 4.15 ticks (0.27R) · PnL $10911 · maxDD -16.6%
- **OOS**: 181 trades · win 13% · PF 0.92 · expectancy -4.32 ticks (-0.05R) · PnL $-1354 · maxDD -11.0%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.84 | -2.88 | -3.58 | -4.30 | -5.72 |
| vwap_reversion | -1.59 | -3.56 | -4.35 | -5.06 | -6.37 |
| momentum_burst | -1.52 | -2.90 | -3.54 | -4.28 | -5.51 |
| session_drift | -10.48 | -11.55 | -12.09 | -12.63 | -15.02 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._