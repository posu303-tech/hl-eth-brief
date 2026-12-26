# ETH perp (Hyperliquid) - 2026-12-27 03:08 UTC+05:30 (21:38 UTC)
spot 1,569.95 | mark 1,569.98 | oracle 1,570.86 | OI 659,756.18 ETH (+0.668% vs last run, +0.64% 24h)
funding -0.00013%/hr (~-1.12%/yr, 9th pct of last 500h) | 24h notional $307.7m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,569.75 / 1,531.59) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 48% of prior range | 0 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 9th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI +0.6%, price -1.1%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,458.00 | POC 1,563.25 | VAH 1,580.50 (width 122.50 = 7.80% of spot, 240 bars)
- developing session (90% elapsed): VAL 1,563.50 | POC 1,575.25 | VAH 1,587.00
- session VWAP 1,571.70 (+1s 1,581.14 / -1s 1,562.25) | prior session VWAP 1,585.50
- prior day: PDH 1,624.60 | PDL 1,555.10 | PDC 1,588.50 (PDH intact, PDL swept)
- floor pivots: S3 1,484.70 | S2 1,519.90 | S1 1,554.20 | P 1,589.40 | R1 1,623.70 | R2 1,658.90 | R3 1,693.20
- 1H ATR(14) 9.83 = 0.63% of spot | ATR vs 30d median x0.75
- distance to POC +0.68 ATR | VAH -1.07 ATR | VAL +11.39 ATR | closes outside value (last 20): 10%
- cross-venue funding: BinPerp +0.00022%/hr, BybitPerp +0.00014%/hr, HlPerp -0.00013%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,580.50; enter on the loss of the edge
- entry 1,580.50 | stop 1,585.41 | T1 1,563.25 | T2 1,458.00
- R:R 3.51 at T1, 24.93 at T2 | risk 4.91
- invalid: 5m close above 1,585.41: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 3.51R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,580.50 while still inside value; buy the confirmation, not the poke
- entry 1,581.48 | stop 1,575.59 | T1 1,623.70 | T2 1,658.90
- R:R 7.16 at T1, 13.13 at T2 | risk 5.90
- invalid: 1H close back below 1,580.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 7.16R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,571.70 or pivot support near 1,554.20; buy the hold, not the touch
- entry 1,554.20 | stop 1,548.30 | T1 1,563.25 | T2 1,573.86
- R:R 1.53 at T1, 3.33 at T2 | risk 5.90
- invalid: 5m close below 1,548.30: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.53R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$4.91-$5.90); funding runs -0.0031%/day ($-0.01/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
