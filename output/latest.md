# ETH perp (Hyperliquid) - 2026-12-25 18:59 UTC+05:30 (13:29 UTC)
spot 1,585.15 | mark 1,585.30 | oracle 1,586.24 | OI 654,478.78 ETH (-2.298% vs last run, -2.59% 24h)
funding -0.00023%/hr (~-2.03%/yr, 9th pct of last 500h) | 24h notional $771.7m

## 1) HTF bias - BULLISH (+4 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,556.56 / 1,515.22) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 48% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 9th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -2.6%, price +1.0%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,432.50 | POC 1,490.25 | VAH 1,580.50 (width 148.00 = 9.34% of spot, 240 bars)
- developing session (56% elapsed): VAL 1,560.00 | POC 1,593.75 | VAH 1,602.00
- session VWAP 1,589.04 (+1s 1,606.23 / -1s 1,571.85) | prior session VWAP 1,559.15
- prior day: PDH 1,603.20 | PDL 1,521.00 | PDC 1,560.50 (PDH swept, PDL intact)
- floor pivots: S3 1,437.73 | S2 1,479.37 | S1 1,519.93 | P 1,561.57 | R1 1,602.13 | R2 1,643.77 | R3 1,684.33
- 1H ATR(14) 14.59 = 0.92% of spot | ATR vs 30d median x1.00
- distance to POC +6.50 ATR | VAH +0.32 ATR | VAL +10.46 ATR | closes outside value (last 20): 25%
- cross-venue funding: BinPerp +0.00105%/hr, BybitPerp +0.00047%/hr, HlPerp -0.00022%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 0.3 ATR above VAH 1,580.50; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,580.50 | stop 1,610.50 | T1 1,490.25 | T2 1,432.50
- R:R 3.01 at T1, 4.93 at T2 | risk 30.00
- invalid: 5m close above 1,610.50: the sweep was acceptance
- verdict: valid only if the trigger prints (T1 3.01R)

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 0.3 ATR above VAH 1,580.50; long the retest that holds above it
- entry 1,580.50 | stop 1,569.56 | T1 1,602.13 | T2 1,643.77
- R:R 1.98 at T1, 5.78 at T2 | risk 10.94
- invalid: 1H close back inside value (below 1,580.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 1.98R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,589.04 or pivot support near 1,561.57; buy the hold, not the touch
- entry 1,561.57 | stop 1,552.81 | T1 1,580.50 | T2 1,590.75
- R:R 2.16 at T1, 3.33 at T2 | risk 8.76
- invalid: 5m close below 1,552.81: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.16R)

## 4) Risk note
Stops sit 0.60-2.06x the 1H ATR (~$8.76-$30.00); funding runs -0.0056%/day ($-0.02/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
