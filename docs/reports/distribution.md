# IBD Distribution Day Monitor Report

- **As of:** 2026-12-23
- **Overall Risk Level:** **HIGH**
- **Primary Signal Symbol:** QQQ
- **Generated At:** 2026-12-24T03:30:19+00:00

## Index Results

### QQQ — risk: **NORMAL**

- Today is Distribution Day: False
- d5 / d15 / d25 = 0 / 1 / 2
- Cluster: within 5/15/25 sessions: 0/1/2
- Trend filters: close_above_21ema=True, close_above_50sma=True, market_below_21ema_or_50ma=False

> QQQ had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 0/1/2. Risk level: NORMAL.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-04 | 653.2699 | -2.64% | 34.50% | 13 | 12 | 681.6 | 685.933395 |
| 2026-11-17 | 655.8055 | -0.73% | 27.81% | 25 | 0 | 681.6 | 688.5957750000001 |

### SPY — risk: **HIGH**

- Today is Distribution Day: False
- d5 / d15 / d25 = 0 / 2 / 5
- Cluster: within 5/15/25 sessions: 0/2/5
- Trend filters: close_above_21ema=True, close_above_50sma=False, market_below_21ema_or_50ma=False

> SPY had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 0/2/5. Risk level: HIGH.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-10 | 701.2138 | -2.93% | 49.94% | 9 | 16 | 734.82 | 736.27449 |
| 2026-12-04 | 725.714 | -1.50% | 47.08% | 13 | 12 | 734.82 | 761.9997000000001 |
| 2026-11-25 | 714.371 | -0.29% | 13.63% | 19 | 6 | 738.911 | 750.08955 |
| 2026-11-19 | 713.5436 | -1.96% | 48.06% | 23 | 2 | 738.911 | 749.22078 |
| 2026-11-17 | 730.0598 | -1.01% | 3.51% | 25 | 0 | 738.911 | 766.5627900000001 |

## Portfolio Action

- **Instrument:** TQQQ
- **Recommended Action:** REDUCE_EXPOSURE
- **Exposure:** current 100% → target 50% (delta -50%)
- **Trailing Stop:** 5%
- **Alternative:** SWITCH_PARTIAL_TO_QQQ

> TQQQ targets 3x daily Nasdaq returns. Distribution Day clusters amplify drawdown risk via daily compounding, so exposure is cut faster than for unleveraged QQQ.

## Audit

- **Data Source:** fmp
- **Symbols:** QQQ, SPY
- **Audit Flags:** []
- **Rule Version:** ibd_dd_v1.0

