# ETH perp (Hyperliquid) - 2026-12-17 12:31 UTC+05:30 (07:01 UTC)
spot 1,404.35 | mark 1,404.40 | oracle 1,405.00 | OI 818,934.00 ETH (+1.758% vs last run, +4.33% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $974.7m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,384.69 / 1,432.19) | 0 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 51% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +4.3% with price +0.9%: new longs | +1 |

## 2) Intraday regime - breakout-attempt, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,404.50 | POC 1,461.25 | VAH 1,497.50 (width 93.00 = 6.62% of spot, 240 bars)
- developing session (29% elapsed): VAL 1,382.00 | POC 1,390.25 | VAH 1,408.50
- session VWAP 1,387.32 (+1s 1,399.44 / -1s 1,375.21) | prior session VWAP 1,352.22
- prior day: PDH 1,414.50 | PDL 1,304.00 | PDC 1,359.90 (PDH intact, PDL intact)
- floor pivots: S3 1,193.93 | S2 1,248.97 | S1 1,304.43 | P 1,359.47 | R1 1,414.93 | R2 1,469.97 | R3 1,525.43
- 1H ATR(14) 14.71 = 1.05% of spot | ATR vs 30d median x0.92
- distance to POC -3.87 ATR | VAH -6.33 ATR | VAL -0.01 ATR | closes outside value (last 20): 95%
- cross-venue funding: BinPerp +0.00110%/hr, BybitPerp +0.00086%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 0.0 ATR below VAL 1,404.50; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,404.50 | stop 1,296.64 | T1 1,461.25 | T2 1,497.50
- R:R 0.53 at T1, 0.86 at T2 | risk 107.86
- invalid: 5m close below 1,296.64: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.53R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 0.0 ATR below VAL 1,404.50; short the retest that fails at it
- entry 1,404.50 | stop 1,415.53 | T1 1,311.50 | T2 1,304.43
- R:R 8.43 at T1, 9.07 at T2 | risk 11.03
- invalid: 1H close back inside value (above 1,404.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 8.43R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,387.32 or pivot support near 1,387.32; buy the hold, not the touch
- entry 1,387.32 | stop 1,378.50 | T1 1,399.44 | T2 1,414.50
- R:R 1.37 at T1, 3.08 at T2 | risk 8.83
- invalid: 5m close below 1,378.50: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.37R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$11.03-$11.03); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
