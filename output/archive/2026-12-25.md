# ETH perp (Hyperliquid) - 2026-12-26 01:11 UTC+05:30 (19:41 UTC)
spot 1,576.05 | mark 1,576.10 | oracle 1,576.90 | OI 655,589.41 ETH (+0.170% vs last run, -3.86% 24h)
funding +0.00069%/hr (~+6.05%/yr, 33th pct of last 500h) | 24h notional $636.3m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,560.80 / 1,518.79) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 48% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 33th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -3.9%, price +2.7%: no edge | 0 |

## 2) Intraday regime - failed-auction, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,432.50 | POC 1,490.25 | VAH 1,580.50 (width 148.00 = 9.39% of spot, 240 bars)
- developing session (82% elapsed): VAL 1,563.00 | POC 1,575.25 | VAH 1,594.50
- session VWAP 1,584.63 (+1s 1,600.11 / -1s 1,569.14) | prior session VWAP 1,559.15
- prior day: PDH 1,603.20 | PDL 1,521.00 | PDC 1,560.50 (PDH swept, PDL intact)
- floor pivots: S3 1,437.73 | S2 1,479.37 | S1 1,519.93 | P 1,561.57 | R1 1,602.13 | R2 1,643.77 | R3 1,684.33
- 1H ATR(14) 14.43 = 0.92% of spot | ATR vs 30d median x0.95
- distance to POC +5.94 ATR | VAH -0.31 ATR | VAL +9.95 ATR | closes outside value (last 20): 30%
- cross-venue funding: BinPerp -0.00001%/hr, BybitPerp -0.00047%/hr, HlPerp +0.00069%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,580.50; enter on the loss of the edge
- entry 1,580.50 | stop 1,587.72 | T1 1,490.25 | T2 1,432.50
- R:R 12.51 at T1, 20.51 at T2 | risk 7.22
- invalid: 5m close above 1,587.72: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 12.51R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,580.50 while still inside value; buy the confirmation, not the poke
- entry 1,581.94 | stop 1,573.28 | T1 1,602.13 | T2 1,643.77
- R:R 2.33 at T1, 7.14 at T2 | risk 8.66
- invalid: 1H close back below 1,580.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.33R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,584.63 or pivot support near 1,561.57; buy the hold, not the touch
- entry 1,561.57 | stop 1,552.91 | T1 1,580.50 | T2 1,590.43
- R:R 2.19 at T1, 3.33 at T2 | risk 8.66
- invalid: 5m close below 1,552.91: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.19R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$7.22-$8.66); funding runs +0.0166%/day ($+0.07/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
