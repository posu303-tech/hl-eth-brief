# ETH perp (Hyperliquid) - 2026-12-05 05:15 UTC+05:30 (23:45 UTC)
spot 1,426.15 | mark 1,425.90 | oracle 1,426.11 | OI 768,131.32 ETH (-5.917% vs last run, 24h n/a until the store has a day)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $2,166.0m

## 1) HTF bias - BEARISH (-3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,578.26 / 1,640.75) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 70% of prior range | +1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | n/a (needs a stored baseline) | 0 |

## 2) Intraday regime - trend-down, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,604.50 | POC 1,662.25 | VAH 1,712.50 (width 108.00 = 7.57% of spot, 240 bars)
- developing session (99% elapsed): VAL 1,417.50 | POC 1,548.75 | VAH 1,622.00
- session VWAP 1,489.95 (+1s 1,571.24 / -1s 1,408.66) | prior session VWAP 1,576.50
- prior day: PDH 1,670.70 | PDL 1,480.20 | PDC 1,614.10 (PDH intact, PDL swept)
- floor pivots: S3 1,315.47 | S2 1,397.83 | S1 1,505.97 | P 1,588.33 | R1 1,696.47 | R2 1,778.83 | R3 1,886.97
- 1H ATR(14) 38.70 = 2.71% of spot | ATR vs 30d median x1.38
- distance to POC -6.10 ATR | VAH -7.40 ATR | VAL -4.61 ATR | closes outside value (last 20): 100%
- cross-venue funding: BinPerp +0.00101%/hr, BybitPerp +0.00120%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 4.6 ATR below VAL 1,604.50; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,604.50 | stop 1,406.80 | T1 1,662.25 | T2 1,712.50
- R:R 0.29 at T1, 0.55 at T2 | risk 197.70
- invalid: 5m close below 1,406.80: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.29R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 4.6 ATR below VAL 1,604.50; short the retest that fails at it
- entry 1,604.50 | stop 1,633.52 | T1 1,505.97 | T2 1,480.20
- R:R 3.40 at T1, 4.28 at T2 | risk 29.02
- invalid: 1H close back inside value (above 1,604.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 3.40R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,489.95 or pivot resistance near 1,489.95; sell the rejection, not the touch
- entry 1,489.95 | stop 1,513.17 | T1 1,412.56 | T2 1,420.30
- R:R 3.33 at T1, 3.00 at T2 | risk 23.22
- invalid: 5m close above 1,513.17: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$23.22-$29.02); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
