# ETH perp (Hyperliquid) - 2026-12-18 10:28 UTC+05:30 (04:58 UTC)
spot 1,425.75 | mark 1,425.80 | oracle 1,426.60 | OI 748,098.19 ETH (-3.346% vs last run, -8.65% 24h)
funding +0.00037%/hr (~+3.25%/yr, 30th pct of last 500h) | 24h notional $1,355.0m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,424.13 / 1,436.09) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 53% of prior range | 0 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 30th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -8.6%, price +2.1%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,396.00 | POC 1,473.75 | VAH 1,495.00 (width 99.00 = 6.94% of spot, 240 bars)
- developing session (21% elapsed): VAL 1,426.50 | POC 1,449.25 | VAH 1,458.50
- session VWAP 1,437.48 (+1s 1,450.55 / -1s 1,424.41) | prior session VWAP 1,445.02
- prior day: PDH 1,508.20 | PDL 1,355.30 | PDC 1,437.10 (PDH intact, PDL intact)
- floor pivots: S3 1,205.97 | S2 1,280.63 | S1 1,358.87 | P 1,433.53 | R1 1,511.77 | R2 1,586.43 | R3 1,664.67
- 1H ATR(14) 19.54 = 1.37% of spot | ATR vs 30d median x1.16
- distance to POC -2.46 ATR | VAH -3.54 ATR | VAL +1.52 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00038%/hr, BybitPerp +0.00061%/hr, HlPerp +0.00038%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,396.00; enter on the reclaim
- entry 1,396.00 | stop 1,386.23 | T1 1,473.75 | T2 1,495.00
- R:R 7.96 at T1, 10.13 at T2 | risk 9.77
- invalid: 5m close below 1,386.23: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 7.96R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,495.00 while still inside value; buy the confirmation, not the poke
- entry 1,496.95 | stop 1,485.23 | T1 1,508.20 | T2 1,586.43
- R:R 0.96 at T1, 7.63 at T2 | risk 11.73
- invalid: 1H close back below 1,495.00: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 0.96R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,437.48 or pivot support near 1,358.87; buy the hold, not the touch
- entry 1,358.87 | stop 1,347.14 | T1 1,397.95 | T2 1,450.55
- R:R 3.33 at T1, 7.82 at T2 | risk 11.73
- invalid: 5m close below 1,347.14: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$9.77-$11.73); funding runs +0.0089%/day ($+0.04/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
