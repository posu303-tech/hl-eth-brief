# ETH perp (Hyperliquid) - 2026-12-30 13:17 UTC+05:30 (07:47 UTC)
spot 1,576.15 | mark 1,576.20 | oracle 1,576.90 | OI 662,336.09 ETH (+0.039% vs last run, +1.16% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $524.7m

## 1) HTF bias - BALANCED (+1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,553.26 / 1,547.33) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 22% of prior range | -1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +1.2% with price +1.1%: new longs | +1 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,514.50 | POC 1,576.75 | VAH 1,593.00 (width 78.50 = 4.98% of spot, 240 bars)
- developing session (32% elapsed): VAL 1,533.50 | POC 1,541.75 | VAH 1,572.00
- session VWAP 1,559.64 (+1s 1,574.59 / -1s 1,544.68) | prior session VWAP 1,551.42
- prior day: PDH 1,586.60 | PDL 1,523.60 | PDC 1,537.20 (PDH intact, PDL intact)
- floor pivots: S3 1,448.67 | S2 1,486.13 | S1 1,511.67 | P 1,549.13 | R1 1,574.67 | R2 1,612.13 | R3 1,637.67
- 1H ATR(14) 12.87 = 0.82% of spot | ATR vs 30d median x1.03
- distance to POC -0.05 ATR | VAH -1.31 ATR | VAL +4.79 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00062%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,514.50; enter on the reclaim
- entry 1,514.50 | stop 1,508.06 | T1 1,576.75 | T2 1,593.00
- R:R 9.67 at T1, 12.20 at T2 | risk 6.44
- invalid: 5m close below 1,508.06: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 9.67R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,593.00 while still inside value; buy the confirmation, not the poke
- entry 1,594.29 | stop 1,586.56 | T1 1,612.13 | T2 1,637.67
- R:R 2.31 at T1, 5.62 at T2 | risk 7.72
- invalid: 1H close back below 1,593.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.31R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,559.64 or pivot support near 1,559.64; buy the hold, not the touch
- entry 1,559.64 | stop 1,551.91 | T1 1,574.59 | T2 1,585.38
- R:R 1.94 at T1, 3.33 at T2 | risk 7.72
- invalid: 5m close below 1,551.91: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.94R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.44-$7.72); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
