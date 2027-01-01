# GOLDSTEIN — Intraday Scalping Validation
_Generated 2027-01-01T14:00:12+00:00 · 5m bars · 547 days (138954 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 45.1 | 794 |
| london | 20.3% | 41.5 | 823 |
| overlap | 29.7% | 64.3 | 1584 |
| ny | 21.2% | 41.2 | 978 |
| late | 21.4% | 36.0 | 405 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1393 trades · win 40% · PF 0.90 · expectancy -2.12 ticks (-0.07R) · PnL $-9683 · maxDD -48.7%
- **OOS**: 759 trades · win 40% · PF 0.89 · expectancy -6.56 ticks (-0.05R) · PnL $-4969 · maxDD -23.6%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1769 trades · win 55% · PF 0.86 · expectancy -2.54 ticks (-0.07R) · PnL $-12351 · maxDD -56.4%
- **OOS**: 978 trades · win 52% · PF 0.78 · expectancy -8.91 ticks (-0.11R) · PnL $-10446 · maxDD -43.0%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1096 trades · win 36% · PF 0.94 · expectancy -1.94 ticks (-0.04R) · PnL $-4808 · maxDD -31.0%
- **OOS**: 847 trades · win 33% · PF 0.88 · expectancy -4.73 ticks (-0.08R) · PnL $-7050 · maxDD -29.2%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 326 trades · win 17% · PF 1.30 · expectancy 2.27 ticks (0.25R) · PnL $10260 · maxDD -16.6%
- **OOS**: 183 trades · win 13% · PF 0.91 · expectancy -2.99 ticks (-0.06R) · PnL $-1499 · maxDD -10.4%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.98 | -3.16 | -3.86 | -4.52 | -5.94 |
| vwap_reversion | -1.68 | -3.59 | -4.37 | -5.10 | -6.41 |
| momentum_burst | -0.86 | -2.23 | -2.87 | -3.68 | -5.03 |
| session_drift | -10.91 | -11.99 | -12.53 | -13.06 | -15.44 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._