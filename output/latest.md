# ETH perp (Hyperliquid) - 2026-12-17 19:41 UTC+05:30 (14:11 UTC)
spot 1,445.95 | mark 1,445.90 | oracle 1,446.40 | OI 816,483.49 ETH (-0.299% vs last run, 24h n/a until the store has a day)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,112.8m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,394.40 / 1,431.60) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 51% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | n/a (needs a stored baseline) | 0 |

## 2) Intraday regime - failed-auction, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,404.50 | POC 1,461.25 | VAH 1,497.50 (width 93.00 = 6.43% of spot, 240 bars)
- developing session (59% elapsed): VAL 1,388.00 | POC 1,390.25 | VAH 1,436.50
- session VWAP 1,404.13 (+1s 1,425.54 / -1s 1,382.71) | prior session VWAP 1,352.22
- prior day: PDH 1,414.50 | PDL 1,304.00 | PDC 1,359.90 (PDH swept, PDL intact)
- floor pivots: S3 1,193.93 | S2 1,248.97 | S1 1,304.43 | P 1,359.47 | R1 1,414.93 | R2 1,469.97 | R3 1,525.43
- 1H ATR(14) 14.53 = 1.00% of spot | ATR vs 30d median x0.92
- distance to POC -1.05 ATR | VAH -3.55 ATR | VAL +2.85 ATR | closes outside value (last 20): 65%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,404.50; enter on the reclaim
- entry 1,404.50 | stop 1,397.24 | T1 1,461.25 | T2 1,497.50
- R:R 7.81 at T1, 12.80 at T2 | risk 7.26
- invalid: 5m close below 1,397.24: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 7.81R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,497.50 while still inside value; buy the confirmation, not the poke
- entry 1,498.95 | stop 1,490.24 | T1 1,525.43 | T2 1,591.95
- R:R 3.04 at T1, 10.67 at T2 | risk 8.72
- invalid: 1H close back below 1,497.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 3.04R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,404.13 or pivot support near 1,404.13; buy the hold, not the touch
- entry 1,404.13 | stop 1,395.41 | T1 1,414.50 | T2 1,425.54
- R:R 1.19 at T1, 2.46 at T2 | risk 8.72
- invalid: 5m close below 1,395.41: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.19R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$7.26-$8.72); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
