# ETH perp (Hyperliquid) - 2026-12-19 19:29 UTC+05:30 (13:59 UTC)
spot 1,563.05 | mark 1,563.00 | oracle 1,563.40 | OI 787,183.09 ETH (+0.840% vs last run, +7.71% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,626.4m

## 1) HTF bias - BULLISH (+4 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,497.03 / 1,456.68) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 82% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +7.7% with price +9.6%: new longs | +1 |

## 2) Intraday regime - trend-up, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,403.50 | POC 1,473.75 | VAH 1,510.50 (width 107.00 = 6.85% of spot, 240 bars)
- developing session (58% elapsed): VAL 1,546.50 | POC 1,565.75 | VAH 1,573.00
- session VWAP 1,557.29 (+1s 1,569.42 / -1s 1,545.15) | prior session VWAP 1,478.78
- prior day: PDH 1,538.20 | PDL 1,414.40 | PDC 1,515.70 (PDH swept, PDL intact)
- floor pivots: S3 1,316.87 | S2 1,365.63 | S1 1,440.67 | P 1,489.43 | R1 1,564.47 | R2 1,613.23 | R3 1,688.27
- 1H ATR(14) 18.31 = 1.17% of spot | ATR vs 30d median x0.90
- distance to POC +4.88 ATR | VAH +2.87 ATR | VAL +8.71 ATR | closes outside value (last 20): 80%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00076%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 2.9 ATR above VAH 1,510.50; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,510.50 | stop 1,572.21 | T1 1,473.75 | T2 1,403.50
- R:R 0.60 at T1, 1.73 at T2 | risk 61.71
- invalid: 5m close above 1,572.21: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.60R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 2.9 ATR above VAH 1,510.50; long the retest that holds above it
- entry 1,510.50 | stop 1,496.77 | T1 1,538.20 | T2 1,564.47
- R:R 2.02 at T1, 3.93 at T2 | risk 13.73
- invalid: 1H close back inside value (below 1,510.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 2.02R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,557.29 or pivot support near 1,557.29; buy the hold, not the touch
- entry 1,557.29 | stop 1,546.30 | T1 1,569.42 | T2 1,593.91
- R:R 1.10 at T1, 3.33 at T2 | risk 10.99
- invalid: 5m close below 1,546.30: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.10R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$13.73-$13.73); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
