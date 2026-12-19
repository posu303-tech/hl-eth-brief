# ETH perp (Hyperliquid) - 2026-12-19 06:38 UTC+05:30 (01:08 UTC)
spot 1,542.05 | mark 1,542.30 | oracle 1,542.50 | OI 813,111.00 ETH (+4.938% vs last run, +5.05% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,308.5m

## 1) HTF bias - BULLISH (+4 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,455.39 / 1,442.96) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 82% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +5.1% with price +6.5%: new longs | +1 |

## 2) Intraday regime - rotational-balance, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,403.50 | POC 1,473.75 | VAH 1,510.50 (width 107.00 = 6.94% of spot, 240 bars)
- developing session (5% elapsed): VAL 1,538.50 | POC 1,543.25 | VAH 1,565.50
- session VWAP 1,542.93 (+1s 1,551.29 / -1s 1,534.56) | prior session VWAP 1,478.78
- prior day: PDH 1,538.20 | PDL 1,414.40 | PDC 1,515.70 (PDH swept, PDL intact)
- floor pivots: S3 1,316.87 | S2 1,365.63 | S1 1,440.67 | P 1,489.43 | R1 1,564.47 | R2 1,613.23 | R3 1,688.27
- 1H ATR(14) 22.58 = 1.46% of spot | ATR vs 30d median x1.19
- distance to POC +3.02 ATR | VAH +1.40 ATR | VAL +6.14 ATR | closes outside value (last 20): 20%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 1.4 ATR above VAH 1,510.50; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,510.50 | stop 1,553.34 | T1 1,473.75 | T2 1,403.50
- R:R 0.86 at T1, 2.50 at T2 | risk 42.84
- invalid: 5m close above 1,553.34: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.86R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 1.4 ATR above VAH 1,510.50; long the retest that holds above it
- entry 1,510.50 | stop 1,493.57 | T1 1,538.20 | T2 1,564.47
- R:R 1.64 at T1, 3.19 at T2 | risk 16.93
- invalid: 1H close back inside value (below 1,510.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 1.64R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,542.93 or pivot support near 1,489.43; buy the hold, not the touch
- entry 1,489.43 | stop 1,475.89 | T1 1,510.50 | T2 1,534.59
- R:R 1.56 at T1, 3.33 at T2 | risk 13.55
- invalid: 5m close below 1,475.89: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.56R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$13.55-$16.93); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
