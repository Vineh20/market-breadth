# IBD Distribution Day Monitor Report

- **As of:** 2026-12-03
- **Overall Risk Level:** **SEVERE**
- **Primary Signal Symbol:** QQQ
- **Generated At:** 2026-12-04T11:37:28+00:00

## Index Results

### QQQ — risk: **SEVERE**

- Today is Distribution Day: False
- d5 / d15 / d25 = 0 / 4 / 6
- Cluster: within 5/15/25 sessions: 0/4/6
- Trend filters: close_above_21ema=True, close_above_50sma=False, market_below_21ema_or_50ma=False

> QQQ had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 0/4/6. Risk level: SEVERE.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-11-19 | 645.04 | -2.19% | 58.30% | 9 | 16 | 676.49 | 677.292 |
| 2026-11-17 | 656.95 | -0.73% | 27.81% | 11 | 14 | 676.49 | 689.7975000000001 |
| 2026-11-16 | 661.75 | -2.67% | 3.51% | 12 | 13 | 676.49 | 694.8375 |
| 2026-11-13 | 679.89 | -1.20% | 13.11% | 13 | 12 | 688.75 | 713.8845 |
| 2026-10-30 | 690.49 | -3.47% | 122.85% | 23 | 2 | 701.45 | 725.0145 |
| 2026-10-29 | 715.34 | -1.42% | 25.38% | 24 | 1 | 718.07 | 751.1070000000001 |

### SPY — risk: **SEVERE**

- Today is Distribution Day: False
- d5 / d15 / d25 = 1 / 5 / 8
- Cluster: within 5/15/25 sessions: 1/5/8
- Trend filters: close_above_21ema=True, close_above_50sma=False, market_below_21ema_or_50ma=False

> SPY had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 1/5/8. Risk level: SEVERE.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-11-25 | 716.7 | -0.29% | 13.63% | 5 | 20 | 741.32 | 752.5350000000001 |
| 2026-11-19 | 715.87 | -1.96% | 48.06% | 9 | 16 | 741.32 | 751.6635 |
| 2026-11-17 | 732.44 | -1.01% | 3.51% | 11 | 14 | 741.32 | 769.0620000000001 |
| 2026-11-16 | 739.95 | -1.91% | 78.74% | 12 | 13 | 749.82 | 776.9475000000001 |
| 2026-11-13 | 754.37 | -0.36% | 3.36% | 13 | 12 | 760.12 | 792.0885000000001 |
| 2026-11-05 | 733.0 | -4.41% | 102.64% | 19 | 6 | 765.97 | 769.65 |
| 2026-10-30 | 755.72 | -1.77% | 92.80% | 23 | 2 | 775.64 | 793.5060000000001 |
| 2026-10-29 | 769.36 | -0.38% | 33.74% | 24 | 1 | 775.64 | 807.8280000000001 |

## Portfolio Action

- **Instrument:** TQQQ
- **Recommended Action:** CLOSE_TQQQ_OR_HEDGE
- **Exposure:** current 100% → target 25% (delta -75%)
- **Trailing Stop:** 3%
- **Alternative:** SWITCH_TO_QQQ_OR_CASH

> TQQQ targets 3x daily Nasdaq returns. Distribution Day clusters amplify drawdown risk via daily compounding, so exposure is cut faster than for unleveraged QQQ.

## Audit

- **Data Source:** fmp
- **Symbols:** QQQ, SPY
- **Audit Flags:** []
- **Rule Version:** ibd_dd_v1.0

