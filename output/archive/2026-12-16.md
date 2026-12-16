# ETH perp (Hyperliquid) - 2026-12-16 13:27 UTC+05:30 (07:57 UTC)
spot 1,395.05 | mark 1,395.10 | oracle 1,395.67 | OI 784,937.34 ETH (+2.048% vs last run, 24h n/a until the store has a day)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $720.4m

## 1) HTF bias - BEARISH (-3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,410.07 / 1,450.04) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 43% of prior range | 0 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | n/a (needs a stored baseline) | 0 |

## 2) Intraday regime - breakout-attempt, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,413.50 | POC 1,461.25 | VAH 1,490.00 (width 76.50 = 5.48% of spot, 240 bars)
- developing session (33% elapsed): VAL 1,384.00 | POC 1,398.75 | VAH 1,407.00
- session VWAP 1,396.64 (+1s 1,406.31 / -1s 1,386.97) | prior session VWAP 1,384.00
- prior day: PDH 1,421.70 | PDL 1,349.70 | PDC 1,380.50 (PDH intact, PDL intact)
- floor pivots: S3 1,274.23 | S2 1,311.97 | S1 1,346.23 | P 1,383.97 | R1 1,418.23 | R2 1,455.97 | R3 1,490.23
- 1H ATR(14) 14.89 = 1.07% of spot | ATR vs 30d median x0.95
- distance to POC -4.45 ATR | VAH -6.38 ATR | VAL -1.24 ATR | closes outside value (last 20): 100%
- cross-venue funding: BinPerp +0.00064%/hr, BybitPerp +0.00075%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 1.2 ATR below VAL 1,413.50; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,413.50 | stop 1,342.25 | T1 1,461.25 | T2 1,490.00
- R:R 0.67 at T1, 1.07 at T2 | risk 71.25
- invalid: 5m close below 1,342.25: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.67R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 1.2 ATR below VAL 1,413.50; short the retest that fails at it
- entry 1,413.50 | stop 1,424.67 | T1 1,349.70 | T2 1,337.00
- R:R 5.71 at T1, 6.85 at T2 | risk 11.17
- invalid: 1H close back inside value (above 1,413.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 5.71R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,396.64 or pivot resistance near 1,418.23; sell the rejection, not the touch
- entry 1,418.23 | stop 1,427.17 | T1 1,388.45 | T2 1,349.70
- R:R 3.33 at T1, 7.67 at T2 | risk 8.93
- invalid: 5m close above 1,427.17: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$8.93-$11.17); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
