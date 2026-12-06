# ETH perp (Hyperliquid) - 2026-12-06 09:21 UTC+05:30 (03:51 UTC)
spot 1,393.85 | mark 1,394.20 | oracle 1,394.98 | OI 764,835.71 ETH (+1.864% vs last run, +1.52% 24h)
funding +0.00122%/hr (~+10.71%/yr, 74th pct of last 500h) | 24h notional $1,981.5m

## 1) HTF bias - BALANCED (-1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,424.04 / 1,570.95) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 46% of prior range | 0 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 74th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +1.5% with price +0.3%: new longs | +1 |

## 2) Intraday regime - trend-down, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,467.00 | POC 1,662.25 | VAH 1,762.00 (width 295.00 = 21.16% of spot, 240 bars)
- developing session (16% elapsed): VAL 1,345.00 | POC 1,347.75 | VAH 1,389.50
- session VWAP 1,367.43 (+1s 1,387.11 / -1s 1,347.75) | prior session VWAP 1,348.38
- prior day: PDH 1,431.90 | PDL 1,243.30 | PDC 1,329.20 (PDH intact, PDL intact)
- floor pivots: S3 1,049.10 | S2 1,146.20 | S1 1,237.70 | P 1,334.80 | R1 1,426.30 | R2 1,523.40 | R3 1,614.90
- 1H ATR(14) 35.83 = 2.57% of spot | ATR vs 30d median x0.87
- distance to POC -7.49 ATR | VAH -10.27 ATR | VAL -2.04 ATR | closes outside value (last 20): 100%
- cross-venue funding: BinPerp +0.00013%/hr, BybitPerp -0.00040%/hr, HlPerp +0.00122%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 2.0 ATR below VAL 1,467.00; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,467.00 | stop 1,225.38 | T1 1,662.25 | T2 1,762.00
- R:R 0.81 at T1, 1.22 at T2 | risk 241.62
- invalid: 5m close below 1,225.38: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.81R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 2.0 ATR below VAL 1,467.00; short the retest that fails at it
- entry 1,467.00 | stop 1,493.87 | T1 1,243.30 | T2 1,172.00
- R:R 8.32 at T1, 10.98 at T2 | risk 26.87
- invalid: 1H close back inside value (above 1,467.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 8.32R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,367.43 or pivot support near 1,367.43; buy the hold, not the touch
- entry 1,367.43 | stop 1,345.93 | T1 1,387.11 | T2 1,426.30
- R:R 0.92 at T1, 2.74 at T2 | risk 21.50
- invalid: 5m close below 1,345.93: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 0.92R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$26.87-$26.87); funding runs +0.0293%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
