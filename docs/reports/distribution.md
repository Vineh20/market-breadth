# IBD Distribution Day Monitor Report

- **As of:** 2026-12-16
- **Overall Risk Level:** **SEVERE**
- **Primary Signal Symbol:** QQQ
- **Generated At:** 2026-12-17T03:22:30+00:00

## Index Results

### QQQ — risk: **SEVERE**

- Today is Distribution Day: False
- d5 / d15 / d25 = 2 / 3 / 7
- Cluster: within 5/15/25 sessions: 2/3/7
- Trend filters: close_above_21ema=False, close_above_50sma=False, market_below_21ema_or_50ma=True

> QQQ had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 2/3/7. Risk level: SEVERE.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-15 | 626.53 | -0.83% | 10.18% | 1 | 24 | 641.92 | 657.8565 |
| 2026-12-10 | 632.6 | -3.23% | 31.12% | 4 | 21 | 657.43 | 664.23 |
| 2026-12-04 | 654.41 | -2.64% | 34.50% | 8 | 17 | 663.93 | 687.1305 |
| 2026-11-19 | 645.04 | -2.19% | 58.30% | 18 | 7 | 676.49 | 677.292 |
| 2026-11-17 | 656.95 | -0.73% | 27.81% | 20 | 5 | 676.49 | 689.7975000000001 |
| 2026-11-16 | 661.75 | -2.67% | 3.51% | 21 | 4 | 676.49 | 694.8375 |
| 2026-11-13 | 679.89 | -1.20% | 13.11% | 22 | 3 | 688.75 | 713.8845 |

### SPY — risk: **SEVERE**

- Today is Distribution Day: False
- d5 / d15 / d25 = 2 / 4 / 8
- Cluster: within 5/15/25 sessions: 2/4/8
- Trend filters: close_above_21ema=False, close_above_50sma=False, market_below_21ema_or_50ma=True

> SPY had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 2/4/8. Risk level: SEVERE.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-15 | 688.57 | -1.27% | 46.45% | 1 | 24 | 701.89 | 722.9985 |
| 2026-12-10 | 703.5 | -2.93% | 49.94% | 4 | 21 | 725.58 | 738.6750000000001 |
| 2026-12-04 | 728.08 | -1.50% | 47.08% | 8 | 17 | 736.2 | 764.484 |
| 2026-11-25 | 716.7 | -0.29% | 13.63% | 14 | 11 | 741.32 | 752.5350000000001 |
| 2026-11-19 | 715.87 | -1.96% | 48.06% | 18 | 7 | 741.32 | 751.6635 |
| 2026-11-17 | 732.44 | -1.01% | 3.51% | 20 | 5 | 741.32 | 769.0620000000001 |
| 2026-11-16 | 739.95 | -1.91% | 78.74% | 21 | 4 | 749.82 | 776.9475000000001 |
| 2026-11-13 | 754.37 | -0.36% | 3.36% | 22 | 3 | 760.12 | 792.0885000000001 |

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

