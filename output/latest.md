# ETH perp (Hyperliquid) - 2026-12-26 11:04 UTC+05:30 (05:34 UTC)
spot 1,558.15 | mark 1,558.10 | oracle 1,559.01 | OI 650,820.67 ETH (-0.638% vs last run, -2.84% 24h)
funding -0.00020%/hr (~-1.75%/yr, 9th pct of last 500h) | 24h notional $651.2m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,566.42 / 1,524.47) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 48% of prior range | 0 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 9th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -2.8%, price -0.9%: no edge | 0 |

## 2) Intraday regime - failed-auction, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,458.00 | POC 1,563.25 | VAH 1,580.50 (width 122.50 = 7.86% of spot, 240 bars)
- developing session (23% elapsed): VAL 1,551.50 | POC 1,570.75 | VAH 1,578.00
- session VWAP 1,570.77 (+1s 1,582.00 / -1s 1,559.54) | prior session VWAP 1,585.50
- prior day: PDH 1,624.60 | PDL 1,555.10 | PDC 1,588.50 (PDH intact, PDL swept)
- floor pivots: S3 1,484.70 | S2 1,519.90 | S1 1,554.20 | P 1,589.40 | R1 1,623.70 | R2 1,658.90 | R3 1,693.20
- 1H ATR(14) 14.10 = 0.90% of spot | ATR vs 30d median x0.98
- distance to POC -0.36 ATR | VAH -1.59 ATR | VAL +7.10 ATR | closes outside value (last 20): 50%
- cross-venue funding: BinPerp +0.00055%/hr, BybitPerp -0.00033%/hr, HlPerp -0.00020%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,458.00; enter on the reclaim
- entry 1,458.00 | stop 1,450.95 | T1 1,563.25 | T2 1,580.50
- R:R 14.93 at T1, 17.38 at T2 | risk 7.05
- invalid: 5m close below 1,450.95: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 14.93R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,580.50 while still inside value; buy the confirmation, not the poke
- entry 1,581.91 | stop 1,573.45 | T1 1,623.70 | T2 1,658.90
- R:R 4.94 at T1, 9.10 at T2 | risk 8.46
- invalid: 1H close back below 1,580.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 4.94R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,570.77 or pivot support near 1,554.20; buy the hold, not the touch
- entry 1,554.20 | stop 1,545.74 | T1 1,563.25 | T2 1,580.50
- R:R 1.07 at T1, 3.11 at T2 | risk 8.46
- invalid: 5m close below 1,545.74: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.07R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$7.05-$8.46); funding runs -0.0048%/day ($-0.02/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
