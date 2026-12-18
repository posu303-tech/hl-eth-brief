# ETH perp (Hyperliquid) - 2026-12-18 16:35 UTC+05:30 (11:05 UTC)
spot 1,442.25 | mark 1,442.00 | oracle 1,442.54 | OI 730,836.14 ETH (-2.307% vs last run, -10.49% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,207.7m

## 1) HTF bias - BALANCED (-2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,425.96 / 1,435.78) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 53% of prior range | 0 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -10.5%, price +0.5%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,396.00 | POC 1,473.75 | VAH 1,495.00 (width 99.00 = 6.86% of spot, 240 bars)
- developing session (46% elapsed): VAL 1,416.00 | POC 1,429.25 | VAH 1,438.00
- session VWAP 1,433.98 (+1s 1,444.58 / -1s 1,423.39) | prior session VWAP 1,445.02
- prior day: PDH 1,508.20 | PDL 1,355.30 | PDC 1,437.10 (PDH intact, PDL intact)
- floor pivots: S3 1,205.97 | S2 1,280.63 | S1 1,358.87 | P 1,433.53 | R1 1,511.77 | R2 1,586.43 | R3 1,664.67
- 1H ATR(14) 16.52 = 1.15% of spot | ATR vs 30d median x0.95
- distance to POC -1.91 ATR | VAH -3.19 ATR | VAL +2.80 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00047%/hr, BybitPerp +0.00042%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,396.00; enter on the reclaim
- entry 1,396.00 | stop 1,387.74 | T1 1,473.75 | T2 1,495.00
- R:R 9.41 at T1, 11.98 at T2 | risk 8.26
- invalid: 5m close below 1,387.74: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 9.41R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,495.00 while still inside value; buy the confirmation, not the poke
- entry 1,496.65 | stop 1,486.74 | T1 1,508.20 | T2 1,586.43
- R:R 1.16 at T1, 9.06 at T2 | risk 9.91
- invalid: 1H close back below 1,495.00: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 1.16R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,433.98 or pivot support near 1,433.98; buy the hold, not the touch
- entry 1,433.98 | stop 1,424.07 | T1 1,444.58 | T2 1,467.03
- R:R 1.07 at T1, 3.33 at T2 | risk 9.91
- invalid: 5m close below 1,424.07: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.07R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.50x the 1H ATR (~$8.26-$8.26); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
