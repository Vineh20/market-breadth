# IBD Distribution Day Monitor Report

- **As of:** 2026-12-24
- **Overall Risk Level:** **CAUTION**
- **Primary Signal Symbol:** QQQ
- **Generated At:** 2026-12-25T03:16:16+00:00

## Index Results

### QQQ — risk: **NORMAL**

- Today is Distribution Day: False
- d5 / d15 / d25 = 0 / 1 / 1
- Cluster: within 5/15/25 sessions: 0/1/1
- Trend filters: close_above_21ema=True, close_above_50sma=True, market_below_21ema_or_50ma=False

> QQQ had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 0/1/1. Risk level: NORMAL.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-04 | 653.2699 | -2.64% | 34.50% | 14 | 11 | 683.49 | 685.933395 |

### SPY — risk: **CAUTION**

- Today is Distribution Day: False
- d5 / d15 / d25 = 0 / 1 / 3
- Cluster: within 5/15/25 sessions: 0/1/3
- Trend filters: close_above_21ema=True, close_above_50sma=True, market_below_21ema_or_50ma=False

> SPY had no Distribution Day today. Active Distribution Days within the last 5/15/25 sessions: 0/1/3. Risk level: CAUTION.

#### Active Distribution Days

| date | close | pct_change | volume_change_pct | age | expires_in | high_since | invalidation_price |
|------|-------|------------|-------------------|-----|------------|------------|---------------------|
| 2026-12-04 | 725.714 | -1.50% | 47.08% | 14 | 11 | 740.47 | 761.9997000000001 |
| 2026-11-25 | 714.371 | -0.29% | 13.63% | 20 | 5 | 740.47 | 750.08955 |
| 2026-11-19 | 713.5436 | -1.96% | 48.06% | 24 | 1 | 740.47 | 749.22078 |

## Portfolio Action

- **Instrument:** TQQQ
- **Recommended Action:** AVOID_NEW_ADDS
- **Exposure:** current 100% → target 75% (delta -25%)
- **Trailing Stop:** 7%

> TQQQ targets 3x daily Nasdaq returns. Distribution Day clusters amplify drawdown risk via daily compounding, so exposure is cut faster than for unleveraged QQQ.

## Audit

- **Data Source:** fmp
- **Symbols:** QQQ, SPY
- **Audit Flags:** []
- **Rule Version:** ibd_dd_v1.0

