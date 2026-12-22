# IBD Distribution Day Monitor Report

- **As of:** 2026-12-21
- **Overall Risk Level:** **SEVERE**
- **Primary Signal Symbol:** QQQ
- **Generated At:** 2026-12-22T04:01:07+00:00

## Index Results

### QQQ — risk: **CAUTION**

- Today is Distribution Day: False
- d5 / d15 / d25 = 0 / 1 / 4
- Cluster: within 5/15/25 sessions: 0/1/4
- Trend filters: close_above_21ema=True, close_above_50sma=True, market_below_21ema_or_50ma=False

> QQQ had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 0/1/4. Risk level: CAUTION.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-04 | 653.2699 | -2.64% | 34.50% | 11 | 14 | 681.6 | 685.933395 |
| 2026-11-17 | 655.8055 | -0.73% | 27.81% | 23 | 2 | 681.6 | 688.5957750000001 |
| 2026-11-16 | 660.5972 | -2.67% | 3.51% | 24 | 1 | 681.6 | 693.62706 |
| 2026-11-13 | 678.7056 | -1.20% | 13.11% | 25 | 0 | 687.5501 | 712.64088 |

### SPY — risk: **SEVERE**

- Today is Distribution Day: False
- d5 / d15 / d25 = 0 / 2 / 7
- Cluster: within 5/15/25 sessions: 0/2/7
- Trend filters: close_above_21ema=True, close_above_50sma=False, market_below_21ema_or_50ma=False

> SPY had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 0/2/7. Risk level: SEVERE.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-10 | 701.2138 | -2.93% | 49.94% | 7 | 18 | 733.45 | 736.27449 |
| 2026-12-04 | 725.714 | -1.50% | 47.08% | 11 | 14 | 733.8076 | 761.9997000000001 |
| 2026-11-25 | 714.371 | -0.29% | 13.63% | 17 | 8 | 738.911 | 750.08955 |
| 2026-11-19 | 713.5436 | -1.96% | 48.06% | 21 | 4 | 738.911 | 749.22078 |
| 2026-11-17 | 730.0598 | -1.01% | 3.51% | 23 | 2 | 738.911 | 766.5627900000001 |
| 2026-11-16 | 737.5454 | -1.91% | 78.74% | 24 | 1 | 747.3833 | 774.42267 |
| 2026-11-13 | 751.9185 | -0.36% | 3.36% | 25 | 0 | 757.6498 | 789.5144250000001 |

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

