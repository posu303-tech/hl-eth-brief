# ETH perp (Hyperliquid) - 2026-12-03 16:44 UTC+05:30 (11:14 UTC)
spot 1,523.55 | mark 1,523.60 | oracle 1,524.21 | OI 783,279.89 ETH (+19.580% vs last run, +19.58% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,764.8m

## 1) HTF bias - BEARISH (-6 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,645.73 / 1,673.74) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 16% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +19.6% with price -8.9%: new shorts | -1 |

## 2) Intraday regime - rotational-balance, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,633.00 | POC 1,662.25 | VAH 1,711.50 (width 78.50 = 5.15% of spot, 240 bars)
- developing session (47% elapsed): VAL 1,527.00 | POC 1,580.25 | VAH 1,609.00
- session VWAP 1,583.29 (+1s 1,623.09 / -1s 1,543.49) | prior session VWAP 1,671.55
- prior day: PDH 1,698.00 | PDL 1,636.00 | PDC 1,646.20 (PDH intact, PDL swept)
- floor pivots: S3 1,560.13 | S2 1,598.07 | S1 1,622.13 | P 1,660.07 | R1 1,684.13 | R2 1,722.07 | R3 1,746.13
- 1H ATR(14) 23.74 = 1.56% of spot | ATR vs 30d median x1.64
- distance to POC -5.84 ATR | VAH -7.92 ATR | VAL -4.61 ATR | closes outside value (last 20): 30%
- cross-venue funding: BinPerp +0.00006%/hr, BybitPerp +0.00022%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 4.6 ATR below VAL 1,633.00; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,633.00 | stop 1,511.68 | T1 1,662.25 | T2 1,711.50
- R:R 0.24 at T1, 0.65 at T2 | risk 121.32
- invalid: 5m close below 1,511.68: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.24R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 4.6 ATR below VAL 1,633.00; short the retest that fails at it
- entry 1,633.00 | stop 1,650.81 | T1 1,622.13 | T2 1,598.07
- R:R 0.61 at T1, 1.96 at T2 | risk 17.81
- invalid: 1H close back inside value (above 1,633.00) voids the acceptance
- verdict: STAND ASIDE - T1 pays 0.61R, below the 1.5R floor

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,583.29 or pivot resistance near 1,583.29; sell the rejection, not the touch
- entry 1,583.29 | stop 1,597.54 | T1 1,543.49 | T2 1,540.55
- R:R 2.79 at T1, 3.00 at T2 | risk 14.25
- invalid: 5m close above 1,597.54: the confluence level is lost
- verdict: valid only if the trigger prints (T1 2.79R)

## 4) Risk note
Stops sit 0.60-0.60x the 1H ATR (~$14.25-$14.25); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
