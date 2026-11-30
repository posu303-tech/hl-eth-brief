# ETH perp (Hyperliquid) - 2026-11-30 13:19 UTC+05:30 (07:49 UTC)
spot 1,664.15 | mark 1,663.95 | oracle 1,664.45 | OI 640,636.25 ETH (+3.839% vs last run, +1.38% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $766.1m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,658.99 / 1,690.69) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 69% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +1.4% with price +0.8%: new longs | +1 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,623.00 | POC 1,683.75 | VAH 1,738.50 (width 115.50 = 6.94% of spot, 240 bars)
- developing session (33% elapsed): VAL 1,651.00 | POC 1,668.25 | VAH 1,673.00
- session VWAP 1,664.99 (+1s 1,674.24 / -1s 1,655.75) | prior session VWAP 1,643.86
- prior day: PDH 1,679.20 | PDL 1,603.00 | PDC 1,655.50 (PDH swept, PDL intact)
- floor pivots: S3 1,536.40 | S2 1,569.70 | S1 1,612.60 | P 1,645.90 | R1 1,688.80 | R2 1,722.10 | R3 1,765.00
- 1H ATR(14) 16.51 = 0.99% of spot | ATR vs 30d median x1.22
- distance to POC -1.19 ATR | VAH -4.50 ATR | VAL +2.49 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00093%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,623.00; enter on the reclaim
- entry 1,623.00 | stop 1,614.74 | T1 1,683.75 | T2 1,738.50
- R:R 7.36 at T1, 13.99 at T2 | risk 8.26
- invalid: 5m close below 1,614.74: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 7.36R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,738.50 while still inside value; buy the confirmation, not the poke
- entry 1,740.15 | stop 1,730.24 | T1 1,765.00 | T2 1,855.65
- R:R 2.51 at T1, 11.66 at T2 | risk 9.91
- invalid: 1H close back below 1,738.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.51R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,664.99 or pivot support near 1,645.90; buy the hold, not the touch
- entry 1,645.90 | stop 1,635.99 | T1 1,674.24 | T2 1,683.75
- R:R 2.86 at T1, 3.82 at T2 | risk 9.91
- invalid: 5m close below 1,635.99: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.86R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$8.26-$9.91); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
