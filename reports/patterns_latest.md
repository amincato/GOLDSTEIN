# GOLDSTEIN — Intraday Seasonality Mining
_60m bars · 862 days · data: cache · 500 bootstrap draws_

## Hour-of-day effects (UTC)
| Hour | n | mean (bps) | ann. if held | t-stat | hit rate |
|---|---|---|---|---|---|
| 15 | 710 | -3.46 | -8.7% | -2.30 | 50% |
| 20 | 698 | +2.10 | +5.3% | +2.08 | 52% |
| 23 | 700 | +2.55 | +6.4% | +2.03 | 53% |
| 05 | 704 | -2.05 | -5.2% | -1.77 | 51% |
| 11 | 715 | +1.63 | +4.1% | +1.64 | 54% |
| 06 | 709 | +1.51 | +3.8% | +1.53 | 53% |
| 07 | 700 | +1.49 | +3.8% | +1.42 | 50% |
| 02 | 699 | -1.54 | -3.9% | -1.41 | 48% |

## Day-of-week (daily totals)
| Day | n | mean (bps) | t-stat | hit rate |
|---|---|---|---|---|
| Mon | 144 | +11.5 | +1.08 | 54% |
| Tue | 146 | +4.7 | +0.40 | 53% |
| Wed | 144 | +16.5 | +1.37 | 53% |
| Thu | 144 | +2.8 | +0.22 | 51% |
| Fri | 143 | +1.2 | +0.09 | 55% |

## Reality check (multiple-testing control)
- Best hour: **15 UTC** (t = -2.30)
- Familywise |t| threshold at 5%: 3.34
- Reality-check p-value for the best pattern: **0.380**
- **No hour-of-day pattern survives multiple-testing control.** Apparent seasonality in the raw table is consistent with chance.

---
_A pattern that does not survive the reality check must not be traded, regardless of how good its row looks._