# PEAD Screener Report - Post-Earnings Announcement Drift
**Generated:** 2026-12-20 18:11:48
**Mode:** A (FMP Earnings Calendar)
**Lookback:** 14 days
**Watch Window:** 5 weeks

---

## Summary

| Stage | Count |
|-------|-------|
| Total Screened | 1 |
| BREAKOUT | 0 |
| SIGNAL_READY | 1 |
| MONITORING | 0 |
| EXPIRED | 0 |
| Timing unknown | 0 of 4 |

---

## BREAKOUT (0 stocks)
*Price has broken above the red candle high on a green weekly candle*

No stocks in this stage.

---

## SIGNAL_READY (1 stock)
*Red candle pullback identified, awaiting breakout*

### 1. ADBE [DEVELOPING]
**Price:** $205.09 | **Earnings:** 2026-12-09 (amc) | **Gap:** -5.0% | **Weeks Since:** 1
**PEAD Score:** 55.5/100 (Developing)

| Component | Score | Weight | Weighted |
|-----------|-------|--------|----------|
| Setup Quality | 55 | 30% | 16.5 |
| Breakout Strength | 0 | 25% | 0.0 |
| Liquidity | 100 | 25% | 25.0 |
| Risk/Reward | 70 | 20% | 14.0 |

**Red Candle:** Week of 2026-12-14 | High: $213.07 | Low: $194.89

**Trade Setup:**
- Trigger: Close above $213.07 on green weekly candle
- Stop (if triggered): $194.89
- Action: Set alert at red candle high
- Guidance: Watchlist, wait for cleaner breakout

---

---

## MONITORING (0 stocks)
*Post-earnings gap-up, no red candle yet*

No stocks in this stage.

---

## EXPIRED (0 stocks)
*Beyond the monitoring window*

No stocks in this stage.

---

## API Usage
- **API Calls Made:** 9
- **Budget Remaining:** 191
- **Cache Entries:** 9

---

## Methodology

This screener identifies Post-Earnings Announcement Drift (PEAD) setups:

1. **Setup Quality** (30%) - Earnings gap quality and weekly pattern formation
2. **Breakout Strength** (25%) - Price breakout above red candle high with volume
3. **Liquidity** (25%) - ADV20, average volume, and price thresholds
4. **Risk/Reward** (20%) - Entry/stop/target risk-reward ratio

For detailed methodology, see the PEAD strategy reference in the pead-screener skill directory.

---

**Disclaimer:** This screener is for educational and informational purposes only. Not investment advice. Always conduct your own research and consult a financial advisor before making investment decisions. Past patterns do not guarantee future results.
