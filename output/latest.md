# ETH perp (Hyperliquid) - 2026-12-29 00:21 UTC+05:30 (18:51 UTC)
spot 1,541.05 | mark 1,540.96 | oracle 1,541.63 | OI 665,894.41 ETH (+1.981% vs last run, +0.78% 24h)
funding +0.00097%/hr (~+8.53%/yr, 39th pct of last 500h) | 24h notional $734.1m

## 1) HTF bias - BALANCED (-1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,563.23 / 1,545.14) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 23% of prior range | -1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 39th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +0.8%, price -4.1%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,497.00 | POC 1,563.25 | VAH 1,593.00 (width 96.00 = 6.23% of spot, 240 bars)
- developing session (79% elapsed): VAL 1,526.50 | POC 1,535.75 | VAH 1,557.50
- session VWAP 1,547.05 (+1s 1,561.58 / -1s 1,532.53) | prior session VWAP 1,589.34
- prior day: PDH 1,615.00 | PDL 1,566.70 | PDC 1,577.90 (PDH intact, PDL swept)
- floor pivots: S3 1,509.77 | S2 1,538.23 | S1 1,558.07 | P 1,586.53 | R1 1,606.37 | R2 1,634.83 | R3 1,654.67
- 1H ATR(14) 12.64 = 0.82% of spot | ATR vs 30d median x1.00
- distance to POC -1.76 ATR | VAH -4.11 ATR | VAL +3.49 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00080%/hr, BybitPerp +0.00051%/hr, HlPerp +0.00097%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,497.00; enter on the reclaim
- entry 1,497.00 | stop 1,490.68 | T1 1,563.25 | T2 1,593.00
- R:R 10.48 at T1, 15.19 at T2 | risk 6.32
- invalid: 5m close below 1,490.68: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 10.48R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,593.00 while still inside value; buy the confirmation, not the poke
- entry 1,594.26 | stop 1,586.68 | T1 1,606.37 | T2 1,615.00
- R:R 1.60 at T1, 2.73 at T2 | risk 7.58
- invalid: 1H close back below 1,593.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 1.60R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,547.05 or pivot resistance near 1,547.05; sell the rejection, not the touch
- entry 1,547.05 | stop 1,554.64 | T1 1,532.53 | T2 1,521.78
- R:R 1.92 at T1, 3.33 at T2 | risk 7.58
- invalid: 5m close above 1,554.64: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.92R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.32-$7.58); funding runs +0.0234%/day ($+0.10/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
