# ETH perp (Hyperliquid) - 2027-01-01 00:04 UTC+05:30 (18:34 UTC)
spot 1,581.85 | mark 1,581.80 | oracle 1,582.60 | OI 629,445.39 ETH (-3.921% vs last run, -2.60% 24h)
funding +0.00023%/hr (~+2.00%/yr, 19th pct of last 500h) | 24h notional $953.5m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,597.59 / 1,564.82) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 90% of prior range | +1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 19th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -2.6%, price +1.3%: no edge | 0 |

## 2) Intraday regime - trend-up, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,517.50 | POC 1,576.75 | VAH 1,595.50 (width 78.00 = 4.93% of spot, 240 bars)
- developing session (77% elapsed): VAL 1,613.00 | POC 1,639.75 | VAH 1,656.00
- session VWAP 1,626.18 (+1s 1,647.62 / -1s 1,604.74) | prior session VWAP 1,570.67
- prior day: PDH 1,602.10 | PDL 1,533.10 | PDC 1,595.50 (PDH swept, PDL intact)
- floor pivots: S3 1,482.70 | S2 1,507.90 | S1 1,551.70 | P 1,576.90 | R1 1,620.70 | R2 1,645.90 | R3 1,689.70
- 1H ATR(14) 16.82 = 1.06% of spot | ATR vs 30d median x1.11
- distance to POC +0.30 ATR | VAH -0.81 ATR | VAL +3.83 ATR | closes outside value (last 20): 80%
- cross-venue funding: BinPerp +0.00017%/hr, BybitPerp +0.00014%/hr, HlPerp +0.00026%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,595.50; enter on the loss of the edge
- entry 1,595.50 | stop 1,603.91 | T1 1,576.75 | T2 1,517.50
- R:R 2.23 at T1, 9.28 at T2 | risk 8.41
- invalid: 5m close above 1,603.91: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 2.23R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,595.50 while still inside value; buy the confirmation, not the poke
- entry 1,597.18 | stop 1,587.09 | T1 1,620.70 | T2 1,645.90
- R:R 2.33 at T1, 4.83 at T2 | risk 10.09
- invalid: 1H close back below 1,595.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.33R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,626.18 or pivot support near 1,576.90; buy the hold, not the touch
- entry 1,576.90 | stop 1,566.81 | T1 1,595.50 | T2 1,610.53
- R:R 1.84 at T1, 3.33 at T2 | risk 10.09
- invalid: 5m close below 1,566.81: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.84R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$8.41-$10.09); funding runs +0.0055%/day ($+0.02/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
