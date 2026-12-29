# ETH perp (Hyperliquid) - 2026-12-29 07:47 UTC+05:30 (02:17 UTC)
spot 1,566.55 | mark 1,566.50 | oracle 1,567.10 | OI 681,030.52 ETH (+2.273% vs last run, +3.67% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $559.8m

## 1) HTF bias - BULLISH (+3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,562.36 / 1,546.23) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 86% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +3.7% with price +0.2%: new longs | +1 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,515.50 | POC 1,562.25 | VAH 1,589.50 (width 74.00 = 4.72% of spot, 240 bars)
- developing session (10% elapsed): VAL 1,571.50 | POC 1,574.75 | VAH 1,578.50
- session VWAP 1,574.69 (+1s 1,577.69 / -1s 1,571.69) | prior session VWAP 1,549.04
- prior day: PDH 1,582.50 | PDL 1,521.60 | PDC 1,573.90 (PDH swept, PDL intact)
- floor pivots: S3 1,475.27 | S2 1,498.43 | S1 1,536.17 | P 1,559.33 | R1 1,597.07 | R2 1,620.23 | R3 1,657.97
- 1H ATR(14) 13.05 = 0.83% of spot | ATR vs 30d median x1.02
- distance to POC +0.33 ATR | VAH -1.76 ATR | VAL +3.91 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp -0.00003%/hr, BybitPerp +0.00017%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,589.50; enter on the loss of the edge
- entry 1,589.50 | stop 1,596.02 | T1 1,562.25 | T2 1,515.50
- R:R 4.18 at T1, 11.34 at T2 | risk 6.52
- invalid: 5m close above 1,596.02: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 4.18R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,589.50 while still inside value; buy the confirmation, not the poke
- entry 1,590.80 | stop 1,582.98 | T1 1,597.07 | T2 1,620.23
- R:R 0.80 at T1, 3.76 at T2 | risk 7.83
- invalid: 1H close back below 1,589.50: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 0.80R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,574.69 or pivot support near 1,559.33; buy the hold, not the touch
- entry 1,559.33 | stop 1,551.50 | T1 1,577.69 | T2 1,585.43
- R:R 2.34 at T1, 3.33 at T2 | risk 7.83
- invalid: 5m close below 1,551.50: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.34R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.52-$7.83); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
