# ETH perp (Hyperliquid) - 2026-12-18 04:59 UTC+05:30 (23:29 UTC)
spot 1,452.75 | mark 1,452.80 | oracle 1,453.48 | OI 773,993.23 ETH (-1.293% vs last run, -3.83% 24h)
funding +0.00094%/hr (~+8.27%/yr, 51th pct of last 500h) | 24h notional $1,438.4m

## 1) HTF bias - BALANCED (+1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,421.21 / 1,436.01) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 51% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 51th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -3.8%, price +7.1%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,404.50 | POC 1,461.25 | VAH 1,497.50 (width 93.00 = 6.40% of spot, 240 bars)
- developing session (98% elapsed): VAL 1,409.50 | POC 1,488.25 | VAH 1,508.00
- session VWAP 1,444.54 (+1s 1,485.52 / -1s 1,403.56) | prior session VWAP 1,352.22
- prior day: PDH 1,414.50 | PDL 1,304.00 | PDC 1,359.90 (PDH swept, PDL intact)
- floor pivots: S3 1,193.93 | S2 1,248.97 | S1 1,304.43 | P 1,359.47 | R1 1,414.93 | R2 1,469.97 | R3 1,525.43
- 1H ATR(14) 17.39 = 1.20% of spot | ATR vs 30d median x1.03
- distance to POC -0.49 ATR | VAH -2.57 ATR | VAL +2.77 ATR | closes outside value (last 20): 20%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00119%/hr, HlPerp +0.00094%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,404.50; enter on the reclaim
- entry 1,404.50 | stop 1,395.80 | T1 1,461.25 | T2 1,497.50
- R:R 6.53 at T1, 10.69 at T2 | risk 8.70
- invalid: 5m close below 1,395.80: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 6.53R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,497.50 while still inside value; buy the confirmation, not the poke
- entry 1,499.24 | stop 1,488.80 | T1 1,525.43 | T2 1,592.24
- R:R 2.51 at T1, 8.91 at T2 | risk 10.44
- invalid: 1H close back below 1,497.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.51R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,444.54 or pivot support near 1,444.54; buy the hold, not the touch
- entry 1,444.54 | stop 1,434.10 | T1 1,461.25 | T2 1,479.33
- R:R 1.60 at T1, 3.33 at T2 | risk 10.44
- invalid: 5m close below 1,434.10: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.60R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$8.70-$10.44); funding runs +0.0227%/day ($+0.09/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
