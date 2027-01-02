# ETH perp (Hyperliquid) - 2027-01-02 16:46 UTC+05:30 (11:16 UTC)
spot 1,527.15 | mark 1,527.10 | oracle 1,528.05 | OI 622,379.36 ETH (+0.605% vs last run, -0.55% 24h)
funding -0.00102%/hr (~-8.90%/yr, 2th pct of last 500h) | 24h notional $708.7m

## 1) HTF bias - BALANCED (-2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,573.80 / 1,569.15) | 0 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 9% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 2th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -0.6%, price -5.7%: no edge | 0 |

## 2) Intraday regime - trend-down, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,534.00 | POC 1,576.75 | VAH 1,604.50 (width 70.50 = 4.62% of spot, 240 bars)
- developing session (47% elapsed): VAL 1,518.50 | POC 1,523.25 | VAH 1,539.00
- session VWAP 1,531.70 (+1s 1,541.00 / -1s 1,522.40) | prior session VWAP 1,585.81
- prior day: PDH 1,628.00 | PDL 1,541.80 | PDC 1,549.60 (PDH intact, PDL swept)
- floor pivots: S3 1,432.07 | S2 1,486.93 | S1 1,518.27 | P 1,573.13 | R1 1,604.47 | R2 1,659.33 | R3 1,690.67
- 1H ATR(14) 13.74 = 0.90% of spot | ATR vs 30d median x1.11
- distance to POC -3.61 ATR | VAH -5.63 ATR | VAL -0.50 ATR | closes outside value (last 20): 65%
- cross-venue funding: BinPerp +0.00015%/hr, BybitPerp -0.00114%/hr, HlPerp -0.00102%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 0.5 ATR below VAL 1,534.00; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,534.00 | stop 1,520.28 | T1 1,576.75 | T2 1,604.50
- R:R 3.12 at T1, 5.14 at T2 | risk 13.72
- invalid: 5m close below 1,520.28: the sweep was acceptance
- verdict: valid only if the trigger prints (T1 3.12R)

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 0.5 ATR below VAL 1,534.00; short the retest that fails at it
- entry 1,534.00 | stop 1,544.31 | T1 1,518.27 | T2 1,486.93
- R:R 1.53 at T1, 4.57 at T2 | risk 10.31
- invalid: 1H close back inside value (above 1,534.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 1.53R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,531.70 or pivot support near 1,518.27; buy the hold, not the touch
- entry 1,518.27 | stop 1,510.02 | T1 1,541.00 | T2 1,576.75
- R:R 2.76 at T1, 7.09 at T2 | risk 8.25
- invalid: 5m close below 1,510.02: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.76R)

## 4) Risk note
Stops sit 0.60-1.00x the 1H ATR (~$8.25-$13.72); funding runs -0.0244%/day ($-0.10/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
