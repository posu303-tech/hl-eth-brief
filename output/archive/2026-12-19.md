# ETH perp (Hyperliquid) - 2026-12-19 13:12 UTC+05:30 (07:42 UTC)
spot 1,569.75 | mark 1,569.60 | oracle 1,569.77 | OI 780,628.97 ETH (-3.995% vs last run, +4.35% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,619.5m

## 1) HTF bias - BULLISH (+4 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,477.89 / 1,449.81) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 82% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +4.3% with price +9.8%: new longs | +1 |

## 2) Intraday regime - breakout-attempt, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,403.50 | POC 1,473.75 | VAH 1,510.50 (width 107.00 = 6.82% of spot, 240 bars)
- developing session (32% elapsed): VAL 1,545.50 | POC 1,565.75 | VAH 1,570.50
- session VWAP 1,554.33 (+1s 1,565.50 / -1s 1,543.16) | prior session VWAP 1,478.78
- prior day: PDH 1,538.20 | PDL 1,414.40 | PDC 1,515.70 (PDH swept, PDL intact)
- floor pivots: S3 1,316.87 | S2 1,365.63 | S1 1,440.67 | P 1,489.43 | R1 1,564.47 | R2 1,613.23 | R3 1,688.27
- 1H ATR(14) 20.73 = 1.32% of spot | ATR vs 30d median x1.04
- distance to POC +4.63 ATR | VAH +2.86 ATR | VAL +8.02 ATR | closes outside value (last 20): 50%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 2.9 ATR above VAH 1,510.50; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,510.50 | stop 1,580.11 | T1 1,473.75 | T2 1,403.50
- R:R 0.53 at T1, 1.54 at T2 | risk 69.61
- invalid: 5m close above 1,580.11: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.53R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 2.9 ATR above VAH 1,510.50; long the retest that holds above it
- entry 1,510.50 | stop 1,494.95 | T1 1,538.20 | T2 1,564.47
- R:R 1.78 at T1, 3.47 at T2 | risk 15.55
- invalid: 1H close back inside value (below 1,510.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 1.78R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,554.33 or pivot support near 1,554.33; buy the hold, not the touch
- entry 1,554.33 | stop 1,541.89 | T1 1,564.47 | T2 1,595.79
- R:R 0.81 at T1, 3.33 at T2 | risk 12.44
- invalid: 5m close below 1,541.89: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 0.81R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$15.55-$15.55); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
