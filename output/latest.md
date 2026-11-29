# ETH perp (Hyperliquid) - 2026-11-29 05:54 UTC+05:30 (00:24 UTC)
spot 1,639.75 | mark 1,639.70 | oracle 1,640.58 | OI 626,261.80 ETH (+0.125% vs last run, +5.67% 24h)
funding +0.00042%/hr (~+3.66%/yr, 27th pct of last 500h) | 24h notional $256.3m

## 1) HTF bias - BEARISH (-3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,666.36 / 1,704.38) | -1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 34% of prior range | -1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 27th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +5.7% with price -1.5%: new shorts | -1 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,623.00 | POC 1,683.75 | VAH 1,754.50 (width 131.50 = 8.02% of spot, 240 bars)
- developing session (2% elapsed): VAL 1,643.50 | POC 1,644.75 | VAH 1,646.50
- session VWAP 1,643.56 (+1s 1,645.26 / -1s 1,641.85) | prior session VWAP 1,649.81
- prior day: PDH 1,672.10 | PDL 1,633.60 | PDC 1,646.60 (PDH intact, PDL intact)
- floor pivots: S3 1,590.93 | S2 1,612.27 | S1 1,629.43 | P 1,650.77 | R1 1,667.93 | R2 1,689.27 | R3 1,706.43
- 1H ATR(14) 9.86 = 0.60% of spot | ATR vs 30d median x0.79
- distance to POC -4.46 ATR | VAH -11.64 ATR | VAL +1.70 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00093%/hr, BybitPerp -0.00014%/hr, HlPerp +0.00042%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,623.00; enter on the reclaim
- entry 1,623.00 | stop 1,618.07 | T1 1,683.75 | T2 1,754.50
- R:R 12.32 at T1, 26.67 at T2 | risk 4.93
- invalid: 5m close below 1,618.07: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 12.32R)

**S2 - Range expansion (short below VAL)** [SHORT]
- trigger: 1H close below VAL 1,623.00 while still inside value; sell the confirmation, not the poke
- entry 1,622.01 | stop 1,627.93 | T1 1,612.27 | T2 1,590.93
- R:R 1.65 at T1, 5.25 at T2 | risk 5.92
- invalid: 1H close back above 1,623.00: the expansion failed, mirror the long at VAH
- verdict: valid only if the trigger prints (T1 1.65R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,643.56 or pivot resistance near 1,643.56; sell the rejection, not the touch
- entry 1,643.56 | stop 1,649.48 | T1 1,633.60 | T2 1,629.43
- R:R 1.68 at T1, 2.39 at T2 | risk 5.92
- invalid: 5m close above 1,649.48: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.68R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$4.93-$5.92); funding runs +0.0100%/day ($+0.04/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
