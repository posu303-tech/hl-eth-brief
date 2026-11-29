# ETH perp (Hyperliquid) - 2026-11-30 05:26 UTC+05:30 (23:56 UTC)
spot 1,655.15 | mark 1,655.30 | oracle 1,656.09 | OI 616,949.02 ETH (-0.584% vs last run, -1.49% 24h)
funding +0.00105%/hr (~+9.16%/yr, 47th pct of last 500h) | 24h notional $590.2m

## 1) HTF bias - BALANCED (-1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,655.39 / 1,692.58) | -1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 34% of prior range | -1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 47th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -1.5%, price +0.5%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,623.00 | POC 1,683.75 | VAH 1,754.50 (width 131.50 = 7.94% of spot, 240 bars)
- developing session (100% elapsed): VAL 1,622.00 | POC 1,641.75 | VAH 1,660.00
- session VWAP 1,642.95 (+1s 1,658.74 / -1s 1,627.17) | prior session VWAP 1,649.81
- prior day: PDH 1,672.10 | PDL 1,633.60 | PDC 1,646.60 (PDH swept, PDL swept)
- floor pivots: S3 1,590.93 | S2 1,612.27 | S1 1,629.43 | P 1,650.77 | R1 1,667.93 | R2 1,689.27 | R3 1,706.43
- 1H ATR(14) 14.55 = 0.88% of spot | ATR vs 30d median x1.31
- distance to POC -1.97 ATR | VAH -6.83 ATR | VAL +2.21 ATR | closes outside value (last 20): 10%
- cross-venue funding: BinPerp +0.00042%/hr, BybitPerp +0.00057%/hr, HlPerp +0.00104%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,623.00; enter on the reclaim
- entry 1,623.00 | stop 1,615.73 | T1 1,683.75 | T2 1,754.50
- R:R 8.35 at T1, 18.08 at T2 | risk 7.27
- invalid: 5m close below 1,615.73: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 8.35R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,754.50 while still inside value; buy the confirmation, not the poke
- entry 1,755.95 | stop 1,747.23 | T1 1,887.45 | T2 1,782.14
- R:R 15.06 at T1, 3.00 at T2 | risk 8.73
- invalid: 1H close back below 1,754.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 15.06R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,642.95 or pivot support near 1,650.77; buy the hold, not the touch
- entry 1,650.77 | stop 1,642.04 | T1 1,658.74 | T2 1,667.93
- R:R 0.91 at T1, 1.97 at T2 | risk 8.73
- invalid: 5m close below 1,642.04: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 0.91R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$7.27-$8.73); funding runs +0.0251%/day ($+0.10/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
