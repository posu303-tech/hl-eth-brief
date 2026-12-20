# ETH perp (Hyperliquid) - 2026-12-21 02:54 UTC+05:30 (21:24 UTC)
spot 1,548.85 | mark 1,548.90 | oracle 1,549.63 | OI 741,062.96 ETH (-0.447% vs last run, -3.46% 24h)
funding +0.00095%/hr (~+8.33%/yr, 52th pct of last 500h) | 24h notional $481.9m

## 1) HTF bias - BULLISH (+3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,535.20 / 1,482.48) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 66% of prior range | +1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 52th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -3.5%, price -0.5%: no edge | 0 |

## 2) Intraday regime - breakout-attempt, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,379.50 | POC 1,463.25 | VAH 1,505.00 (width 125.50 = 8.10% of spot, 240 bars)
- developing session (89% elapsed): VAL 1,530.00 | POC 1,551.25 | VAH 1,560.00
- session VWAP 1,547.16 (+1s 1,559.46 / -1s 1,534.86) | prior session VWAP 1,555.84
- prior day: PDH 1,589.40 | PDL 1,514.30 | PDC 1,563.60 (PDH intact, PDL intact)
- floor pivots: S3 1,447.03 | S2 1,480.67 | S1 1,522.13 | P 1,555.77 | R1 1,597.23 | R2 1,630.87 | R3 1,672.33
- 1H ATR(14) 14.26 = 0.92% of spot | ATR vs 30d median x0.98
- distance to POC +6.00 ATR | VAH +3.07 ATR | VAL +11.87 ATR | closes outside value (last 20): 100%
- cross-venue funding: BinPerp +0.00016%/hr, BybitPerp +0.00044%/hr, HlPerp +0.00095%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 3.1 ATR above VAH 1,505.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,505.00 | stop 1,596.53 | T1 1,463.25 | T2 1,379.50
- R:R 0.46 at T1, 1.37 at T2 | risk 91.53
- invalid: 5m close above 1,596.53: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.46R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 3.1 ATR above VAH 1,505.00; long the retest that holds above it
- entry 1,505.00 | stop 1,494.30 | T1 1,589.40 | T2 1,597.23
- R:R 7.89 at T1, 8.62 at T2 | risk 10.70
- invalid: 1H close back inside value (below 1,505.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 7.89R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,547.16 or pivot support near 1,522.13; buy the hold, not the touch
- entry 1,522.13 | stop 1,513.57 | T1 1,550.66 | T2 1,559.46
- R:R 3.33 at T1, 4.36 at T2 | risk 8.56
- invalid: 5m close below 1,513.57: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$8.56-$10.70); funding runs +0.0228%/day ($+0.10/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
