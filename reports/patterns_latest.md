# GOLDSTEIN — Intraday Seasonality Mining
_60m bars · 851 days · data: cache · 500 bootstrap draws_

## Hour-of-day effects (UTC)
| Hour | n | mean (bps) | ann. if held | t-stat | hit rate |
|---|---|---|---|---|---|
| 15 | 701 | -3.36 | -8.5% | -2.21 | 50% |
| 20 | 690 | +2.13 | +5.4% | +2.10 | 52% |
| 23 | 690 | +2.56 | +6.5% | +2.02 | 53% |
| 05 | 696 | -2.11 | -5.3% | -1.81 | 51% |
| 06 | 701 | +1.60 | +4.0% | +1.62 | 53% |
| 11 | 705 | +1.61 | +4.1% | +1.60 | 53% |
| 04 | 691 | +0.96 | +2.4% | +1.48 | 49% |
| 02 | 690 | -1.54 | -3.9% | -1.41 | 48% |

## Day-of-week (daily totals)
| Day | n | mean (bps) | t-stat | hit rate |
|---|---|---|---|---|
| Mon | 142 | +14.2 | +1.33 | 55% |
| Tue | 144 | +4.5 | +0.38 | 53% |
| Wed | 142 | +17.2 | +1.41 | 54% |
| Thu | 142 | +2.0 | +0.15 | 50% |
| Fri | 142 | +1.8 | +0.13 | 55% |

## Reality check (multiple-testing control)
- Best hour: **15 UTC** (t = -2.21)
- Familywise |t| threshold at 5%: 2.99
- Reality-check p-value for the best pattern: **0.456**
- **No hour-of-day pattern survives multiple-testing control.** Apparent seasonality in the raw table is consistent with chance.

---
_A pattern that does not survive the reality check must not be traded, regardless of how good its row looks._