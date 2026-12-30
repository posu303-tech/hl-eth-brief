# ETH perp (Hyperliquid) - 2026-12-31 03:27 UTC+05:30 (21:57 UTC)
spot 1,568.05 | mark 1,568.00 | oracle 1,568.60 | OI 664,753.22 ETH (+2.862% vs last run, +0.40% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $643.3m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,560.91 / 1,550.55) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 22% of prior range | -1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +0.4%, price +1.9%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,514.50 | POC 1,576.75 | VAH 1,593.00 (width 78.50 = 5.01% of spot, 240 bars)
- developing session (91% elapsed): VAL 1,559.50 | POC 1,575.25 | VAH 1,588.00
- session VWAP 1,568.99 (+1s 1,582.58 / -1s 1,555.41) | prior session VWAP 1,551.42
- prior day: PDH 1,586.60 | PDL 1,523.60 | PDC 1,537.20 (PDH swept, PDL intact)
- floor pivots: S3 1,448.67 | S2 1,486.13 | S1 1,511.67 | P 1,549.13 | R1 1,574.67 | R2 1,612.13 | R3 1,637.67
- 1H ATR(14) 13.40 = 0.85% of spot | ATR vs 30d median x1.07
- distance to POC -0.65 ATR | VAH -1.86 ATR | VAL +4.00 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00086%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,514.50; enter on the reclaim
- entry 1,514.50 | stop 1,507.80 | T1 1,576.75 | T2 1,593.00
- R:R 9.29 at T1, 11.72 at T2 | risk 6.70
- invalid: 5m close below 1,507.80: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 9.29R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,593.00 while still inside value; buy the confirmation, not the poke
- entry 1,594.34 | stop 1,586.30 | T1 1,612.13 | T2 1,637.67
- R:R 2.21 at T1, 5.39 at T2 | risk 8.04
- invalid: 1H close back below 1,593.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.21R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,568.99 or pivot support near 1,549.13; buy the hold, not the touch
- entry 1,549.13 | stop 1,541.09 | T1 1,574.67 | T2 1,582.58
- R:R 3.18 at T1, 4.16 at T2 | risk 8.04
- invalid: 5m close below 1,541.09: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.18R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.70-$8.04); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
