# ETH perp (Hyperliquid) - 2026-12-21 06:33 UTC+05:30 (01:03 UTC)
spot 1,514.40 | mark 1,514.80 | oracle 1,515.21 | OI 727,550.03 ETH (-1.823% vs last run, -5.21% 24h)
funding +0.00002%/hr (~+0.21%/yr, 23th pct of last 500h) | 24h notional $553.6m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,534.58 / 1,484.39) | 0 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 38% of prior range | 0 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 23th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -5.2%, price -3.1%: no edge | 0 |

## 2) Intraday regime - breakout-attempt, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,365.00 | POC 1,462.75 | VAH 1,505.00 (width 140.00 = 9.24% of spot, 240 bars)
- developing session (4% elapsed): VAL 1,526.50 | POC 1,539.75 | VAH 1,542.00
- session VWAP 1,530.74 (+1s 1,539.13 / -1s 1,522.35) | prior session VWAP 1,543.92
- prior day: PDH 1,581.80 | PDL 1,515.30 | PDC 1,540.90 (PDH intact, PDL swept)
- floor pivots: S3 1,443.70 | S2 1,479.50 | S1 1,510.20 | P 1,546.00 | R1 1,576.70 | R2 1,612.50 | R3 1,643.20
- 1H ATR(14) 16.12 = 1.06% of spot | ATR vs 30d median x1.11
- distance to POC +3.20 ATR | VAH +0.58 ATR | VAL +9.27 ATR | closes outside value (last 20): 100%
- cross-venue funding: BinPerp -0.00004%/hr, BybitPerp +0.00017%/hr, HlPerp +0.00006%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 0.6 ATR above VAH 1,505.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,505.00 | stop 1,589.86 | T1 1,462.75 | T2 1,365.00
- R:R 0.50 at T1, 1.65 at T2 | risk 84.86
- invalid: 5m close above 1,589.86: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.50R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 0.6 ATR above VAH 1,505.00; long the retest that holds above it
- entry 1,505.00 | stop 1,492.91 | T1 1,576.70 | T2 1,612.50
- R:R 5.93 at T1, 8.89 at T2 | risk 12.09
- invalid: 1H close back inside value (below 1,505.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 5.93R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,530.74 or pivot support near 1,510.20; buy the hold, not the touch
- entry 1,510.20 | stop 1,500.53 | T1 1,539.13 | T2 1,576.70
- R:R 2.99 at T1, 6.87 at T2 | risk 9.67
- invalid: 5m close below 1,500.53: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.99R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$9.67-$12.09); funding runs +0.0006%/day ($+0.00/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
