# ETH perp (Hyperliquid) - 2026-12-27 06:50 UTC+05:30 (01:20 UTC)
spot 1,578.85 | mark 1,578.60 | oracle 1,579.55 | OI 656,569.31 ETH (-0.483% vs last run, +0.24% 24h)
funding -0.00074%/hr (~-6.45%/yr, 4th pct of last 500h) | 24h notional $276.5m

## 1) HTF bias - BULLISH (+3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,570.66 / 1,533.33) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 64% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 4th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI +0.2%, price -0.7%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,476.00 | POC 1,563.25 | VAH 1,581.00 (width 105.00 = 6.65% of spot, 240 bars)
- developing session (6% elapsed): VAL 1,578.50 | POC 1,580.25 | VAH 1,581.50
- session VWAP 1,579.57 (+1s 1,581.01 / -1s 1,578.13) | prior session VWAP 1,571.71
- prior day: PDH 1,593.40 | PDL 1,551.60 | PDC 1,578.50 (PDH intact, PDL intact)
- floor pivots: S3 1,513.80 | S2 1,532.70 | S1 1,555.60 | P 1,574.50 | R1 1,597.40 | R2 1,616.30 | R3 1,639.20
- 1H ATR(14) 9.60 = 0.61% of spot | ATR vs 30d median x0.77
- distance to POC +1.63 ATR | VAH -0.22 ATR | VAL +10.71 ATR | closes outside value (last 20): 5%
- cross-venue funding: BinPerp +0.00020%/hr, BybitPerp -0.00035%/hr, HlPerp -0.00074%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,581.00; enter on the loss of the edge
- entry 1,581.00 | stop 1,585.80 | T1 1,563.25 | T2 1,476.00
- R:R 3.70 at T1, 21.88 at T2 | risk 4.80
- invalid: 5m close above 1,585.80: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 3.70R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,581.00 while still inside value; buy the confirmation, not the poke
- entry 1,581.96 | stop 1,576.20 | T1 1,593.40 | T2 1,597.40
- R:R 1.99 at T1, 2.68 at T2 | risk 5.76
- invalid: 1H close back below 1,581.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 1.99R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,579.57 or pivot support near 1,574.50; buy the hold, not the touch
- entry 1,574.50 | stop 1,568.74 | T1 1,581.00 | T2 1,593.40
- R:R 1.13 at T1, 3.28 at T2 | risk 5.76
- invalid: 5m close below 1,568.74: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.13R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$4.80-$5.76); funding runs -0.0177%/day ($-0.07/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
