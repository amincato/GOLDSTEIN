# GOLDSTEIN — Intraday Seasonality Mining
_60m bars · 845 days · data: cache · 500 bootstrap draws_

## Hour-of-day effects (UTC)
| Hour | n | mean (bps) | ann. if held | t-stat | hit rate |
|---|---|---|---|---|---|
| 15 | 695 | -3.19 | -8.0% | -2.10 | 50% |
| 23 | 685 | +2.58 | +6.5% | +2.05 | 54% |
| 20 | 684 | +1.63 | +4.1% | +1.82 | 52% |
| 05 | 691 | -2.01 | -5.1% | -1.71 | 51% |
| 11 | 699 | +1.59 | +4.0% | +1.57 | 53% |
| 04 | 685 | +0.98 | +2.5% | +1.52 | 48% |
| 06 | 696 | +1.50 | +3.8% | +1.51 | 53% |
| 02 | 685 | -1.59 | -4.0% | -1.45 | 48% |

## Day-of-week (daily totals)
| Day | n | mean (bps) | t-stat | hit rate |
|---|---|---|---|---|
| Mon | 141 | +14.8 | +1.39 | 55% |
| Tue | 143 | +5.0 | +0.43 | 54% |
| Wed | 141 | +16.0 | +1.31 | 53% |
| Thu | 141 | +5.0 | +0.40 | 50% |
| Fri | 141 | -1.6 | -0.11 | 54% |

## Reality check (multiple-testing control)
- Best hour: **15 UTC** (t = -2.10)
- Familywise |t| threshold at 5%: 3.07
- Reality-check p-value for the best pattern: **0.558**
- **No hour-of-day pattern survives multiple-testing control.** Apparent seasonality in the raw table is consistent with chance.

---
_A pattern that does not survive the reality check must not be traded, regardless of how good its row looks._