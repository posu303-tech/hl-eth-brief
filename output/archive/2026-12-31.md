# ETH perp (Hyperliquid) - 2026-12-31 16:00 UTC+05:30 (10:30 UTC)
spot 1,631.65 | mark 1,631.70 | oracle 1,632.37 | OI 655,134.24 ETH (-3.453% vs last run, -1.09% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $948.8m

## 1) HTF bias - BULLISH (+3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,589.51 / 1,560.18) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 90% of prior range | +1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -1.1%, price +3.7%: no edge | 0 |

## 2) Intraday regime - breakout-attempt, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,517.50 | POC 1,576.75 | VAH 1,595.50 (width 78.00 = 4.78% of spot, 240 bars)
- developing session (44% elapsed): VAL 1,631.50 | POC 1,646.25 | VAH 1,655.00
- session VWAP 1,636.36 (+1s 1,650.61 / -1s 1,622.11) | prior session VWAP 1,570.67
- prior day: PDH 1,602.10 | PDL 1,533.10 | PDC 1,595.50 (PDH swept, PDL intact)
- floor pivots: S3 1,482.70 | S2 1,507.90 | S1 1,551.70 | P 1,576.90 | R1 1,620.70 | R2 1,645.90 | R3 1,689.70
- 1H ATR(14) 15.75 = 0.97% of spot | ATR vs 30d median x1.16
- distance to POC +3.49 ATR | VAH +2.30 ATR | VAL +7.25 ATR | closes outside value (last 20): 50%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 2.3 ATR above VAH 1,595.50; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,595.50 | stop 1,639.52 | T1 1,576.75 | T2 1,517.50
- R:R 0.43 at T1, 1.77 at T2 | risk 44.02
- invalid: 5m close above 1,639.52: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.43R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 2.3 ATR above VAH 1,595.50; long the retest that holds above it
- entry 1,595.50 | stop 1,583.69 | T1 1,602.10 | T2 1,620.70
- R:R 0.56 at T1, 2.13 at T2 | risk 11.81
- invalid: 1H close back inside value (below 1,595.50) voids the acceptance
- verdict: STAND ASIDE - T1 pays 0.56R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,636.36 or pivot support near 1,576.90; buy the hold, not the touch
- entry 1,576.90 | stop 1,567.45 | T1 1,595.50 | T2 1,602.10
- R:R 1.97 at T1, 2.67 at T2 | risk 9.45
- invalid: 5m close below 1,567.45: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.97R)

## 4) Risk note
Stops sit 0.60-0.60x the 1H ATR (~$9.45-$9.45); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
