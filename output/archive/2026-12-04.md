# ETH perp (Hyperliquid) - 2026-12-04 22:21 UTC+05:30 (16:51 UTC)
spot 1,557.15 | mark 1,557.10 | oracle 1,557.40 | OI 816,444.02 ETH (+7.768% vs last run, +4.23% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,421.9m

## 1) HTF bias - BEARISH (-4 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,597.81 / 1,649.49) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 70% of prior range | +1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +4.2% with price -3.6%: new shorts | -1 |

## 2) Intraday regime - trend-down, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,604.50 | POC 1,662.25 | VAH 1,712.50 (width 108.00 = 6.94% of spot, 240 bars)
- developing session (70% elapsed): VAL 1,544.00 | POC 1,555.75 | VAH 1,587.50
- session VWAP 1,573.38 (+1s 1,593.55 / -1s 1,553.20) | prior session VWAP 1,576.50
- prior day: PDH 1,670.70 | PDL 1,480.20 | PDC 1,614.10 (PDH intact, PDL intact)
- floor pivots: S3 1,315.47 | S2 1,397.83 | S1 1,505.97 | P 1,588.33 | R1 1,696.47 | R2 1,778.83 | R3 1,886.97
- 1H ATR(14) 27.68 = 1.78% of spot | ATR vs 30d median x0.99
- distance to POC -3.80 ATR | VAH -5.61 ATR | VAL -1.71 ATR | closes outside value (last 20): 75%
- cross-venue funding: BinPerp +0.00089%/hr, BybitPerp +0.00015%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 1.7 ATR below VAL 1,604.50; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,604.50 | stop 1,466.36 | T1 1,662.25 | T2 1,712.50
- R:R 0.42 at T1, 0.78 at T2 | risk 138.14
- invalid: 5m close below 1,466.36: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.42R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 1.7 ATR below VAL 1,604.50; short the retest that fails at it
- entry 1,604.50 | stop 1,625.26 | T1 1,505.97 | T2 1,480.20
- R:R 4.75 at T1, 5.99 at T2 | risk 20.76
- invalid: 1H close back inside value (above 1,604.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 4.75R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,573.38 or pivot resistance near 1,573.38; sell the rejection, not the touch
- entry 1,573.38 | stop 1,589.98 | T1 1,553.20 | T2 1,518.02
- R:R 1.22 at T1, 3.33 at T2 | risk 16.61
- invalid: 5m close above 1,589.98: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.22R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$20.76-$20.76); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
