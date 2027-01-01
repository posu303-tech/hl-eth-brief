# ETH perp (Hyperliquid) - 2027-01-01 05:43 UTC+05:30 (00:13 UTC)
spot 1,602.95 | mark 1,602.95 | oracle 1,603.80 | OI 630,113.61 ETH (+0.106% vs last run, -7.14% 24h)
funding +0.00027%/hr (~+2.37%/yr, 19th pct of last 500h) | 24h notional $870.6m

## 1) HTF bias - BALANCED (+1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,596.76 / 1,566.49) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 27% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 19th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -7.1%, price +0.4%: no edge | 0 |

## 2) Intraday regime - breakout-attempt, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,521.50 | POC 1,576.75 | VAH 1,599.00 (width 77.50 = 4.83% of spot, 240 bars)
- session VWAP 1,601.60 (+1s 1,601.60 / -1s 1,601.60) | prior session VWAP 1,621.62
- prior day: PDH 1,659.00 | PDL 1,576.50 | PDC 1,598.80 (PDH intact, PDL intact)
- floor pivots: S3 1,481.37 | S2 1,528.93 | S1 1,563.87 | P 1,611.43 | R1 1,646.37 | R2 1,693.93 | R3 1,728.87
- 1H ATR(14) 14.94 = 0.93% of spot | ATR vs 30d median x0.95
- distance to POC +1.75 ATR | VAH +0.26 ATR | VAL +5.45 ATR | closes outside value (last 20): 65%
- cross-venue funding: BinPerp +0.00054%/hr, BybitPerp +0.00039%/hr, HlPerp +0.00027%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 0.3 ATR above VAH 1,599.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,599.00 | stop 1,666.47 | T1 1,576.75 | T2 1,521.50
- R:R 0.33 at T1, 1.15 at T2 | risk 67.47
- invalid: 5m close above 1,666.47: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.33R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 0.3 ATR above VAH 1,599.00; long the retest that holds above it
- entry 1,599.00 | stop 1,587.79 | T1 1,646.37 | T2 1,659.00
- R:R 4.23 at T1, 5.35 at T2 | risk 11.21
- invalid: 1H close back inside value (below 1,599.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 4.23R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,601.60 or pivot support near 1,563.87; buy the hold, not the touch
- entry 1,563.87 | stop 1,554.90 | T1 1,576.75 | T2 1,593.76
- R:R 1.44 at T1, 3.33 at T2 | risk 8.97
- invalid: 5m close below 1,554.90: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.44R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$11.21-$11.21); funding runs +0.0065%/day ($+0.03/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
