# ETH perp (Hyperliquid) - 2026-12-23 07:34 UTC+05:30 (02:04 UTC)
spot 1,514.95 | mark 1,515.10 | oracle 1,515.83 | OI 668,305.57 ETH (-7.612% vs last run, -6.19% 24h)
funding +0.00035%/hr (~+3.03%/yr, 26th pct of last 500h) | 24h notional $1,121.3m

## 1) HTF bias - BULLISH (+3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,499.58 / 1,487.05) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 72% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 26th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -6.2%, price +1.8%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,415.00 | POC 1,483.25 | VAH 1,574.00 (width 159.00 = 10.50% of spot, 240 bars)
- developing session (9% elapsed): VAL 1,521.00 | POC 1,528.75 | VAH 1,535.50
- session VWAP 1,530.52 (+1s 1,537.15 / -1s 1,523.88) | prior session VWAP 1,510.65
- prior day: PDH 1,584.60 | PDL 1,446.40 | PDC 1,546.20 (PDH intact, PDL intact)
- floor pivots: S3 1,328.67 | S2 1,387.53 | S1 1,466.87 | P 1,525.73 | R1 1,605.07 | R2 1,663.93 | R3 1,743.27
- 1H ATR(14) 20.13 = 1.33% of spot | ATR vs 30d median x1.30
- distance to POC +1.58 ATR | VAH -2.93 ATR | VAL +4.97 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00088%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00069%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,574.00; enter on the loss of the edge
- entry 1,574.00 | stop 1,584.06 | T1 1,483.25 | T2 1,415.00
- R:R 9.02 at T1, 15.80 at T2 | risk 10.06
- invalid: 5m close above 1,584.06: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 9.02R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,574.00 while still inside value; buy the confirmation, not the poke
- entry 1,576.01 | stop 1,563.94 | T1 1,584.60 | T2 1,605.07
- R:R 0.71 at T1, 2.41 at T2 | risk 12.08
- invalid: 1H close back below 1,574.00: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 0.71R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,530.52 or pivot support near 1,466.87; buy the hold, not the touch
- entry 1,466.87 | stop 1,454.79 | T1 1,483.25 | T2 1,507.12
- R:R 1.36 at T1, 3.33 at T2 | risk 12.08
- invalid: 5m close below 1,454.79: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.36R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.50x the 1H ATR (~$10.06-$10.06); funding runs +0.0083%/day ($+0.03/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
