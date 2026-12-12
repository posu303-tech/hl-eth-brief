# ETH perp (Hyperliquid) - 2026-12-12 13:04 UTC+05:30 (07:34 UTC)
spot 1,460.45 | mark 1,460.50 | oracle 1,461.00 | OI 764,319.79 ETH (+2.947% vs last run, 24h n/a until the store has a day)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $657.2m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,453.78 / 1,480.73) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 68% of prior range | +1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | n/a (needs a stored baseline) | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,360.50 | POC 1,438.75 | VAH 1,573.50 (width 213.00 = 14.58% of spot, 240 bars)
- developing session (32% elapsed): VAL 1,450.50 | POC 1,452.25 | VAH 1,459.00
- session VWAP 1,455.78 (+1s 1,459.27 / -1s 1,452.30) | prior session VWAP 1,441.99
- prior day: PDH 1,466.80 | PDL 1,411.00 | PDC 1,449.20 (PDH intact, PDL intact)
- floor pivots: S3 1,362.07 | S2 1,386.53 | S1 1,417.87 | P 1,442.33 | R1 1,473.67 | R2 1,498.13 | R3 1,529.47
- 1H ATR(14) 11.60 = 0.79% of spot | ATR vs 30d median x0.72
- distance to POC +1.87 ATR | VAH -9.74 ATR | VAL +8.62 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp -0.00011%/hr, BybitPerp +0.00020%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,573.50; enter on the loss of the edge
- entry 1,573.50 | stop 1,579.30 | T1 1,438.75 | T2 1,360.50
- R:R 23.23 at T1, 36.72 at T2 | risk 5.80
- invalid: 5m close above 1,579.30: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 23.23R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,573.50 while still inside value; buy the confirmation, not the poke
- entry 1,574.66 | stop 1,567.70 | T1 1,787.66 | T2 1,595.54
- R:R 30.60 at T1, 3.00 at T2 | risk 6.96
- invalid: 1H close back below 1,573.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 30.60R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,455.78 or pivot support near 1,455.78; buy the hold, not the touch
- entry 1,455.78 | stop 1,448.82 | T1 1,466.80 | T2 1,473.67
- R:R 1.58 at T1, 2.57 at T2 | risk 6.96
- invalid: 5m close below 1,448.82: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.58R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$5.80-$6.96); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
