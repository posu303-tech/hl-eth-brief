# ETH perp (Hyperliquid) - 2026-12-26 05:20 UTC+05:30 (23:50 UTC)
spot 1,590.55 | mark 1,590.50 | oracle 1,591.34 | OI 655,001.15 ETH (-0.090% vs last run, -2.61% 24h)
funding +0.00023%/hr (~+1.97%/yr, 19th pct of last 500h) | 24h notional $613.4m

## 1) HTF bias - BULLISH (+3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,563.84 / 1,521.24) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 48% of prior range | 0 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 19th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -2.6%, price +1.9%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,432.50 | POC 1,490.25 | VAH 1,580.50 (width 148.00 = 9.30% of spot, 240 bars)
- developing session (99% elapsed): VAL 1,563.00 | POC 1,575.25 | VAH 1,594.00
- session VWAP 1,585.18 (+1s 1,599.87 / -1s 1,570.48) | prior session VWAP 1,559.15
- prior day: PDH 1,603.20 | PDL 1,521.00 | PDC 1,560.50 (PDH swept, PDL intact)
- floor pivots: S3 1,437.73 | S2 1,479.37 | S1 1,519.93 | P 1,561.57 | R1 1,602.13 | R2 1,643.77 | R3 1,684.33
- 1H ATR(14) 14.07 = 0.88% of spot | ATR vs 30d median x0.94
- distance to POC +7.13 ATR | VAH +0.71 ATR | VAL +11.23 ATR | closes outside value (last 20): 40%
- cross-venue funding: BinPerp +0.00063%/hr, BybitPerp +0.00039%/hr, HlPerp +0.00021%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 0.7 ATR above VAH 1,580.50; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,580.50 | stop 1,610.24 | T1 1,490.25 | T2 1,432.50
- R:R 3.04 at T1, 4.98 at T2 | risk 29.74
- invalid: 5m close above 1,610.24: the sweep was acceptance
- verdict: valid only if the trigger prints (T1 3.04R)

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 0.7 ATR above VAH 1,580.50; long the retest that holds above it
- entry 1,580.50 | stop 1,569.95 | T1 1,602.13 | T2 1,643.77
- R:R 2.05 at T1, 6.00 at T2 | risk 10.55
- invalid: 1H close back inside value (below 1,580.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 2.05R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,585.18 or pivot support near 1,585.18; buy the hold, not the touch
- entry 1,585.18 | stop 1,576.73 | T1 1,599.87 | T2 1,613.32
- R:R 1.74 at T1, 3.33 at T2 | risk 8.44
- invalid: 5m close below 1,576.73: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.74R)

## 4) Risk note
Stops sit 0.60-2.11x the 1H ATR (~$8.44-$29.74); funding runs +0.0054%/day ($+0.02/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
