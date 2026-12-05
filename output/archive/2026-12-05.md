# ETH perp (Hyperliquid) - 2026-12-05 12:51 UTC+05:30 (07:21 UTC)
spot 1,410.75 | mark 1,410.80 | oracle 1,411.50 | OI 753,366.07 ETH (-1.922% vs last run, -0.56% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $2,668.6m

## 1) HTF bias - BEARISH (-5 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,527.93 / 1,621.81) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 30% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -0.6%, price -9.5%: no edge | 0 |

## 2) Intraday regime - trend-down, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,553.00 | POC 1,662.25 | VAH 1,709.50 (width 156.50 = 11.09% of spot, 240 bars)
- developing session (31% elapsed): VAL 1,378.00 | POC 1,406.75 | VAH 1,411.50
- session VWAP 1,393.65 (+1s 1,408.24 / -1s 1,379.05) | prior session VWAP 1,485.07
- prior day: PDH 1,627.00 | PDL 1,322.40 | PDC 1,413.70 (PDH intact, PDL intact)
- floor pivots: S3 977.13 | S2 1,149.77 | S1 1,281.73 | P 1,454.37 | R1 1,586.33 | R2 1,758.97 | R3 1,890.93
- 1H ATR(14) 38.43 = 2.72% of spot | ATR vs 30d median x1.35
- distance to POC -6.54 ATR | VAH -7.77 ATR | VAL -3.70 ATR | closes outside value (last 20): 70%
- cross-venue funding: BinPerp -0.00007%/hr, BybitPerp +0.00035%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 3.7 ATR below VAL 1,553.00; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,553.00 | stop 1,303.19 | T1 1,662.25 | T2 1,709.50
- R:R 0.44 at T1, 0.63 at T2 | risk 249.81
- invalid: 5m close below 1,303.19: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.44R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 3.7 ATR below VAL 1,553.00; short the retest that fails at it
- entry 1,553.00 | stop 1,581.82 | T1 1,396.50 | T2 1,322.40
- R:R 5.43 at T1, 8.00 at T2 | risk 28.82
- invalid: 1H close back inside value (above 1,553.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 5.43R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,393.65 or pivot resistance near 1,454.37; sell the rejection, not the touch
- entry 1,454.37 | stop 1,477.42 | T1 1,379.05 | T2 1,322.40
- R:R 3.27 at T1, 5.72 at T2 | risk 23.06
- invalid: 5m close above 1,477.42: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.27R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$23.06-$28.82); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
