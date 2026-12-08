# ETH perp (Hyperliquid) - 2026-12-08 09:41 UTC+05:30 (04:11 UTC)
spot 1,437.15 | mark 1,437.00 | oracle 1,437.60 | OI 745,953.75 ETH (-3.289% vs last run, -3.29% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,105.1m

## 1) HTF bias - BEARISH (-4 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,446.13 / 1,522.48) | -1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 26% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -3.3%, price -2.0%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,414.00 | POC 1,662.75 | VAH 1,699.50 (width 285.50 = 19.87% of spot, 240 bars)
- developing session (17% elapsed): VAL 1,431.00 | POC 1,438.25 | VAH 1,440.50
- session VWAP 1,435.51 (+1s 1,439.75 / -1s 1,431.27) | prior session VWAP 1,466.43
- prior day: PDH 1,517.70 | PDL 1,416.20 | PDC 1,442.50 (PDH intact, PDL intact)
- floor pivots: S3 1,298.40 | S2 1,357.30 | S1 1,399.90 | P 1,458.80 | R1 1,501.40 | R2 1,560.30 | R3 1,602.90
- 1H ATR(14) 18.48 = 1.29% of spot | ATR vs 30d median x0.86
- distance to POC -12.21 ATR | VAH -14.20 ATR | VAL +1.25 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00059%/hr, BybitPerp +0.00018%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,414.00; enter on the reclaim
- entry 1,414.00 | stop 1,404.76 | T1 1,662.75 | T2 1,699.50
- R:R 26.92 at T1, 30.90 at T2 | risk 9.24
- invalid: 5m close below 1,404.76: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 26.92R)

**S2 - Range expansion (short below VAL)** [SHORT]
- trigger: 1H close below VAL 1,414.00 while still inside value; sell the confirmation, not the poke
- entry 1,412.15 | stop 1,423.24 | T1 1,399.90 | T2 1,357.30
- R:R 1.10 at T1, 4.95 at T2 | risk 11.09
- invalid: 1H close back above 1,414.00: the expansion failed, mirror the long at VAH
- verdict: STAND ASIDE - T1 pays 1.10R, below the 1.5R floor

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,435.51 or pivot resistance near 1,458.80; sell the rejection, not the touch
- entry 1,458.80 | stop 1,469.89 | T1 1,431.27 | T2 1,421.84
- R:R 2.48 at T1, 3.33 at T2 | risk 11.09
- invalid: 5m close above 1,469.89: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.48R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$9.24-$11.09); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
