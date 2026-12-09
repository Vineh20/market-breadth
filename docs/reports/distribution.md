# IBD Distribution Day Monitor Report

- **As of:** 2026-12-08
- **Overall Risk Level:** **SEVERE**
- **Primary Signal Symbol:** QQQ
- **Generated At:** 2026-12-09T07:47:36+00:00

## Index Results

### QQQ — risk: **SEVERE**

- Today is Distribution Day: False
- d5 / d15 / d25 = 1 / 4 / 5
- Cluster: within 5/15/25 sessions: 1/4/5
- Trend filters: close_above_21ema=False, close_above_50sma=False, market_below_21ema_or_50ma=True

> QQQ had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 1/4/5. Risk level: SEVERE.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-04 | 654.41 | -2.64% | 34.50% | 2 | 23 | 663.93 | 687.1305 |
| 2026-11-19 | 645.04 | -2.19% | 58.30% | 12 | 13 | 676.49 | 677.292 |
| 2026-11-17 | 656.95 | -0.73% | 27.81% | 14 | 11 | 676.49 | 689.7975000000001 |
| 2026-11-16 | 661.75 | -2.67% | 3.51% | 15 | 10 | 676.49 | 694.8375 |
| 2026-11-13 | 679.89 | -1.20% | 13.11% | 16 | 9 | 688.75 | 713.8845 |

### SPY — risk: **SEVERE**

- Today is Distribution Day: False
- d5 / d15 / d25 = 1 / 5 / 7
- Cluster: within 5/15/25 sessions: 1/5/7
- Trend filters: close_above_21ema=False, close_above_50sma=False, market_below_21ema_or_50ma=True

> SPY had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 1/5/7. Risk level: SEVERE.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-04 | 728.08 | -1.50% | 47.08% | 2 | 23 | 736.2 | 764.484 |
| 2026-11-25 | 716.7 | -0.29% | 13.63% | 8 | 17 | 741.32 | 752.5350000000001 |
| 2026-11-19 | 715.87 | -1.96% | 48.06% | 12 | 13 | 741.32 | 751.6635 |
| 2026-11-17 | 732.44 | -1.01% | 3.51% | 14 | 11 | 741.32 | 769.0620000000001 |
| 2026-11-16 | 739.95 | -1.91% | 78.74% | 15 | 10 | 749.82 | 776.9475000000001 |
| 2026-11-13 | 754.37 | -0.36% | 3.36% | 16 | 9 | 760.12 | 792.0885000000001 |
| 2026-11-05 | 733.0 | -4.41% | 102.64% | 22 | 3 | 765.97 | 769.65 |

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

