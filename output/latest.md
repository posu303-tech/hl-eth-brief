# ETH perp (Hyperliquid) - 2026-12-22 21:14 UTC+05:30 (15:44 UTC)
spot 1,474.35 | mark 1,474.20 | oracle 1,474.90 | OI 695,051.64 ETH (-1.353% vs last run, -3.91% 24h)
funding +0.00086%/hr (~+7.51%/yr, 47th pct of last 500h) | 24h notional $553.2m

## 1) HTF bias - BALANCED (-2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,492.34 / 1,484.38) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 34% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 47th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -3.9%, price -0.2%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,362.50 | POC 1,483.25 | VAH 1,510.50 (width 148.00 = 10.04% of spot, 240 bars)
- developing session (66% elapsed): VAL 1,449.00 | POC 1,465.25 | VAH 1,482.00
- session VWAP 1,474.28 (+1s 1,490.25 / -1s 1,458.31) | prior session VWAP 1,491.09
- prior day: PDH 1,542.10 | PDL 1,458.50 | PDC 1,486.80 (PDH intact, PDL swept)
- floor pivots: S3 1,365.90 | S2 1,412.20 | S1 1,449.50 | P 1,495.80 | R1 1,533.10 | R2 1,579.40 | R3 1,616.70
- 1H ATR(14) 15.38 = 1.04% of spot | ATR vs 30d median x1.01
- distance to POC -0.58 ATR | VAH -2.35 ATR | VAL +7.27 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00021%/hr, BybitPerp +0.00019%/hr, HlPerp +0.00086%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,362.50; enter on the reclaim
- entry 1,362.50 | stop 1,354.81 | T1 1,483.25 | T2 1,510.50
- R:R 15.71 at T1, 19.25 at T2 | risk 7.69
- invalid: 5m close below 1,354.81: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 15.71R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,510.50 while still inside value; buy the confirmation, not the poke
- entry 1,512.04 | stop 1,502.81 | T1 1,533.10 | T2 1,542.10
- R:R 2.28 at T1, 3.26 at T2 | risk 9.23
- invalid: 1H close back below 1,510.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.28R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,474.28 or pivot support near 1,449.50; buy the hold, not the touch
- entry 1,449.50 | stop 1,440.27 | T1 1,480.25 | T2 1,490.25
- R:R 3.33 at T1, 4.42 at T2 | risk 9.23
- invalid: 5m close below 1,440.27: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$7.69-$9.23); funding runs +0.0206%/day ($+0.09/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
