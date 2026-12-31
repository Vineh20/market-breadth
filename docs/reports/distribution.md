# IBD Distribution Day Monitor Report

- **As of:** 2026-12-30
- **Overall Risk Level:** **HIGH**
- **Primary Signal Symbol:** QQQ
- **Generated At:** 2026-12-31T03:47:01+00:00

## Index Results

### QQQ — risk: **HIGH**

- Today is Distribution Day: True
- d5 / d15 / d25 = 2 / 2 / 3
- Cluster: within 5/15/25 sessions: 2/2/3
- Trend filters: close_above_21ema=True, close_above_50sma=True, market_below_21ema_or_50ma=False

> QQQ had a Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 2/2/3. Risk level: HIGH.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-30 | 669.63 | -0.75% | 19.28% | 0 | 25 | 677.92 | 703.1115 |
| 2026-12-28 | 678.67 | -0.32% | 53.38% | 2 | 23 | 679.38 | 712.6034999999999 |
| 2026-12-04 | 653.2699 | -2.64% | 34.50% | 17 | 8 | 683.49 | 685.933395 |

### SPY — risk: **HIGH**

- Today is Distribution Day: True
- d5 / d15 / d25 = 2 / 2 / 4
- Cluster: within 5/15/25 sessions: 2/2/4
- Trend filters: close_above_21ema=True, close_above_50sma=False, market_below_21ema_or_50ma=False

> SPY had a Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 2/2/4. Risk level: HIGH.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-30 | 729.61 | -0.90% | 53.83% | 0 | 25 | 736.98 | 766.0905 |
| 2026-12-28 | 738.58 | -0.22% | 36.47% | 2 | 23 | 739.12 | 775.5090000000001 |
| 2026-12-04 | 725.714 | -1.50% | 47.08% | 17 | 8 | 740.47 | 761.9997000000001 |
| 2026-11-25 | 714.371 | -0.29% | 13.63% | 23 | 2 | 740.47 | 750.08955 |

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

