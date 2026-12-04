# ETH perp (Hyperliquid) - 2026-12-04 13:13 UTC+05:30 (07:43 UTC)
spot 1,550.25 | mark 1,550.10 | oracle 1,550.61 | OI 757,593.02 ETH (-3.279% vs last run, -3.28% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $2,392.6m

## 1) HTF bias - BALANCED (-1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,612.72 / 1,657.64) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 70% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -3.3%, price -1.7%: no edge | 0 |

## 2) Intraday regime - breakout-attempt, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,604.50 | POC 1,662.25 | VAH 1,712.50 (width 108.00 = 6.97% of spot, 240 bars)
- developing session (32% elapsed): VAL 1,543.50 | POC 1,574.25 | VAH 1,600.50
- session VWAP 1,584.17 (+1s 1,606.69 / -1s 1,561.66) | prior session VWAP 1,576.50
- prior day: PDH 1,670.70 | PDL 1,480.20 | PDC 1,614.10 (PDH intact, PDL intact)
- floor pivots: S3 1,315.47 | S2 1,397.83 | S1 1,505.97 | P 1,588.33 | R1 1,696.47 | R2 1,778.83 | R3 1,886.97
- 1H ATR(14) 28.37 = 1.83% of spot | ATR vs 30d median x1.03
- distance to POC -3.95 ATR | VAH -5.72 ATR | VAL -1.91 ATR | closes outside value (last 20): 65%
- cross-venue funding: BinPerp +0.00053%/hr, BybitPerp +0.00047%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 1.9 ATR below VAL 1,604.50; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,604.50 | stop 1,466.01 | T1 1,662.25 | T2 1,712.50
- R:R 0.42 at T1, 0.78 at T2 | risk 138.49
- invalid: 5m close below 1,466.01: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.42R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 1.9 ATR below VAL 1,604.50; short the retest that fails at it
- entry 1,604.50 | stop 1,625.78 | T1 1,505.97 | T2 1,480.20
- R:R 4.63 at T1, 5.84 at T2 | risk 21.28
- invalid: 1H close back inside value (above 1,604.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 4.63R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,584.17 or pivot support near 1,505.97; buy the hold, not the touch
- entry 1,505.97 | stop 1,488.94 | T1 1,562.71 | T2 1,606.69
- R:R 3.33 at T1, 5.92 at T2 | risk 17.02
- invalid: 5m close below 1,488.94: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$17.02-$21.28); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
