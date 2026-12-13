# ETH perp (Hyperliquid) - 2026-12-13 18:34 UTC+05:30 (13:04 UTC)
spot 1,473.05 | mark 1,473.10 | oracle 1,473.80 | OI 759,992.94 ETH (+0.776% vs last run, -0.57% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $377.3m

## 1) HTF bias - BALANCED (-1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,466.39 / 1,478.00) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 30% of prior range | -1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -0.6%, price +0.5%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,364.00 | POC 1,438.75 | VAH 1,562.00 (width 198.00 = 13.44% of spot, 240 bars)
- developing session (54% elapsed): VAL 1,467.50 | POC 1,472.75 | VAH 1,487.50
- session VWAP 1,478.84 (+1s 1,486.96 / -1s 1,470.72) | prior session VWAP 1,462.19
- prior day: PDH 1,477.90 | PDL 1,448.70 | PDC 1,457.40 (PDH swept, PDL intact)
- floor pivots: S3 1,415.57 | S2 1,432.13 | S1 1,444.77 | P 1,461.33 | R1 1,473.97 | R2 1,490.53 | R3 1,503.17
- 1H ATR(14) 9.49 = 0.64% of spot | ATR vs 30d median x1.03
- distance to POC +3.62 ATR | VAH -9.38 ATR | VAL +11.49 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00073%/hr, BybitPerp +0.00027%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,562.00; enter on the loss of the edge
- entry 1,562.00 | stop 1,566.74 | T1 1,438.75 | T2 1,364.00
- R:R 25.98 at T1, 41.74 at T2 | risk 4.74
- invalid: 5m close above 1,566.74: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 25.98R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,562.00 while still inside value; buy the confirmation, not the poke
- entry 1,562.95 | stop 1,557.26 | T1 1,760.95 | T2 1,580.03
- R:R 34.78 at T1, 3.00 at T2 | risk 5.69
- invalid: 1H close back below 1,562.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 34.78R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,478.84 or pivot support near 1,461.33; buy the hold, not the touch
- entry 1,461.33 | stop 1,455.64 | T1 1,473.97 | T2 1,477.90
- R:R 2.22 at T1, 2.91 at T2 | risk 5.69
- invalid: 5m close below 1,455.64: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.22R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$4.74-$5.69); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
