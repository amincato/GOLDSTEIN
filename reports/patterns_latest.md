# GOLDSTEIN — Intraday Seasonality Mining
_60m bars · 839 days · data: cache · 500 bootstrap draws_

## Hour-of-day effects (UTC)
| Hour | n | mean (bps) | ann. if held | t-stat | hit rate |
|---|---|---|---|---|---|
| 23 | 680 | +2.57 | +6.5% | +2.06 | 54% |
| 20 | 680 | +1.75 | +4.4% | +1.94 | 52% |
| 15 | 690 | -2.85 | -7.2% | -1.87 | 51% |
| 11 | 695 | +1.60 | +4.0% | +1.58 | 53% |
| 05 | 685 | -1.75 | -4.4% | -1.49 | 52% |
| 04 | 681 | +0.94 | +2.4% | +1.47 | 48% |
| 02 | 680 | -1.56 | -3.9% | -1.43 | 48% |
| 07 | 682 | +1.47 | +3.7% | +1.40 | 50% |

## Day-of-week (daily totals)
| Day | n | mean (bps) | t-stat | hit rate |
|---|---|---|---|---|
| Mon | 140 | +16.4 | +1.55 | 56% |
| Tue | 142 | +5.5 | +0.47 | 54% |
| Wed | 140 | +15.2 | +1.24 | 53% |
| Thu | 140 | +3.4 | +0.27 | 50% |
| Fri | 140 | -0.3 | -0.02 | 54% |

## Reality check (multiple-testing control)
- Best hour: **23 UTC** (t = +2.06)
- Familywise |t| threshold at 5%: 2.97
- Reality-check p-value for the best pattern: **0.642**
- **No hour-of-day pattern survives multiple-testing control.** Apparent seasonality in the raw table is consistent with chance.

---
_A pattern that does not survive the reality check must not be traded, regardless of how good its row looks._