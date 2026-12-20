# ETH perp (Hyperliquid) - 2026-12-20 22:38 UTC+05:30 (17:08 UTC)
spot 1,547.15 | mark 1,547.10 | oracle 1,547.70 | OI 744,390.90 ETH (-1.302% vs last run, -2.53% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $588.8m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,532.69 / 1,479.74) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 66% of prior range | +1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -2.5%, price -0.7%: no edge | 0 |

## 2) Intraday regime - breakout-attempt, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,379.50 | POC 1,463.25 | VAH 1,505.00 (width 125.50 = 8.11% of spot, 240 bars)
- developing session (71% elapsed): VAL 1,528.00 | POC 1,551.25 | VAH 1,560.00
- session VWAP 1,546.80 (+1s 1,559.69 / -1s 1,533.92) | prior session VWAP 1,555.84
- prior day: PDH 1,589.40 | PDL 1,514.30 | PDC 1,563.60 (PDH intact, PDL intact)
- floor pivots: S3 1,447.03 | S2 1,480.67 | S1 1,522.13 | P 1,555.77 | R1 1,597.23 | R2 1,630.87 | R3 1,672.33
- 1H ATR(14) 15.19 = 0.98% of spot | ATR vs 30d median x1.01
- distance to POC +5.52 ATR | VAH +2.78 ATR | VAL +11.04 ATR | closes outside value (last 20): 100%
- cross-venue funding: BinPerp +0.00044%/hr, BybitPerp +0.00051%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 2.8 ATR above VAH 1,505.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,505.00 | stop 1,596.99 | T1 1,463.25 | T2 1,379.50
- R:R 0.45 at T1, 1.36 at T2 | risk 91.99
- invalid: 5m close above 1,596.99: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.45R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 2.8 ATR above VAH 1,505.00; long the retest that holds above it
- entry 1,505.00 | stop 1,493.61 | T1 1,589.40 | T2 1,597.23
- R:R 7.41 at T1, 8.10 at T2 | risk 11.39
- invalid: 1H close back inside value (below 1,505.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 7.41R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,546.80 or pivot support near 1,522.13; buy the hold, not the touch
- entry 1,522.13 | stop 1,513.02 | T1 1,552.51 | T2 1,559.69
- R:R 3.33 at T1, 4.12 at T2 | risk 9.11
- invalid: 5m close below 1,513.02: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$9.11-$11.39); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
