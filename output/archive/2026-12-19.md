# ETH perp (Hyperliquid) - 2026-12-19 23:43 UTC+05:30 (18:13 UTC)
spot 1,537.45 | mark 1,537.87 | oracle 1,538.20 | OI 763,684.64 ETH (-2.985% vs last run, +0.54% 24h)
funding +0.00116%/hr (~+10.19%/yr, 57th pct of last 500h) | 24h notional $1,343.1m

## 1) HTF bias - BULLISH (+4 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,508.05 / 1,461.62) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 82% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 57th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +0.5%, price +2.5%: no edge | 0 |

## 2) Intraday regime - trend-up, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,403.50 | POC 1,473.75 | VAH 1,510.50 (width 107.00 = 6.96% of spot, 240 bars)
- developing session (76% elapsed): VAL 1,545.00 | POC 1,565.75 | VAH 1,572.50
- session VWAP 1,556.16 (+1s 1,568.37 / -1s 1,543.95) | prior session VWAP 1,478.78
- prior day: PDH 1,538.20 | PDL 1,414.40 | PDC 1,515.70 (PDH swept, PDL intact)
- floor pivots: S3 1,316.87 | S2 1,365.63 | S1 1,440.67 | P 1,489.43 | R1 1,564.47 | R2 1,613.23 | R3 1,688.27
- 1H ATR(14) 16.96 = 1.10% of spot | ATR vs 30d median x0.83
- distance to POC +3.76 ATR | VAH +1.59 ATR | VAL +7.90 ATR | closes outside value (last 20): 100%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00088%/hr, HlPerp +0.00119%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 1.6 ATR above VAH 1,510.50; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,510.50 | stop 1,546.68 | T1 1,473.75 | T2 1,403.50
- R:R 1.02 at T1, 2.96 at T2 | risk 36.18
- invalid: 5m close above 1,546.68: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 1.02R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 1.6 ATR above VAH 1,510.50; long the retest that holds above it
- entry 1,510.50 | stop 1,497.78 | T1 1,538.20 | T2 1,564.47
- R:R 2.18 at T1, 4.24 at T2 | risk 12.72
- invalid: 1H close back inside value (below 1,510.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 2.18R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,556.16 or pivot support near 1,489.43; buy the hold, not the touch
- entry 1,489.43 | stop 1,479.26 | T1 1,510.50 | T2 1,523.36
- R:R 2.07 at T1, 3.33 at T2 | risk 10.18
- invalid: 5m close below 1,479.26: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.07R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$10.18-$12.72); funding runs +0.0279%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
