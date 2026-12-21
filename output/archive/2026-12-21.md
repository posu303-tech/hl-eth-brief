# ETH perp (Hyperliquid) - 2026-12-21 23:17 UTC+05:30 (17:47 UTC)
spot 1,482.25 | mark 1,482.30 | oracle 1,483.00 | OI 723,304.46 ETH (-0.764% vs last run, -2.83% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $626.9m

## 1) HTF bias - BALANCED (-2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,516.69 / 1,486.43) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 38% of prior range | 0 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -2.8%, price -4.4%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,365.00 | POC 1,462.75 | VAH 1,505.00 (width 140.00 = 9.45% of spot, 240 bars)
- developing session (74% elapsed): VAL 1,471.50 | POC 1,478.25 | VAH 1,504.00
- session VWAP 1,494.63 (+1s 1,509.55 / -1s 1,479.70) | prior session VWAP 1,543.92
- prior day: PDH 1,581.80 | PDL 1,515.30 | PDC 1,540.90 (PDH intact, PDL swept)
- floor pivots: S3 1,443.70 | S2 1,479.50 | S1 1,510.20 | P 1,546.00 | R1 1,576.70 | R2 1,612.50 | R3 1,643.20
- 1H ATR(14) 15.04 = 1.01% of spot | ATR vs 30d median x0.99
- distance to POC +1.30 ATR | VAH -1.51 ATR | VAL +7.80 ATR | closes outside value (last 20): 45%
- cross-venue funding: BinPerp +0.00024%/hr, BybitPerp +0.00011%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,505.00; enter on the loss of the edge
- entry 1,505.00 | stop 1,512.52 | T1 1,462.75 | T2 1,365.00
- R:R 5.62 at T1, 18.62 at T2 | risk 7.52
- invalid: 5m close above 1,512.52: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 5.62R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,505.00 while still inside value; buy the confirmation, not the poke
- entry 1,506.50 | stop 1,497.48 | T1 1,576.70 | T2 1,612.50
- R:R 7.78 at T1, 11.75 at T2 | risk 9.02
- invalid: 1H close back below 1,505.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 7.78R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,494.63 or pivot resistance near 1,494.63; sell the rejection, not the touch
- entry 1,494.63 | stop 1,503.65 | T1 1,479.70 | T2 1,464.55
- R:R 1.65 at T1, 3.33 at T2 | risk 9.02
- invalid: 5m close above 1,503.65: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.65R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$7.52-$9.02); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
