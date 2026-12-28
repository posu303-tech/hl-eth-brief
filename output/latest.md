# ETH perp (Hyperliquid) - 2026-12-28 13:25 UTC+05:30 (07:55 UTC)
spot 1,528.45 | mark 1,528.10 | oracle 1,529.10 | OI 652,957.16 ETH (-0.608% vs last run, -0.02% 24h)
funding -0.00003%/hr (~-0.26%/yr, 11th pct of last 500h) | 24h notional $713.7m

## 1) HTF bias - BALANCED (-1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,577.30 / 1,546.06) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 23% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 11th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -0.0%, price -3.9%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,497.00 | POC 1,563.25 | VAH 1,593.00 (width 96.00 = 6.28% of spot, 240 bars)
- developing session (33% elapsed): VAL 1,542.00 | POC 1,564.25 | VAH 1,581.00
- session VWAP 1,553.62 (+1s 1,569.81 / -1s 1,537.43) | prior session VWAP 1,589.34
- prior day: PDH 1,615.00 | PDL 1,566.70 | PDC 1,577.90 (PDH intact, PDL swept)
- floor pivots: S3 1,509.77 | S2 1,538.23 | S1 1,558.07 | P 1,586.53 | R1 1,606.37 | R2 1,634.83 | R3 1,654.67
- 1H ATR(14) 12.76 = 0.83% of spot | ATR vs 30d median x1.17
- distance to POC -2.73 ATR | VAH -5.06 ATR | VAL +2.46 ATR | closes outside value (last 20): 35%
- cross-venue funding: BinPerp +0.00033%/hr, BybitPerp -0.00002%/hr, HlPerp -0.00002%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,497.00; enter on the reclaim
- entry 1,497.00 | stop 1,490.62 | T1 1,563.25 | T2 1,593.00
- R:R 10.38 at T1, 15.05 at T2 | risk 6.38
- invalid: 5m close below 1,490.62: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 10.38R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,593.00 while still inside value; buy the confirmation, not the poke
- entry 1,594.28 | stop 1,586.62 | T1 1,606.37 | T2 1,615.00
- R:R 1.58 at T1, 2.71 at T2 | risk 7.66
- invalid: 1H close back below 1,593.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 1.58R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,553.62 or pivot resistance near 1,553.62; sell the rejection, not the touch
- entry 1,553.62 | stop 1,561.28 | T1 1,537.43 | T2 1,528.10
- R:R 2.11 at T1, 3.33 at T2 | risk 7.66
- invalid: 5m close above 1,561.28: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.11R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.38-$7.66); funding runs -0.0007%/day ($-0.00/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
