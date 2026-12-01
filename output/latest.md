# ETH perp (Hyperliquid) - 2026-12-01 16:08 UTC+05:30 (10:38 UTC)
spot 1,707.55 | mark 1,707.50 | oracle 1,708.03 | OI 629,540.05 ETH (-1.732% vs last run, -1.73% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $812.8m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,665.94 / 1,684.56) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 65% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -1.7%, price +2.6%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,627.00 | POC 1,683.75 | VAH 1,724.50 (width 97.50 = 5.71% of spot, 240 bars)
- developing session (44% elapsed): VAL 1,685.50 | POC 1,697.25 | VAH 1,702.00
- session VWAP 1,690.79 (+1s 1,703.15 / -1s 1,678.43) | prior session VWAP 1,651.67
- prior day: PDH 1,690.50 | PDL 1,617.40 | PDC 1,664.90 (PDH swept, PDL intact)
- floor pivots: S3 1,551.60 | S2 1,584.50 | S1 1,624.70 | P 1,657.60 | R1 1,697.80 | R2 1,730.70 | R3 1,770.90
- 1H ATR(14) 16.38 = 0.96% of spot | ATR vs 30d median x0.95
- distance to POC +1.45 ATR | VAH -1.03 ATR | VAL +4.92 ATR | closes outside value (last 20): 5%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,724.50; enter on the loss of the edge
- entry 1,724.50 | stop 1,732.69 | T1 1,683.75 | T2 1,627.00
- R:R 4.98 at T1, 11.90 at T2 | risk 8.19
- invalid: 5m close above 1,732.69: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 4.98R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,724.50 while still inside value; buy the confirmation, not the poke
- entry 1,726.14 | stop 1,716.31 | T1 1,770.90 | T2 1,823.64
- R:R 4.55 at T1, 9.92 at T2 | risk 9.83
- invalid: 1H close back below 1,724.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 4.55R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,690.79 or pivot support near 1,690.79; buy the hold, not the touch
- entry 1,690.79 | stop 1,680.96 | T1 1,697.80 | T2 1,723.55
- R:R 0.71 at T1, 3.33 at T2 | risk 9.83
- invalid: 5m close below 1,680.96: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 0.71R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$8.19-$9.83); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
