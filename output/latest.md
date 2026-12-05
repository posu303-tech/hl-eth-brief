# ETH perp (Hyperliquid) - 2026-12-06 04:31 UTC+05:30 (23:01 UTC)
spot 1,315.15 | mark 1,316.20 | oracle 1,317.10 | OI 750,839.43 ETH (-5.033% vs last run, -2.25% 24h)
funding -0.00233%/hr (~-20.43%/yr, 3th pct of last 500h) | 24h notional $2,949.5m

## 1) HTF bias - BEARISH (-3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,437.47 / 1,580.12) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 30% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 3th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -2.3%, price -6.6%: no edge | 0 |

## 2) Intraday regime - trend-down, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,553.00 | POC 1,662.25 | VAH 1,709.50 (width 156.50 = 11.90% of spot, 240 bars)
- developing session (96% elapsed): VAL 1,316.50 | POC 1,406.75 | VAH 1,419.50
- session VWAP 1,351.17 (+1s 1,398.14 / -1s 1,304.19) | prior session VWAP 1,485.07
- prior day: PDH 1,627.00 | PDL 1,322.40 | PDC 1,413.70 (PDH intact, PDL swept)
- floor pivots: S3 977.13 | S2 1,149.77 | S1 1,281.73 | P 1,454.37 | R1 1,586.33 | R2 1,758.97 | R3 1,890.93
- 1H ATR(14) 40.90 = 3.11% of spot | ATR vs 30d median x0.99
- distance to POC -8.49 ATR | VAH -9.64 ATR | VAL -5.82 ATR | closes outside value (last 20): 100%
- cross-venue funding: BinPerp +0.00039%/hr, BybitPerp +0.00018%/hr, HlPerp -0.00141%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 5.8 ATR below VAL 1,553.00; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,553.00 | stop 1,294.70 | T1 1,662.25 | T2 1,709.50
- R:R 0.42 at T1, 0.61 at T2 | risk 258.30
- invalid: 5m close below 1,294.70: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.42R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 5.8 ATR below VAL 1,553.00; short the retest that fails at it
- entry 1,553.00 | stop 1,583.68 | T1 1,396.50 | T2 1,322.40
- R:R 5.10 at T1, 7.52 at T2 | risk 30.68
- invalid: 1H close back inside value (above 1,553.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 5.10R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,351.17 or pivot resistance near 1,351.17; sell the rejection, not the touch
- entry 1,351.17 | stop 1,375.71 | T1 1,322.40 | T2 1,304.19
- R:R 1.17 at T1, 1.91 at T2 | risk 24.54
- invalid: 5m close above 1,375.71: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.17R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$30.68-$30.68); funding runs -0.0560%/day ($-0.23/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
