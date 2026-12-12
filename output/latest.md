# ETH perp (Hyperliquid) - 2026-12-13 05:26 UTC+05:30 (23:56 UTC)
spot 1,457.45 | mark 1,457.42 | oracle 1,458.40 | OI 754,142.21 ETH (-1.332% vs last run, 24h n/a until the store has a day)
funding -0.00112%/hr (~-9.83%/yr, 9th pct of last 500h) | 24h notional $303.2m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,458.98 / 1,478.35) | -1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 68% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 9th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | n/a (needs a stored baseline) | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,360.50 | POC 1,438.75 | VAH 1,573.50 (width 213.00 = 14.61% of spot, 240 bars)
- developing session (100% elapsed): VAL 1,452.50 | POC 1,462.25 | VAH 1,466.50
- session VWAP 1,461.97 (+1s 1,467.88 / -1s 1,456.07) | prior session VWAP 1,441.99
- prior day: PDH 1,466.80 | PDL 1,411.00 | PDC 1,449.20 (PDH swept, PDL intact)
- floor pivots: S3 1,362.07 | S2 1,386.53 | S1 1,417.87 | P 1,442.33 | R1 1,473.67 | R2 1,498.13 | R3 1,529.47
- 1H ATR(14) 8.13 = 0.56% of spot | ATR vs 30d median x0.73
- distance to POC +2.30 ATR | VAH -14.28 ATR | VAL +11.93 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00021%/hr, BybitPerp +0.00000%/hr, HlPerp -0.00112%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,573.50; enter on the loss of the edge
- entry 1,573.50 | stop 1,577.56 | T1 1,438.75 | T2 1,360.50
- R:R 33.16 at T1, 52.41 at T2 | risk 4.06
- invalid: 5m close above 1,577.56: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 33.16R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,573.50 while still inside value; buy the confirmation, not the poke
- entry 1,574.31 | stop 1,569.44 | T1 1,787.31 | T2 1,588.94
- R:R 43.68 at T1, 3.00 at T2 | risk 4.88
- invalid: 1H close back below 1,573.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 43.68R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,461.97 or pivot support near 1,442.33; buy the hold, not the touch
- entry 1,442.33 | stop 1,437.46 | T1 1,458.59 | T2 1,466.80
- R:R 3.33 at T1, 5.02 at T2 | risk 4.88
- invalid: 5m close below 1,437.46: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$4.06-$4.88); funding runs -0.0269%/day ($-0.11/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
