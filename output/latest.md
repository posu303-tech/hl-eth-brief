# ETH perp (Hyperliquid) - 2026-12-02 14:12 UTC+05:30 (08:42 UTC)
spot 1,685.65 | mark 1,685.60 | oracle 1,686.07 | OI 655,024.36 ETH (+4.048% vs last run, +4.05% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $762.2m

## 1) HTF bias - BEARISH (-4 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,673.65 / 1,684.00) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 18% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +4.0% with price -0.9%: new shorts | -1 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,636.00 | POC 1,661.25 | VAH 1,718.50 (width 82.50 = 4.89% of spot, 240 bars)
- developing session (36% elapsed): VAL 1,659.50 | POC 1,661.25 | VAH 1,687.00
- session VWAP 1,677.36 (+1s 1,688.59 / -1s 1,666.12) | prior session VWAP 1,691.28
- prior day: PDH 1,725.60 | PDL 1,649.00 | PDC 1,662.60 (PDH intact, PDL intact)
- floor pivots: S3 1,555.93 | S2 1,602.47 | S1 1,632.53 | P 1,679.07 | R1 1,709.13 | R2 1,755.67 | R3 1,785.73
- 1H ATR(14) 14.37 = 0.85% of spot | ATR vs 30d median x0.89
- distance to POC +1.70 ATR | VAH -2.29 ATR | VAL +3.45 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00080%/hr, BybitPerp +0.00083%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,718.50; enter on the loss of the edge
- entry 1,718.50 | stop 1,725.69 | T1 1,661.25 | T2 1,636.00
- R:R 7.97 at T1, 11.48 at T2 | risk 7.19
- invalid: 5m close above 1,725.69: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 7.97R)

**S2 - Range expansion (short below VAL)** [SHORT]
- trigger: 1H close below VAL 1,636.00 while still inside value; sell the confirmation, not the poke
- entry 1,634.56 | stop 1,643.19 | T1 1,602.47 | T2 1,555.93
- R:R 3.72 at T1, 9.12 at T2 | risk 8.62
- invalid: 1H close back above 1,636.00: the expansion failed, mirror the long at VAH
- verdict: valid only if the trigger prints (T1 3.72R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,677.36 or pivot resistance near 1,709.13; sell the rejection, not the touch
- entry 1,709.13 | stop 1,717.76 | T1 1,680.39 | T2 1,666.12
- R:R 3.33 at T1, 4.99 at T2 | risk 8.62
- invalid: 5m close above 1,717.76: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$7.19-$8.62); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
