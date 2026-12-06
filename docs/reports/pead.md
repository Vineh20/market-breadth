# PEAD Screener Report - Post-Earnings Announcement Drift
**Generated:** 2026-12-06 21:39:52
**Mode:** A (FMP Earnings Calendar)
**Lookback:** 14 days
**Watch Window:** 5 weeks

---

## Summary

| Stage | Count |
|-------|-------|
| Total Screened | 3 |
| BREAKOUT | 0 |
| SIGNAL_READY | 1 |
| MONITORING | 2 |
| EXPIRED | 0 |
| Timing unknown | 0 of 4 |

---

## BREAKOUT (0 stocks)
*Price has broken above the red candle high on a green weekly candle*

No stocks in this stage.

---

## SIGNAL_READY (1 stock)
*Red candle pullback identified, awaiting breakout*

### 1. BILI 
**Price:** $11.59 | **Earnings:** 2026-11-24 (bmo) | **Gap:** -5.8% | **Weeks Since:** 1
**PEAD Score:** 50.2/100 (Weak)

| Component | Score | Weight | Weighted |
|-----------|-------|--------|----------|
| Setup Quality | 50 | 30% | 15.0 |
| Breakout Strength | 0 | 25% | 0.0 |
| Liquidity | 85 | 25% | 21.2 |
| Risk/Reward | 70 | 20% | 14.0 |

**Red Candle:** Week of 2026-11-30 | High: $12.21 | Low: $11.52

**Trade Setup:**
- Trigger: Close above $12.21 on green weekly candle
- Stop (if triggered): $11.52
- Action: Set alert at red candle high
- Guidance: Not actionable

---

---

## MONITORING (2 stocks)
*Post-earnings gap-up, no red candle yet*

### 1. DOCU 
**Price:** $88.28 | **Earnings:** 2026-12-03 (amc) | **Gap:** +14.3% | **Weeks Since:** 0
**PEAD Score:** 52.5/100 (Weak)

| Component | Score | Weight | Weighted |
|-----------|-------|--------|----------|
| Setup Quality | 75 | 30% | 22.5 |
| Breakout Strength | 0 | 25% | 0.0 |
| Liquidity | 100 | 25% | 25.0 |
| Risk/Reward | 25 | 20% | 5.0 |

**Red Candle:** Not yet formed

**Trade Setup:**
- Action: Monitor for red candle formation
- Guidance: Not actionable

---

### 2. NIO 
**Price:** $2.40 | **Earnings:** 2026-12-01 (bmo) | **Gap:** -4.5% | **Weeks Since:** 0
**PEAD Score:** 25.5/100 (Weak)

| Component | Score | Weight | Weighted |
|-----------|-------|--------|----------|
| Setup Quality | 35 | 30% | 10.5 |
| Breakout Strength | 0 | 25% | 0.0 |
| Liquidity | 40 | 25% | 10.0 |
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
