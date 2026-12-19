# ETH perp (Hyperliquid) - 2026-12-20 03:28 UTC+05:30 (21:58 UTC)
spot 1,561.25 | mark 1,561.12 | oracle 1,561.45 | OI 767,631.26 ETH (+0.517% vs last run, -0.93% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,177.5m

## 1) HTF bias - BALANCED (+1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,512.30 / 1,464.10) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 82% of prior range | +1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -0.9%, price +2.2%: no edge | 0 |

## 2) Intraday regime - trend-up, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,403.50 | POC 1,473.75 | VAH 1,510.50 (width 107.00 = 6.85% of spot, 240 bars)
- developing session (92% elapsed): VAL 1,544.00 | POC 1,565.75 | VAH 1,570.50
- session VWAP 1,555.66 (+1s 1,567.75 / -1s 1,543.58) | prior session VWAP 1,478.78
- prior day: PDH 1,538.20 | PDL 1,414.40 | PDC 1,515.70 (PDH swept, PDL intact)
- floor pivots: S3 1,316.87 | S2 1,365.63 | S1 1,440.67 | P 1,489.43 | R1 1,564.47 | R2 1,613.23 | R3 1,688.27
- 1H ATR(14) 15.68 = 1.00% of spot | ATR vs 30d median x0.77
- distance to POC +5.58 ATR | VAH +3.24 ATR | VAL +10.06 ATR | closes outside value (last 20): 100%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00062%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 3.2 ATR above VAH 1,510.50; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,510.50 | stop 1,569.09 | T1 1,473.75 | T2 1,403.50
- R:R 0.63 at T1, 1.83 at T2 | risk 58.59
- invalid: 5m close above 1,569.09: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.63R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 3.2 ATR above VAH 1,510.50; long the retest that holds above it
- entry 1,510.50 | stop 1,498.74 | T1 1,538.20 | T2 1,564.47
- R:R 2.36 at T1, 4.59 at T2 | risk 11.76
- invalid: 1H close back inside value (below 1,510.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 2.36R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,555.66 or pivot support near 1,555.66; buy the hold, not the touch
- entry 1,555.66 | stop 1,546.25 | T1 1,564.47 | T2 1,587.02
- R:R 0.94 at T1, 3.33 at T2 | risk 9.41
- invalid: 5m close below 1,546.25: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 0.94R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$11.76-$11.76); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
