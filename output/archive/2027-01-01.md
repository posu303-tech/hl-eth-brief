# ETH perp (Hyperliquid) - 2027-01-01 13:30 UTC+05:30 (08:00 UTC)
spot 1,599.45 | mark 1,599.50 | oracle 1,600.45 | OI 625,828.16 ETH (-0.680% vs last run, -4.47% 24h)
funding -0.00092%/hr (~-8.06%/yr, 3th pct of last 500h) | 24h notional $580.3m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,596.02 / 1,568.60) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 27% of prior range | -1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 3th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -4.5%, price -2.8%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,521.50 | POC 1,576.75 | VAH 1,599.00 (width 77.50 = 4.85% of spot, 240 bars)
- developing session (33% elapsed): VAL 1,591.00 | POC 1,593.25 | VAH 1,602.00
- session VWAP 1,596.37 (+1s 1,600.83 / -1s 1,591.91) | prior session VWAP 1,621.62
- prior day: PDH 1,659.00 | PDL 1,576.50 | PDC 1,598.80 (PDH intact, PDL intact)
- floor pivots: S3 1,481.37 | S2 1,528.93 | S1 1,563.87 | P 1,611.43 | R1 1,646.37 | R2 1,693.93 | R3 1,728.87
- 1H ATR(14) 11.91 = 0.74% of spot | ATR vs 30d median x0.79
- distance to POC +1.91 ATR | VAH +0.04 ATR | VAL +6.54 ATR | closes outside value (last 20): 35%
- cross-venue funding: BinPerp +0.00048%/hr, BybitPerp +0.00007%/hr, HlPerp -0.00057%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 0.0 ATR above VAH 1,599.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,599.00 | stop 1,664.96 | T1 1,576.75 | T2 1,521.50
- R:R 0.34 at T1, 1.18 at T2 | risk 65.96
- invalid: 5m close above 1,664.96: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.34R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 0.0 ATR above VAH 1,599.00; long the retest that holds above it
- entry 1,599.00 | stop 1,590.07 | T1 1,646.37 | T2 1,659.00
- R:R 5.30 at T1, 6.72 at T2 | risk 8.93
- invalid: 1H close back inside value (below 1,599.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 5.30R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,596.37 or pivot support near 1,596.37; buy the hold, not the touch
- entry 1,596.37 | stop 1,589.22 | T1 1,620.19 | T2 1,646.37
- R:R 3.33 at T1, 7.00 at T2 | risk 7.15
- invalid: 5m close below 1,589.22: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$7.15-$8.93); funding runs -0.0221%/day ($-0.09/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
