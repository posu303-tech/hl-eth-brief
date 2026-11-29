# ETH perp (Hyperliquid) - 2026-11-29 23:08 UTC+05:30 (17:38 UTC)
spot 1,653.25 | mark 1,653.30 | oracle 1,653.90 | OI 620,571.43 ETH (-1.797% vs last run, -0.78% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $411.0m

## 1) HTF bias - BEARISH (-3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,655.13 / 1,694.79) | -1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 34% of prior range | -1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -0.8%, price +0.3%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,623.00 | POC 1,683.75 | VAH 1,754.50 (width 131.50 = 7.95% of spot, 240 bars)
- developing session (73% elapsed): VAL 1,627.00 | POC 1,659.75 | VAH 1,665.00
- session VWAP 1,638.86 (+1s 1,654.35 / -1s 1,623.38) | prior session VWAP 1,649.81
- prior day: PDH 1,672.10 | PDL 1,633.60 | PDC 1,646.60 (PDH intact, PDL swept)
- floor pivots: S3 1,590.93 | S2 1,612.27 | S1 1,629.43 | P 1,650.77 | R1 1,667.93 | R2 1,689.27 | R3 1,706.43
- 1H ATR(14) 13.41 = 0.81% of spot | ATR vs 30d median x1.21
- distance to POC -2.27 ATR | VAH -7.55 ATR | VAL +2.26 ATR | closes outside value (last 20): 10%
- cross-venue funding: BinPerp +0.00062%/hr, BybitPerp +0.00053%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,623.00; enter on the reclaim
- entry 1,623.00 | stop 1,616.29 | T1 1,683.75 | T2 1,754.50
- R:R 9.06 at T1, 19.61 at T2 | risk 6.71
- invalid: 5m close below 1,616.29: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 9.06R)

**S2 - Range expansion (short below VAL)** [SHORT]
- trigger: 1H close below VAL 1,623.00 while still inside value; sell the confirmation, not the poke
- entry 1,621.66 | stop 1,629.71 | T1 1,612.27 | T2 1,590.93
- R:R 1.17 at T1, 3.82 at T2 | risk 8.05
- invalid: 1H close back above 1,623.00: the expansion failed, mirror the long at VAH
- verdict: STAND ASIDE - T1 pays 1.17R, below the 1.5R floor

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,638.86 or pivot resistance near 1,667.93; sell the rejection, not the touch
- entry 1,667.93 | stop 1,675.98 | T1 1,641.11 | T2 1,633.60
- R:R 3.33 at T1, 4.27 at T2 | risk 8.05
- invalid: 5m close above 1,675.98: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.71-$8.05); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
