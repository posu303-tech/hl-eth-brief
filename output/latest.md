# ETH perp (Hyperliquid) - 2026-12-30 05:50 UTC+05:30 (00:20 UTC)
spot 1,539.65 | mark 1,539.60 | oracle 1,540.40 | OI 662,077.50 ETH (-2.060% vs last run, -2.78% 24h)
funding +0.00044%/hr (~+3.87%/yr, 24th pct of last 500h) | 24h notional $497.3m

## 1) HTF bias - BALANCED (-2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,553.95 / 1,547.10) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 22% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 24th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -2.8%, price -2.0%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,514.50 | POC 1,576.75 | VAH 1,593.00 (width 78.50 = 5.10% of spot, 240 bars)
- developing session (1% elapsed): VAL 1,537.00 | POC 1,537.25 | VAH 1,539.50
- session VWAP 1,538.43 (+1s 1,539.14 / -1s 1,537.72) | prior session VWAP 1,551.42
- prior day: PDH 1,586.60 | PDL 1,523.60 | PDC 1,537.20 (PDH intact, PDL intact)
- floor pivots: S3 1,448.67 | S2 1,486.13 | S1 1,511.67 | P 1,549.13 | R1 1,574.67 | R2 1,612.13 | R3 1,637.67
- 1H ATR(14) 11.06 = 0.72% of spot | ATR vs 30d median x0.89
- distance to POC -3.35 ATR | VAH -4.82 ATR | VAL +2.27 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp -0.00061%/hr, BybitPerp +0.00007%/hr, HlPerp +0.00043%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,514.50; enter on the reclaim
- entry 1,514.50 | stop 1,508.97 | T1 1,576.75 | T2 1,593.00
- R:R 11.26 at T1, 14.20 at T2 | risk 5.53
- invalid: 5m close below 1,508.97: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 11.26R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,593.00 while still inside value; buy the confirmation, not the poke
- entry 1,594.11 | stop 1,587.47 | T1 1,612.13 | T2 1,637.67
- R:R 2.72 at T1, 6.56 at T2 | risk 6.64
- invalid: 1H close back below 1,593.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.72R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,538.43 or pivot support near 1,511.67; buy the hold, not the touch
- entry 1,511.67 | stop 1,505.03 | T1 1,533.79 | T2 1,539.14
- R:R 3.33 at T1, 4.14 at T2 | risk 6.64
- invalid: 5m close below 1,505.03: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$5.53-$6.64); funding runs +0.0106%/day ($+0.04/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
