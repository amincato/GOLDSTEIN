# GOLDSTEIN — Intraday Scalping Validation
_Generated 2026-12-11T22:28:24+00:00 · 5m bars · 531 days (135519 bars) · contract MGC · data: cache_

## Session profile (when the market pays)
| Session | ann. vol | avg range (ticks) | avg volume |
|---|---|---|---|
| asia | 23.3% | 45.2 | 808 |
| london | 20.5% | 41.7 | 837 |
| overlap | 29.9% | 64.6 | 1608 |
| ny | 21.4% | 41.3 | 993 |
| late | 21.6% | 36.2 | 412 |

## Walk-forward (params chosen in-sample, judged out-of-sample)
### orb
- params: `{'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1412 trades · win 35% · PF 0.91 · expectancy -0.59 ticks (-0.07R) · PnL $-9727 · maxDD -58.6%
- **OOS**: 773 trades · win 35% · PF 0.91 · expectancy -6.45 ticks (-0.06R) · PnL $-4373 · maxDD -21.9%

### vwap_reversion
- params: `{'z_entry': 1.8, 'stop_atr': 1.5, 'target_atr': 1.2}`
- **IS**: 1713 trades · win 55% · PF 0.86 · expectancy -2.65 ticks (-0.07R) · PnL $-12404 · maxDD -56.4%
- **OOS**: 965 trades · win 52% · PF 0.79 · expectancy -8.27 ticks (-0.10R) · PnL $-9675 · maxDD -39.9%

### momentum_burst
- params: `{'range_trigger': 1.8, 'stop_atr': 1.0, 'target_atr': 2.0}`
- **IS**: 1066 trades · win 36% · PF 0.95 · expectancy -1.07 ticks (-0.03R) · PnL $-3824 · maxDD -31.0%
- **OOS**: 820 trades · win 33% · PF 0.88 · expectancy -5.82 ticks (-0.08R) · PnL $-7122 · maxDD -32.3%

### session_drift
- params: `{'entry_hour': 0, 'direction': 1}`
- **IS**: 316 trades · win 17% · PF 1.35 · expectancy 5.92 ticks (0.29R) · PnL $11450 · maxDD -16.6%
- **OOS**: 180 trades · win 13% · PF 0.92 · expectancy -5.92 ticks (-0.04R) · PnL $-1292 · maxDD -13.5%

## Cost sensitivity (expectancy in ticks vs spread)
| Strategy | 0.0 | 1.0 | 1.5 | 2.0 | 3.0 ticks |
|---|---|---|---|---|---|
| orb | -0.70 | -2.84 | -3.54 | -4.20 | -5.70 |
| vwap_reversion | -1.46 | -3.39 | -4.19 | -4.92 | -6.24 |
| momentum_burst | -0.96 | -2.35 | -2.99 | -3.82 | -5.18 |
| session_drift | -9.98 | -11.05 | -11.59 | -12.13 | -14.54 |

## Verdict
- **No strategy survives out-of-sample at realistic costs on this sample.** That is a result, not a failure of the tool: do not scalp this market with these setups until an edge shows up.

---
_Research tooling, not investment advice. Intraday leverage on futures can lose more than the margin posted._