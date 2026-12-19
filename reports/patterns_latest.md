# GOLDSTEIN — Intraday Seasonality Mining
_60m bars · 857 days · data: cache · 500 bootstrap draws_

## Hour-of-day effects (UTC)
| Hour | n | mean (bps) | ann. if held | t-stat | hit rate |
|---|---|---|---|---|---|
| 15 | 705 | -3.45 | -8.7% | -2.28 | 50% |
| 20 | 694 | +2.18 | +5.5% | +2.15 | 52% |
| 23 | 696 | +2.53 | +6.4% | +2.00 | 53% |
| 05 | 701 | -2.07 | -5.2% | -1.78 | 51% |
| 11 | 712 | +1.65 | +4.1% | +1.65 | 54% |
| 06 | 706 | +1.54 | +3.9% | +1.56 | 53% |
| 04 | 696 | +0.93 | +2.4% | +1.44 | 48% |
| 02 | 695 | -1.57 | -3.9% | -1.43 | 48% |

## Day-of-week (daily totals)
| Day | n | mean (bps) | t-stat | hit rate |
|---|---|---|---|---|
| Mon | 143 | +12.6 | +1.18 | 55% |
| Tue | 145 | +5.1 | +0.44 | 54% |
| Wed | 143 | +16.3 | +1.35 | 53% |
| Thu | 143 | +2.6 | +0.20 | 50% |
| Fri | 143 | +1.5 | +0.11 | 55% |

## Reality check (multiple-testing control)
- Best hour: **15 UTC** (t = -2.28)
- Familywise |t| threshold at 5%: 3.02
- Reality-check p-value for the best pattern: **0.432**
- **No hour-of-day pattern survives multiple-testing control.** Apparent seasonality in the raw table is consistent with chance.

---
_A pattern that does not survive the reality check must not be traded, regardless of how good its row looks._