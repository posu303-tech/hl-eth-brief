# ETH perp (Hyperliquid) - 2027-01-02 04:08 UTC+05:30 (22:38 UTC)
spot 1,567.05 | mark 1,566.77 | oracle 1,567.71 | OI 625,321.35 ETH (-1.990% vs last run, -0.76% 24h)
funding -0.00027%/hr (~-2.35%/yr, 8th pct of last 500h) | 24h notional $482.6m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,601.55 / 1,573.97) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 27% of prior range | -1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 8th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -0.8%, price -2.6%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,521.50 | POC 1,576.75 | VAH 1,599.00 (width 77.50 = 4.95% of spot, 240 bars)
- developing session (94% elapsed): VAL 1,585.00 | POC 1,601.75 | VAH 1,624.50
- session VWAP 1,594.90 (+1s 1,613.34 / -1s 1,576.46) | prior session VWAP 1,621.62
- prior day: PDH 1,659.00 | PDL 1,576.50 | PDC 1,598.80 (PDH intact, PDL swept)
- floor pivots: S3 1,481.37 | S2 1,528.93 | S1 1,563.87 | P 1,611.43 | R1 1,646.37 | R2 1,693.93 | R3 1,728.87
- 1H ATR(14) 13.79 = 0.88% of spot | ATR vs 30d median x1.12
- distance to POC -0.70 ATR | VAH -2.32 ATR | VAL +3.30 ATR | closes outside value (last 20): 75%
- cross-venue funding: BinPerp -0.00014%/hr, BybitPerp -0.00007%/hr, HlPerp -0.00025%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,521.50; enter on the reclaim
- entry 1,521.50 | stop 1,514.61 | T1 1,576.75 | T2 1,599.00
- R:R 8.01 at T1, 11.24 at T2 | risk 6.89
- invalid: 5m close below 1,514.61: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 8.01R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,599.00 while still inside value; buy the confirmation, not the poke
- entry 1,600.38 | stop 1,592.11 | T1 1,646.37 | T2 1,659.00
- R:R 5.56 at T1, 7.09 at T2 | risk 8.27
- invalid: 1H close back below 1,599.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 5.56R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,594.90 or pivot support near 1,563.87; buy the hold, not the touch
- entry 1,563.87 | stop 1,555.59 | T1 1,576.75 | T2 1,591.45
- R:R 1.56 at T1, 3.33 at T2 | risk 8.27
- invalid: 5m close below 1,555.59: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.56R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.89-$8.27); funding runs -0.0064%/day ($-0.03/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
