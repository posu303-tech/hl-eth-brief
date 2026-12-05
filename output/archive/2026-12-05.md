# ETH perp (Hyperliquid) - 2026-12-05 22:29 UTC+05:30 (16:59 UTC)
spot 1,314.35 | mark 1,314.20 | oracle 1,314.40 | OI 790,631.48 ETH (+4.947% vs last run, -3.16% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $3,502.7m

## 1) HTF bias - BEARISH (-5 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,473.05 / 1,598.43) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 30% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -3.2%, price -15.5%: no edge | 0 |

## 2) Intraday regime - trend-down, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,553.00 | POC 1,662.25 | VAH 1,709.50 (width 156.50 = 11.91% of spot, 240 bars)
- developing session (71% elapsed): VAL 1,318.00 | POC 1,406.75 | VAH 1,425.00
- session VWAP 1,354.79 (+1s 1,404.59 / -1s 1,304.99) | prior session VWAP 1,485.07
- prior day: PDH 1,627.00 | PDL 1,322.40 | PDC 1,413.70 (PDH intact, PDL swept)
- floor pivots: S3 977.13 | S2 1,149.77 | S1 1,281.73 | P 1,454.37 | R1 1,586.33 | R2 1,758.97 | R3 1,890.93
- 1H ATR(14) 44.38 = 3.38% of spot | ATR vs 30d median x1.20
- distance to POC -7.84 ATR | VAH -8.90 ATR | VAL -5.38 ATR | closes outside value (last 20): 100%
- cross-venue funding: BinPerp -0.00011%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 5.4 ATR below VAL 1,553.00; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,553.00 | stop 1,292.16 | T1 1,662.25 | T2 1,709.50
- R:R 0.42 at T1, 0.60 at T2 | risk 260.84
- invalid: 5m close below 1,292.16: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.42R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 5.4 ATR below VAL 1,553.00; short the retest that fails at it
- entry 1,553.00 | stop 1,586.29 | T1 1,396.50 | T2 1,322.40
- R:R 4.70 at T1, 6.93 at T2 | risk 33.29
- invalid: 1H close back inside value (above 1,553.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 4.70R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,354.79 or pivot resistance near 1,354.79; sell the rejection, not the touch
- entry 1,354.79 | stop 1,381.42 | T1 1,322.40 | T2 1,281.73
- R:R 1.22 at T1, 2.74 at T2 | risk 26.63
- invalid: 5m close above 1,381.42: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.22R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$33.29-$33.29); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
