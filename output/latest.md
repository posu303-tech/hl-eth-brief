# ETH perp (Hyperliquid) - 2026-12-25 11:09 UTC+05:30 (05:39 UTC)
spot 1,572.55 | mark 1,572.50 | oracle 1,573.22 | OI 669,875.68 ETH (-0.397% vs last run, +0.87% 24h)
funding +0.00031%/hr (~+2.70%/yr, 22th pct of last 500h) | 24h notional $676.6m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,542.51 / 1,508.75) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 48% of prior range | 0 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 22th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +0.9%, price +2.0%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,432.50 | POC 1,490.25 | VAH 1,580.50 (width 148.00 = 9.41% of spot, 240 bars)
- developing session (24% elapsed): VAL 1,560.00 | POC 1,564.75 | VAH 1,572.50
- session VWAP 1,565.48 (+1s 1,570.43 / -1s 1,560.54) | prior session VWAP 1,559.15
- prior day: PDH 1,603.20 | PDL 1,521.00 | PDC 1,560.50 (PDH intact, PDL intact)
- floor pivots: S3 1,437.73 | S2 1,479.37 | S1 1,519.93 | P 1,561.57 | R1 1,602.13 | R2 1,643.77 | R3 1,684.33
- 1H ATR(14) 13.83 = 0.88% of spot | ATR vs 30d median x0.96
- distance to POC +5.95 ATR | VAH -0.57 ATR | VAL +10.13 ATR | closes outside value (last 20): 5%
- cross-venue funding: BinPerp +0.00069%/hr, BybitPerp +0.00050%/hr, HlPerp +0.00030%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,580.50; enter on the loss of the edge
- entry 1,580.50 | stop 1,587.41 | T1 1,490.25 | T2 1,432.50
- R:R 13.05 at T1, 21.40 at T2 | risk 6.91
- invalid: 5m close above 1,587.41: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 13.05R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,580.50 while still inside value; buy the confirmation, not the poke
- entry 1,581.88 | stop 1,573.59 | T1 1,602.13 | T2 1,643.77
- R:R 2.44 at T1, 7.46 at T2 | risk 8.30
- invalid: 1H close back below 1,580.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.44R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,565.48 or pivot support near 1,565.48; buy the hold, not the touch
- entry 1,565.48 | stop 1,557.18 | T1 1,580.50 | T2 1,593.14
- R:R 1.81 at T1, 3.33 at T2 | risk 8.30
- invalid: 5m close below 1,557.18: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.81R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.91-$8.30); funding runs +0.0074%/day ($+0.03/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
