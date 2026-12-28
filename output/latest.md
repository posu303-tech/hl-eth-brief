# ETH perp (Hyperliquid) - 2026-12-28 06:22 UTC+05:30 (00:52 UTC)
spot 1,571.85 | mark 1,571.80 | oracle 1,572.83 | OI 656,950.71 ETH (-0.575% vs last run, +0.06% 24h)
funding -0.00091%/hr (~-8.00%/yr, 3th pct of last 500h) | 24h notional $530.5m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,582.80 / 1,545.00) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 23% of prior range | -1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 3th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI +0.1%, price -0.3%: no edge | 0 |

## 2) Intraday regime - failed-auction, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,497.00 | POC 1,563.25 | VAH 1,593.00 (width 96.00 = 6.11% of spot, 240 bars)
- developing session (4% elapsed): VAL 1,573.50 | POC 1,575.75 | VAH 1,578.00
- session VWAP 1,575.67 (+1s 1,577.25 / -1s 1,574.10) | prior session VWAP 1,589.34
- prior day: PDH 1,615.00 | PDL 1,566.70 | PDC 1,577.90 (PDH intact, PDL intact)
- floor pivots: S3 1,509.77 | S2 1,538.23 | S1 1,558.07 | P 1,586.53 | R1 1,606.37 | R2 1,634.83 | R3 1,654.67
- 1H ATR(14) 12.86 = 0.82% of spot | ATR vs 30d median x1.30
- distance to POC +0.67 ATR | VAH -1.64 ATR | VAL +5.82 ATR | closes outside value (last 20): 40%
- cross-venue funding: BinPerp +0.00049%/hr, BybitPerp -0.00089%/hr, HlPerp -0.00089%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,593.00; enter on the loss of the edge
- entry 1,593.00 | stop 1,599.43 | T1 1,563.25 | T2 1,497.00
- R:R 4.63 at T1, 14.93 at T2 | risk 6.43
- invalid: 5m close above 1,599.43: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 4.63R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,593.00 while still inside value; buy the confirmation, not the poke
- entry 1,594.29 | stop 1,586.57 | T1 1,606.37 | T2 1,615.00
- R:R 1.57 at T1, 2.68 at T2 | risk 7.72
- invalid: 1H close back below 1,593.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 1.57R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,575.67 or pivot support near 1,558.07; buy the hold, not the touch
- entry 1,558.07 | stop 1,550.35 | T1 1,563.25 | T2 1,577.25
- R:R 0.67 at T1, 2.49 at T2 | risk 7.72
- invalid: 5m close below 1,550.35: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 0.67R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.43-$7.72); funding runs -0.0219%/day ($-0.09/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
