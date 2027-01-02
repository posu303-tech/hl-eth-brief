# ETH perp (Hyperliquid) - 2027-01-02 08:46 UTC+05:30 (03:16 UTC)
spot 1,543.65 | mark 1,543.70 | oracle 1,544.54 | OI 618,636.74 ETH (-1.069% vs last run, -1.82% 24h)
funding -0.00107%/hr (~-9.38%/yr, 2th pct of last 500h) | 24h notional $609.0m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,591.68 / 1,572.68) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 9% of prior range | -1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 2th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -1.8%, price -3.1%: no edge | 0 |

## 2) Intraday regime - trend-down, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,534.00 | POC 1,576.75 | VAH 1,604.50 (width 70.50 = 4.57% of spot, 240 bars)
- developing session (14% elapsed): VAL 1,533.00 | POC 1,546.25 | VAH 1,549.00
- session VWAP 1,539.08 (+1s 1,545.65 / -1s 1,532.50) | prior session VWAP 1,585.81
- prior day: PDH 1,628.00 | PDL 1,541.80 | PDC 1,549.60 (PDH intact, PDL swept)
- floor pivots: S3 1,432.07 | S2 1,486.93 | S1 1,518.27 | P 1,573.13 | R1 1,604.47 | R2 1,659.33 | R3 1,690.67
- 1H ATR(14) 15.67 = 1.02% of spot | ATR vs 30d median x1.27
- distance to POC -2.11 ATR | VAH -3.88 ATR | VAL +0.62 ATR | closes outside value (last 20): 60%
- cross-venue funding: BinPerp -0.00084%/hr, BybitPerp -0.00057%/hr, HlPerp -0.00107%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,534.00; enter on the reclaim
- entry 1,534.00 | stop 1,526.17 | T1 1,576.75 | T2 1,604.50
- R:R 5.46 at T1, 9.00 at T2 | risk 7.83
- invalid: 5m close below 1,526.17: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 5.46R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,604.50 while still inside value; buy the confirmation, not the poke
- entry 1,606.07 | stop 1,596.67 | T1 1,628.00 | T2 1,659.33
- R:R 2.33 at T1, 5.67 at T2 | risk 9.40
- invalid: 1H close back below 1,604.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.33R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,539.08 or pivot support near 1,539.08; buy the hold, not the touch
- entry 1,539.08 | stop 1,529.68 | T1 1,545.65 | T2 1,570.41
- R:R 0.70 at T1, 3.33 at T2 | risk 9.40
- invalid: 5m close below 1,529.68: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 0.70R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$7.83-$9.40); funding runs -0.0257%/day ($-0.11/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
