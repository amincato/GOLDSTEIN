# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-02T00:27:05+00:00 · 5m bars · 523 days (133322 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.2% | 44.9 | 815 |
| london | 20.4% | 41.6 | 843 |
| overlap | 29.6% | 64.3 | 1616 |
| ny | 21.1% | 41.1 | 999 |
| late | 21.2% | 35.9 | 414 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.3, 'target_atr': 2.0}`
- **IS**: 1345 trades · win 40% · PF 0.89 · expectancy -2.05 ticks (-0.07R) · PnL $-9485 · maxDD -48.7%
- **OOS**: 712 trades · win 41% · PF 0.91 · expectancy -6.58 ticks (-0.04R) · PnL $-4023 · maxDD -22.0%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1684 trades · win 55% · PF 0.85 · expectancy -3.06 ticks (-0.07R) · PnL $-13063 · maxDD -56.4%
- **OOS**: 948 trades · win 52% · PF 0.81 · expectancy -8.07 ticks (-0.10R) · PnL $-8997 · maxDD -38.5%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1056 trades · win 36% · PF 0.94 · expectancy -1.86 ticks (-0.04R) · PnL $-4754 · maxDD -31.0%
- **OOS**: 783 trades · win 33% · PF 0.87 · expectancy -5.32 ticks (-0.08R) · PnL $-6871 · maxDD -31.2%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 311 trades · win 17% · PF 1.37 · expectancy 6.86 ticks (0.30R) · PnL $11800 · maxDD -16.6%
- **OOS**: 178 trades · win 13% · PF 0.91 · expectancy -5.77 ticks (-0.04R) · PnL $-1444 · maxDD -15.4%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.85 | -3.01 | -3.72 | -4.38 | -5.82 |
| vwap_reversion | -1.68 | -3.64 | -4.43 | -5.18 | -6.50 |
| momentum_burst | -1.00 | -2.40 | -3.03 | -3.87 | -5.34 |
| session_drift | -9.25 | -10.33 | -10.87 | -11.41 | -13.83 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._