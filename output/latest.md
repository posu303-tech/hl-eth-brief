# ETH perp (Hyperliquid) - 2026-12-21 12:39 UTC+05:30 (07:09 UTC)
spot 1,517.95 | mark 1,517.90 | oracle 1,518.58 | OI 728,871.24 ETH (+0.182% vs last run, -2.55% 24h)
funding +0.00108%/hr (~+9.49%/yr, 54th pct of last 500h) | 24h notional $575.5m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,529.44 / 1,485.90) | 0 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 38% of prior range | 0 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 54th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -2.5%, price -1.7%: no edge | 0 |

## 2) Intraday regime - breakout-attempt, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,365.00 | POC 1,462.75 | VAH 1,505.00 (width 140.00 = 9.22% of spot, 240 bars)
- developing session (30% elapsed): VAL 1,495.50 | POC 1,505.25 | VAH 1,516.50
- session VWAP 1,510.88 (+1s 1,521.20 / -1s 1,500.56) | prior session VWAP 1,543.92
- prior day: PDH 1,581.80 | PDL 1,515.30 | PDC 1,540.90 (PDH intact, PDL swept)
- floor pivots: S3 1,443.70 | S2 1,479.50 | S1 1,510.20 | P 1,546.00 | R1 1,576.70 | R2 1,612.50 | R3 1,643.20
- 1H ATR(14) 15.69 = 1.03% of spot | ATR vs 30d median x1.08
- distance to POC +3.52 ATR | VAH +0.83 ATR | VAL +9.75 ATR | closes outside value (last 20): 90%
- cross-venue funding: BinPerp +0.00020%/hr, BybitPerp +0.00008%/hr, HlPerp +0.00111%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 0.8 ATR above VAH 1,505.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,505.00 | stop 1,589.65 | T1 1,462.75 | T2 1,365.00
- R:R 0.50 at T1, 1.65 at T2 | risk 84.65
- invalid: 5m close above 1,589.65: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.50R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 0.8 ATR above VAH 1,505.00; long the retest that holds above it
- entry 1,505.00 | stop 1,493.23 | T1 1,576.70 | T2 1,612.50
- R:R 6.09 at T1, 9.13 at T2 | risk 11.77
- invalid: 1H close back inside value (below 1,505.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 6.09R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,510.88 or pivot support near 1,510.88; buy the hold, not the touch
- entry 1,510.88 | stop 1,501.47 | T1 1,521.20 | T2 1,542.27
- R:R 1.10 at T1, 3.33 at T2 | risk 9.42
- invalid: 5m close below 1,501.47: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.10R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$11.77-$11.77); funding runs +0.0260%/day ($+0.11/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
