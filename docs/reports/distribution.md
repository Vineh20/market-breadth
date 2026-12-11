# IBD Distribution Day Monitor Report

- **As of:** 2026-12-10
- **Overall Risk Level:** **SEVERE**
- **Primary Signal Symbol:** QQQ
- **Generated At:** 2026-12-11T12:10:58+00:00

## Index Results

### QQQ — risk: **SEVERE**

- Today is Distribution Day: True
- d5 / d15 / d25 = 2 / 3 / 6
- Cluster: within 5/15/25 sessions: 2/3/6
- Trend filters: close_above_21ema=False, close_above_50sma=False, market_below_21ema_or_50ma=True

> QQQ had a Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 2/3/6. Risk level: SEVERE.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-10 | 632.6 | -3.23% | 29.42% | 0 | 25 | 657.43 | 664.23 |
| 2026-12-04 | 654.41 | -2.64% | 34.50% | 4 | 21 | 663.93 | 687.1305 |
| 2026-11-19 | 645.04 | -2.19% | 58.30% | 14 | 11 | 676.49 | 677.292 |
| 2026-11-17 | 656.95 | -0.73% | 27.81% | 16 | 9 | 676.49 | 689.7975000000001 |
| 2026-11-16 | 661.75 | -2.67% | 3.51% | 17 | 8 | 676.49 | 694.8375 |
| 2026-11-13 | 679.89 | -1.20% | 13.11% | 18 | 7 | 688.75 | 713.8845 |

### SPY — risk: **SEVERE**

- Today is Distribution Day: True
- d5 / d15 / d25 = 2 / 4 / 8
- Cluster: within 5/15/25 sessions: 2/4/8
- Trend filters: close_above_21ema=False, close_above_50sma=False, market_below_21ema_or_50ma=True

> SPY had a Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 2/4/8. Risk level: SEVERE.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-10 | 703.5 | -2.93% | 49.36% | 0 | 25 | 725.58 | 738.6750000000001 |
| 2026-12-04 | 728.08 | -1.50% | 47.08% | 4 | 21 | 736.2 | 764.484 |
| 2026-11-25 | 716.7 | -0.29% | 13.63% | 10 | 15 | 741.32 | 752.5350000000001 |
| 2026-11-19 | 715.87 | -1.96% | 48.06% | 14 | 11 | 741.32 | 751.6635 |
| 2026-11-17 | 732.44 | -1.01% | 3.51% | 16 | 9 | 741.32 | 769.0620000000001 |
| 2026-11-16 | 739.95 | -1.91% | 78.74% | 17 | 8 | 749.82 | 776.9475000000001 |
| 2026-11-13 | 754.37 | -0.36% | 3.36% | 18 | 7 | 760.12 | 792.0885000000001 |
| 2026-11-05 | 733.0 | -4.41% | 102.64% | 24 | 1 | 765.97 | 769.65 |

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

