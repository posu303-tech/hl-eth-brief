# ETH perp (Hyperliquid) - 2026-12-28 02:01 UTC+05:30 (20:31 UTC)
spot 1,608.35 | mark 1,608.30 | oracle 1,608.97 | OI 660,749.52 ETH (+0.825% vs last run, +0.15% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $334.2m

## 1) HTF bias - BALANCED (+1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,582.52 / 1,543.39) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 64% of prior range | 0 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +0.2%, price +2.0%: no edge | 0 |

## 2) Intraday regime - trend-up, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,476.00 | POC 1,563.25 | VAH 1,581.00 (width 105.00 = 6.53% of spot, 240 bars)
- developing session (86% elapsed): VAL 1,574.50 | POC 1,592.75 | VAH 1,602.00
- session VWAP 1,592.50 (+1s 1,603.75 / -1s 1,581.24) | prior session VWAP 1,571.71
- prior day: PDH 1,593.40 | PDL 1,551.60 | PDC 1,578.50 (PDH swept, PDL intact)
- floor pivots: S3 1,513.80 | S2 1,532.70 | S1 1,555.60 | P 1,574.50 | R1 1,597.40 | R2 1,616.30 | R3 1,639.20
- 1H ATR(14) 10.77 = 0.67% of spot | ATR vs 30d median x1.08
- distance to POC +4.19 ATR | VAH +2.54 ATR | VAL +12.29 ATR | closes outside value (last 20): 70%
- cross-venue funding: BinPerp +0.00093%/hr, BybitPerp +0.00077%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 2.5 ATR above VAH 1,581.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,581.00 | stop 1,613.73 | T1 1,563.25 | T2 1,476.00
- R:R 0.54 at T1, 3.21 at T2 | risk 32.73
- invalid: 5m close above 1,613.73: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.54R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 2.5 ATR above VAH 1,581.00; long the retest that holds above it
- entry 1,581.00 | stop 1,572.92 | T1 1,593.40 | T2 1,616.30
- R:R 1.54 at T1, 4.37 at T2 | risk 8.08
- invalid: 1H close back inside value (below 1,581.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 1.54R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,592.50 or pivot support near 1,592.50; buy the hold, not the touch
- entry 1,592.50 | stop 1,586.04 | T1 1,597.40 | T2 1,603.75
- R:R 0.76 at T1, 1.74 at T2 | risk 6.46
- invalid: 5m close below 1,586.04: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 0.76R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$8.08-$8.08); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
