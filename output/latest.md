# ETH perp (Hyperliquid) - 2026-12-07 08:45 UTC+05:30 (03:15 UTC)
spot 1,464.75 | mark 1,464.70 | oracle 1,465.50 | OI 771,325.32 ETH (+0.848% vs last run, +0.85% 24h)
funding -0.00019%/hr (~-1.63%/yr, 28th pct of last 500h) | 24h notional $1,057.5m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,427.23 / 1,539.90) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 76% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 28th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +0.8%, price +6.1%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,418.50 | POC 1,662.25 | VAH 1,762.00 (width 343.50 = 23.45% of spot, 240 bars)
- developing session (14% elapsed): VAL 1,435.00 | POC 1,456.25 | VAH 1,478.00
- session VWAP 1,447.28 (+1s 1,462.29 / -1s 1,432.26) | prior session VWAP 1,415.13
- prior day: PDH 1,464.30 | PDL 1,326.50 | PDC 1,431.30 (PDH swept, PDL intact)
- floor pivots: S3 1,212.63 | S2 1,269.57 | S1 1,350.43 | P 1,407.37 | R1 1,488.23 | R2 1,545.17 | R3 1,626.03
- 1H ATR(14) 23.87 = 1.63% of spot | ATR vs 30d median x0.82
- distance to POC -8.27 ATR | VAH -12.45 ATR | VAL +1.94 ATR | closes outside value (last 20): 30%
- cross-venue funding: BinPerp +0.00046%/hr, BybitPerp -0.00005%/hr, HlPerp -0.00021%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,418.50; enter on the reclaim
- entry 1,418.50 | stop 1,406.56 | T1 1,662.25 | T2 1,762.00
- R:R 20.42 at T1, 28.78 at T2 | risk 11.94
- invalid: 5m close below 1,406.56: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 20.42R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,762.00 while still inside value; buy the confirmation, not the poke
- entry 1,764.39 | stop 1,750.06 | T1 2,107.89 | T2 1,807.36
- R:R 23.98 at T1, 3.00 at T2 | risk 14.32
- invalid: 1H close back below 1,762.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 23.98R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,447.28 or pivot support near 1,447.28; buy the hold, not the touch
- entry 1,447.28 | stop 1,432.95 | T1 1,462.29 | T2 1,488.23
- R:R 1.05 at T1, 2.86 at T2 | risk 14.32
- invalid: 5m close below 1,432.95: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.05R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$11.94-$14.32); funding runs -0.0045%/day ($-0.02/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
