# PEAD Screener Report - Post-Earnings Announcement Drift
**Generated:** 2026-11-29 21:36:34
**Mode:** A (FMP Earnings Calendar)
**Lookback:** 14 days
**Watch Window:** 5 weeks

---

## Summary

| Stage | Count |
|-------|-------|
| Total Screened | 2 |
| BREAKOUT | 0 |
| SIGNAL_READY | 1 |
| MONITORING | 1 |
| EXPIRED | 0 |
| Timing unknown | 0 of 9 |

---

## BREAKOUT (0 stocks)
*Price has broken above the red candle high on a green weekly candle*

No stocks in this stage.

---

## SIGNAL_READY (1 stock)
*Red candle pullback identified, awaiting breakout*

### 1. FUBO 
**Price:** $5.25 | **Earnings:** 2026-11-17 (bmo) | **Gap:** +4.9% | **Weeks Since:** 1
**PEAD Score:** 35.8/100 (Weak)

| Component | Score | Weight | Weighted |
|-----------|-------|--------|----------|
| Setup Quality | 60 | 30% | 18.0 |
| Breakout Strength | 0 | 25% | 0.0 |
| Liquidity | 15 | 25% | 3.8 |
| Risk/Reward | 70 | 20% | 14.0 |

**Red Candle:** Week of 2026-11-23 | High: $5.87 | Low: $5.00

**Trade Setup:**
- Trigger: Close above $5.87 on green weekly candle
- Stop (if triggered): $5.00
- Action: Set alert at red candle high
- Guidance: Not actionable

---

---

## MONITORING (1 stock)
*Post-earnings gap-up, no red candle yet*

### 1. BILI 
**Price:** $12.20 | **Earnings:** 2026-11-24 (bmo) | **Gap:** -5.8% | **Weeks Since:** 0
**PEAD Score:** 36.8/100 (Weak)

| Component | Score | Weight | Weighted |
|-----------|-------|--------|----------|
| Setup Quality | 35 | 30% | 10.5 |
| Breakout Strength | 0 | 25% | 0.0 |
| Liquidity | 85 | 25% | 21.2 |
| Risk/Reward | 25 | 20% | 5.0 |

**Red Candle:** Not yet formed

**Trade Setup:**
- Action: Monitor for red candle formation
- Guidance: Not actionable

---

---

## EXPIRED (0 stocks)
*Beyond the monitoring window*

No stocks in this stage.

---

## API Usage
- **API Calls Made:** 19
- **Budget Remaining:** 181
- **Cache Entries:** 19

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
