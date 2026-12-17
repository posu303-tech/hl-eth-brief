# ETH perp (Hyperliquid) - 2026-12-17 06:21 UTC+05:30 (00:51 UTC)
spot 1,368.65 | mark 1,368.70 | oracle 1,369.30 | OI 804,784.76 ETH (+2.529% vs last run, 24h n/a until the store has a day)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $814.5m

## 1) HTF bias - BEARISH (-4 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,381.54 / 1,434.97) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 51% of prior range | 0 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | n/a (needs a stored baseline) | 0 |

## 2) Intraday regime - trend-down, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,404.50 | POC 1,461.25 | VAH 1,497.50 (width 93.00 = 6.80% of spot, 240 bars)
- developing session (4% elapsed): VAL 1,363.00 | POC 1,370.75 | VAH 1,377.00
- session VWAP 1,367.40 (+1s 1,373.15 / -1s 1,361.64) | prior session VWAP 1,352.22
- prior day: PDH 1,414.50 | PDL 1,304.00 | PDC 1,359.90 (PDH intact, PDL intact)
- floor pivots: S3 1,193.93 | S2 1,248.97 | S1 1,304.43 | P 1,359.47 | R1 1,414.93 | R2 1,469.97 | R3 1,525.43
- 1H ATR(14) 16.01 = 1.17% of spot | ATR vs 30d median x1.00
- distance to POC -5.78 ATR | VAH -8.05 ATR | VAL -2.24 ATR | closes outside value (last 20): 90%
- cross-venue funding: BinPerp +0.00056%/hr, BybitPerp -0.00029%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 2.2 ATR below VAL 1,404.50; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,404.50 | stop 1,296.00 | T1 1,461.25 | T2 1,497.50
- R:R 0.52 at T1, 0.86 at T2 | risk 108.50
- invalid: 5m close below 1,296.00: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.52R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 2.2 ATR below VAL 1,404.50; short the retest that fails at it
- entry 1,404.50 | stop 1,416.51 | T1 1,311.50 | T2 1,304.43
- R:R 7.75 at T1, 8.33 at T2 | risk 12.01
- invalid: 1H close back inside value (above 1,404.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 7.75R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,367.40 or pivot resistance near 1,414.93; sell the rejection, not the touch
- entry 1,414.93 | stop 1,424.54 | T1 1,404.50 | T2 1,382.92
- R:R 1.09 at T1, 3.33 at T2 | risk 9.61
- invalid: 5m close above 1,424.54: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.09R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$12.01-$12.01); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
