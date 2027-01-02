# GOLDSTEIN — Intraday Seasonality Mining
_60m bars · 867 days · data: cache · 500 bootstrap draws_

## Hour-of-day effects (UTC)
| Hour | n | mean (bps) | ann. if held | t-stat | hit rate |
|---|---|---|---|---|---|
| 15 | 714 | -3.56 | -9.0% | -2.38 | 50% |
| 20 | 702 | +2.08 | +5.2% | +2.08 | 52% |
| 23 | 704 | +2.49 | +6.3% | +1.99 | 53% |
| 05 | 708 | -2.03 | -5.1% | -1.76 | 51% |
| 11 | 719 | +1.57 | +3.9% | +1.59 | 53% |
| 04 | 704 | +1.03 | +2.6% | +1.58 | 49% |
| 06 | 713 | +1.49 | +3.8% | +1.53 | 53% |
| 07 | 704 | +1.39 | +3.5% | +1.33 | 50% |

## Day-of-week (daily totals)
| Day | n | mean (bps) | t-stat | hit rate |
|---|---|---|---|---|
| Mon | 145 | +11.1 | +1.05 | 54% |
| Tue | 147 | +3.4 | +0.30 | 53% |
| Wed | 145 | +16.0 | +1.34 | 53% |
| Thu | 145 | +3.9 | +0.31 | 51% |
| Fri | 143 | +1.2 | +0.09 | 55% |

## Reality check (multiple-testing control)
- Best hour: **15 UTC** (t = -2.38)
- Familywise |t| threshold at 5%: 3.11
- Reality-check p-value for the best pattern: **0.326**
- **No hour-of-day pattern survives multiple-testing control.** Apparent seasonality in the raw table is consistent with chance.

---
_A pattern that does not survive the reality check must not be traded, regardless of how good its row looks._