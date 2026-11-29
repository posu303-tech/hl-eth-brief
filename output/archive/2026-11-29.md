# ETH perp (Hyperliquid) - 2026-11-29 14:04 UTC+05:30 (08:34 UTC)
spot 1,630.35 | mark 1,629.90 | oracle 1,630.67 | OI 631,928.57 ETH (+0.905% vs last run, +4.69% 24h)
funding +0.00014%/hr (~+1.25%/yr, 19th pct of last 500h) | 24h notional $305.2m

## 1) HTF bias - BALANCED (-2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,660.65 / 1,699.84) | -1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 34% of prior range | -1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 19th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI +4.7% with price -1.5%: new shorts | -1 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,623.00 | POC 1,683.75 | VAH 1,754.50 (width 131.50 = 8.07% of spot, 240 bars)
- developing session (36% elapsed): VAL 1,626.00 | POC 1,641.75 | VAH 1,649.50
- session VWAP 1,635.23 (+1s 1,644.09 / -1s 1,626.37) | prior session VWAP 1,649.81
- prior day: PDH 1,672.10 | PDL 1,633.60 | PDC 1,646.60 (PDH intact, PDL swept)
- floor pivots: S3 1,590.93 | S2 1,612.27 | S1 1,629.43 | P 1,650.77 | R1 1,667.93 | R2 1,689.27 | R3 1,706.43
- 1H ATR(14) 8.52 = 0.52% of spot | ATR vs 30d median x0.74
- distance to POC -6.27 ATR | VAH -14.57 ATR | VAL +0.86 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00029%/hr, BybitPerp -0.00020%/hr, HlPerp +0.00014%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,623.00; enter on the reclaim
- entry 1,623.00 | stop 1,618.74 | T1 1,683.75 | T2 1,754.50
- R:R 14.26 at T1, 30.87 at T2 | risk 4.26
- invalid: 5m close below 1,618.74: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 14.26R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,754.50 while still inside value; buy the confirmation, not the poke
- entry 1,755.35 | stop 1,750.24 | T1 1,886.85 | T2 1,770.69
- R:R 25.72 at T1, 3.00 at T2 | risk 5.11
- invalid: 1H close back below 1,754.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 25.72R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,635.23 or pivot resistance near 1,635.23; sell the rejection, not the touch
- entry 1,635.23 | stop 1,640.34 | T1 1,629.43 | T2 1,623.00
- R:R 1.13 at T1, 2.39 at T2 | risk 5.11
- invalid: 5m close above 1,640.34: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.13R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$4.26-$5.11); funding runs +0.0034%/day ($+0.01/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
