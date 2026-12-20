# ETH perp (Hyperliquid) - 2026-12-20 11:31 UTC+05:30 (06:01 UTC)
spot 1,547.00 | mark 1,546.50 | oracle 1,547.10 | OI 747,922.13 ETH (-2.554% vs last run, -4.19% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $561.7m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,525.13 / 1,471.95) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 66% of prior range | +1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -4.2%, price -1.3%: no edge | 0 |

## 2) Intraday regime - trend-up, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,379.50 | POC 1,463.25 | VAH 1,505.00 (width 125.50 = 8.11% of spot, 240 bars)
- developing session (25% elapsed): VAL 1,539.00 | POC 1,546.25 | VAH 1,557.50
- session VWAP 1,550.85 (+1s 1,559.02 / -1s 1,542.69) | prior session VWAP 1,555.84
- prior day: PDH 1,589.40 | PDL 1,514.30 | PDC 1,563.60 (PDH intact, PDL intact)
- floor pivots: S3 1,447.03 | S2 1,480.67 | S1 1,522.13 | P 1,555.77 | R1 1,597.23 | R2 1,630.87 | R3 1,672.33
- 1H ATR(14) 13.58 = 0.88% of spot | ATR vs 30d median x0.80
- distance to POC +6.17 ATR | VAH +3.09 ATR | VAL +12.34 ATR | closes outside value (last 20): 100%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00107%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 3.1 ATR above VAH 1,505.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,505.00 | stop 1,596.19 | T1 1,463.25 | T2 1,379.50
- R:R 0.46 at T1, 1.38 at T2 | risk 91.19
- invalid: 5m close above 1,596.19: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.46R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 3.1 ATR above VAH 1,505.00; long the retest that holds above it
- entry 1,505.00 | stop 1,494.82 | T1 1,589.40 | T2 1,597.23
- R:R 8.29 at T1, 9.06 at T2 | risk 10.18
- invalid: 1H close back inside value (below 1,505.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 8.29R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,550.85 or pivot support near 1,522.13; buy the hold, not the touch
- entry 1,522.13 | stop 1,513.99 | T1 1,549.29 | T2 1,559.02
- R:R 3.33 at T1, 4.53 at T2 | risk 8.15
- invalid: 5m close below 1,513.99: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$8.15-$10.18); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
