# ETH perp (Hyperliquid) - 2026-12-11 05:26 UTC+05:30 (23:56 UTC)
spot 1,446.15 | mark 1,446.10 | oracle 1,446.71 | OI 736,036.99 ETH (-0.733% vs last run, 24h n/a until the store has a day)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $676.1m

## 1) HTF bias - BALANCED (-1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,465.89 / 1,492.86) | -1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 78% of prior range | +1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | n/a (needs a stored baseline) | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,358.50 | POC 1,438.25 | VAH 1,617.00 (width 258.50 = 17.88% of spot, 240 bars)
- developing session (100% elapsed): VAL 1,459.50 | POC 1,467.75 | VAH 1,485.00
- session VWAP 1,469.82 (+1s 1,482.32 / -1s 1,457.33) | prior session VWAP 1,475.74
- prior day: PDH 1,540.10 | PDL 1,402.10 | PDC 1,509.50 (PDH intact, PDL intact)
- floor pivots: S3 1,289.70 | S2 1,345.90 | S1 1,427.70 | P 1,483.90 | R1 1,565.70 | R2 1,621.90 | R3 1,703.70
- 1H ATR(14) 16.56 = 1.15% of spot | ATR vs 30d median x0.91
- distance to POC +0.48 ATR | VAH -10.32 ATR | VAL +5.29 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00060%/hr, BybitPerp +0.00032%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,617.00; enter on the loss of the edge
- entry 1,617.00 | stop 1,625.28 | T1 1,438.25 | T2 1,358.50
- R:R 21.58 at T1, 31.21 at T2 | risk 8.28
- invalid: 5m close above 1,625.28: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 21.58R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,617.00 while still inside value; buy the confirmation, not the poke
- entry 1,618.66 | stop 1,608.72 | T1 1,703.70 | T2 1,877.16
- R:R 8.56 at T1, 26.01 at T2 | risk 9.94
- invalid: 1H close back below 1,617.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 8.56R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,469.82 or pivot support near 1,427.70; buy the hold, not the touch
- entry 1,427.70 | stop 1,417.76 | T1 1,438.25 | T2 1,460.83
- R:R 1.06 at T1, 3.33 at T2 | risk 9.94
- invalid: 5m close below 1,417.76: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.06R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$8.28-$9.94); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
