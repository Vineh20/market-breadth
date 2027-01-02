# IBD Distribution Day Monitor Report

- **As of:** 2026-12-31
- **Overall Risk Level:** **SEVERE**
- **Primary Signal Symbol:** QQQ
- **Generated At:** 2027-01-02T03:35:12+00:00

## Index Results

### QQQ — risk: **HIGH**

- Today is Distribution Day: True
- d5 / d15 / d25 = 3 / 3 / 4
- Cluster: within 5/15/25 sessions: 3/3/4
- Trend filters: close_above_21ema=False, close_above_50sma=False, market_below_21ema_or_50ma=True

> QQQ had a Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 3/3/4. Risk level: HIGH.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-31 | 662.52 | -1.06% | 13.96% | 0 | 25 | 669.53 | 695.646 |
| 2026-12-30 | 669.63 | -0.75% | 19.78% | 1 | 24 | 677.92 | 703.1115 |
| 2026-12-28 | 678.67 | -0.32% | 53.38% | 3 | 22 | 679.38 | 712.6034999999999 |
| 2026-12-04 | 653.2699 | -2.64% | 34.50% | 18 | 7 | 683.49 | 685.933395 |

### SPY — risk: **SEVERE**

- Today is Distribution Day: True
- d5 / d15 / d25 = 3 / 3 / 5
- Cluster: within 5/15/25 sessions: 3/3/5
- Trend filters: close_above_21ema=False, close_above_50sma=False, market_below_21ema_or_50ma=True

> SPY had a Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 3/3/5. Risk level: SEVERE.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-31 | 723.41 | -0.85% | 29.79% | 0 | 25 | 729.18 | 759.5805 |
| 2026-12-30 | 729.61 | -0.90% | 54.02% | 1 | 24 | 736.98 | 766.0905 |
| 2026-12-28 | 738.58 | -0.22% | 36.47% | 3 | 22 | 739.12 | 775.5090000000001 |
| 2026-12-04 | 725.714 | -1.50% | 47.08% | 18 | 7 | 740.47 | 761.9997000000001 |
| 2026-11-25 | 714.371 | -0.29% | 13.63% | 24 | 1 | 740.47 | 750.08955 |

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

