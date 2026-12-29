# ETH perp (Hyperliquid) - 2026-12-29 16:12 UTC+05:30 (10:42 UTC)
spot 1,552.55 | mark 1,551.90 | oracle 1,552.60 | OI 654,721.47 ETH (-3.863% vs last run, +0.27% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $460.5m

## 1) HTF bias - BALANCED (+1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,564.18 / 1,548.03) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 86% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +0.3%, price +1.3%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,515.50 | POC 1,562.25 | VAH 1,589.50 (width 74.00 = 4.77% of spot, 240 bars)
- developing session (45% elapsed): VAL 1,559.00 | POC 1,574.75 | VAH 1,585.00
- session VWAP 1,567.41 (+1s 1,578.30 / -1s 1,556.52) | prior session VWAP 1,549.04
- prior day: PDH 1,582.50 | PDL 1,521.60 | PDC 1,573.90 (PDH swept, PDL intact)
- floor pivots: S3 1,475.27 | S2 1,498.43 | S1 1,536.17 | P 1,559.33 | R1 1,597.07 | R2 1,620.23 | R3 1,657.97
- 1H ATR(14) 12.74 = 0.82% of spot | ATR vs 30d median x1.00
- distance to POC -0.76 ATR | VAH -2.90 ATR | VAL +2.91 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00106%/hr, BybitPerp +0.00071%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,515.50; enter on the reclaim
- entry 1,515.50 | stop 1,509.13 | T1 1,562.25 | T2 1,589.50
- R:R 7.34 at T1, 11.61 at T2 | risk 6.37
- invalid: 5m close below 1,509.13: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 7.34R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,589.50 while still inside value; buy the confirmation, not the poke
- entry 1,590.77 | stop 1,583.13 | T1 1,597.07 | T2 1,620.23
- R:R 0.82 at T1, 3.85 at T2 | risk 7.65
- invalid: 1H close back below 1,589.50: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 0.82R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,567.41 or pivot support near 1,536.17; buy the hold, not the touch
- entry 1,536.17 | stop 1,528.52 | T1 1,561.65 | T2 1,578.30
- R:R 3.33 at T1, 5.51 at T2 | risk 7.65
- invalid: 5m close below 1,528.52: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.37-$7.65); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
