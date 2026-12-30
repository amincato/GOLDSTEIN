# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-30T13:13:27+00:00 · 5m bars · 546 days (138570 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.1% | 45.1 | 795 |
| london | 20.3% | 41.6 | 825 |
| overlap | 29.7% | 64.4 | 1587 |
| ny | 21.2% | 41.2 | 980 |
| late | 21.4% | 36.0 | 406 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1391 trades · win 40% · PF 0.89 · expectancy -2.16 ticks (-0.07R) · PnL $-9732 · maxDD -48.7%
- **OOS**: 748 trades · win 41% · PF 0.89 · expectancy -6.45 ticks (-0.05R) · PnL $-4927 · maxDD -23.0%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1763 trades · win 55% · PF 0.87 · expectancy -2.38 ticks (-0.07R) · PnL $-12062 · maxDD -56.4%
- **OOS**: 978 trades · win 51% · PF 0.76 · expectancy -9.50 ticks (-0.12R) · PnL $-11239 · maxDD -44.3%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1093 trades · win 36% · PF 0.94 · expectancy -1.70 ticks (-0.04R) · PnL $-4540 · maxDD -31.0%
- **OOS**: 844 trades · win 33% · PF 0.87 · expectancy -5.40 ticks (-0.08R) · PnL $-7717 · maxDD -32.0%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 325 trades · win 17% · PF 1.31 · expectancy 2.94 ticks (0.26R) · PnL $10477 · maxDD -16.6%
- **OOS**: 183 trades · win 13% · PF 0.91 · expectancy -3.20 ticks (-0.06R) · PnL $-1491 · maxDD -9.9%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.98 | -3.01 | -3.71 | -4.42 | -5.84 |
| vwap_reversion | -1.71 | -3.67 | -4.45 | -5.18 | -6.49 |
| momentum_burst | -1.41 | -2.78 | -3.42 | -4.07 | -5.30 |
| session_drift | -10.84 | -11.91 | -12.45 | -12.99 | -15.36 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._