# ETH perp (Hyperliquid) - 2026-12-14 09:50 UTC+05:30 (04:20 UTC)
spot 1,470.15 | mark 1,470.10 | oracle 1,470.86 | OI 759,288.10 ETH (-0.093% vs last run, +0.68% 24h)
funding +0.00022%/hr (~+1.92%/yr, 34th pct of last 500h) | 24h notional $578.5m

## 1) HTF bias - BALANCED (-2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,470.06 / 1,477.56) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 32% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 34th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +0.7%, price -0.1%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,365.00 | POC 1,438.75 | VAH 1,502.50 (width 137.50 = 9.35% of spot, 240 bars)
- developing session (18% elapsed): VAL 1,468.00 | POC 1,483.25 | VAH 1,488.50
- session VWAP 1,473.04 (+1s 1,481.78 / -1s 1,464.30) | prior session VWAP 1,477.25
- prior day: PDH 1,496.00 | PDL 1,456.90 | PDC 1,469.60 (PDH intact, PDL swept)
- floor pivots: S3 1,413.23 | S2 1,435.07 | S1 1,452.33 | P 1,474.17 | R1 1,491.43 | R2 1,513.27 | R3 1,530.53
- 1H ATR(14) 12.22 = 0.83% of spot | ATR vs 30d median x1.32
- distance to POC +2.57 ATR | VAH -2.65 ATR | VAL +8.61 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00004%/hr, BybitPerp +0.00035%/hr, HlPerp +0.00023%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,502.50; enter on the loss of the edge
- entry 1,502.50 | stop 1,508.61 | T1 1,438.75 | T2 1,365.00
- R:R 10.43 at T1, 22.51 at T2 | risk 6.11
- invalid: 5m close above 1,508.61: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 10.43R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,502.50 while still inside value; buy the confirmation, not the poke
- entry 1,503.72 | stop 1,496.39 | T1 1,513.27 | T2 1,530.53
- R:R 1.30 at T1, 3.66 at T2 | risk 7.33
- invalid: 1H close back below 1,502.50: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 1.30R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,473.04 or pivot support near 1,452.33; buy the hold, not the touch
- entry 1,452.33 | stop 1,445.00 | T1 1,476.77 | T2 1,481.78
- R:R 3.33 at T1, 4.02 at T2 | risk 7.33
- invalid: 5m close below 1,445.00: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.11-$7.33); funding runs +0.0053%/day ($+0.02/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
