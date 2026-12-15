# ETH perp (Hyperliquid) - 2026-12-15 22:08 UTC+05:30 (16:38 UTC)
spot 1,381.55 | mark 1,381.70 | oracle 1,382.20 | OI 769,181.92 ETH (+1.303% vs last run, 24h n/a until the store has a day)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,153.0m

## 1) HTF bias - BEARISH (-5 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,420.47 / 1,458.60) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 15% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | n/a (needs a stored baseline) | 0 |

## 2) Intraday regime - trend-down, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,389.00 | POC 1,461.25 | VAH 1,490.50 (width 101.50 = 7.35% of spot, 240 bars)
- developing session (69% elapsed): VAL 1,361.50 | POC 1,369.75 | VAH 1,393.50
- session VWAP 1,377.86 (+1s 1,391.67 / -1s 1,364.05) | prior session VWAP 1,435.01
- prior day: PDH 1,489.80 | PDL 1,365.00 | PDC 1,383.70 (PDH intact, PDL swept)
- floor pivots: S3 1,211.07 | S2 1,288.03 | S1 1,335.87 | P 1,412.83 | R1 1,460.67 | R2 1,537.63 | R3 1,585.47
- 1H ATR(14) 16.01 = 1.16% of spot | ATR vs 30d median x1.04
- distance to POC -4.98 ATR | VAH -6.80 ATR | VAL -0.47 ATR | closes outside value (last 20): 70%
- cross-venue funding: BinPerp -0.00001%/hr, BybitPerp +0.00088%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 0.5 ATR below VAL 1,389.00; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,389.00 | stop 1,356.99 | T1 1,461.25 | T2 1,490.50
- R:R 2.26 at T1, 3.17 at T2 | risk 32.01
- invalid: 5m close below 1,356.99: the sweep was acceptance
- verdict: valid only if the trigger prints (T1 2.26R)

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 0.5 ATR below VAL 1,389.00; short the retest that fails at it
- entry 1,389.00 | stop 1,401.01 | T1 1,365.00 | T2 1,335.87
- R:R 2.00 at T1, 4.42 at T2 | risk 12.01
- invalid: 1H close back inside value (above 1,389.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 2.00R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,377.86 or pivot resistance near 1,412.83; sell the rejection, not the touch
- entry 1,412.83 | stop 1,422.44 | T1 1,389.00 | T2 1,380.81
- R:R 2.48 at T1, 3.33 at T2 | risk 9.61
- invalid: 5m close above 1,422.44: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.48R)

## 4) Risk note
Stops sit 0.60-2.00x the 1H ATR (~$9.61-$32.01); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
