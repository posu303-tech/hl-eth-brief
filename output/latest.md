# ETH perp (Hyperliquid) - 2027-01-01 22:02 UTC+05:30 (16:32 UTC)
spot 1,615.85 | mark 1,615.82 | oracle 1,616.60 | OI 638,019.91 ETH (+1.948% vs last run, +1.36% 24h)
funding +0.00039%/hr (~+3.45%/yr, 22th pct of last 500h) | 24h notional $418.9m

## 1) HTF bias - BULLISH (+3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,600.67 / 1,572.02) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 27% of prior range | -1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 22th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +1.4% with price +1.8%: new longs | +1 |

## 2) Intraday regime - breakout-attempt, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,521.50 | POC 1,576.75 | VAH 1,599.00 (width 77.50 = 4.80% of spot, 240 bars)
- developing session (69% elapsed): VAL 1,588.50 | POC 1,602.25 | VAH 1,613.50
- session VWAP 1,604.98 (+1s 1,614.79 / -1s 1,595.17) | prior session VWAP 1,621.62
- prior day: PDH 1,659.00 | PDL 1,576.50 | PDC 1,598.80 (PDH intact, PDL intact)
- floor pivots: S3 1,481.37 | S2 1,528.93 | S1 1,563.87 | P 1,611.43 | R1 1,646.37 | R2 1,693.93 | R3 1,728.87
- 1H ATR(14) 12.04 = 0.74% of spot | ATR vs 30d median x0.85
- distance to POC +3.25 ATR | VAH +1.40 ATR | VAL +7.84 ATR | closes outside value (last 20): 55%
- cross-venue funding: BinPerp +0.00091%/hr, BybitPerp +0.00054%/hr, HlPerp +0.00039%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 1.4 ATR above VAH 1,599.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,599.00 | stop 1,665.02 | T1 1,576.75 | T2 1,521.50
- R:R 0.34 at T1, 1.17 at T2 | risk 66.02
- invalid: 5m close above 1,665.02: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.34R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 1.4 ATR above VAH 1,599.00; long the retest that holds above it
- entry 1,599.00 | stop 1,589.97 | T1 1,646.37 | T2 1,659.00
- R:R 5.25 at T1, 6.65 at T2 | risk 9.03
- invalid: 1H close back inside value (below 1,599.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 5.25R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,604.98 or pivot support near 1,611.43; buy the hold, not the touch
- entry 1,611.43 | stop 1,604.21 | T1 1,635.51 | T2 1,646.37
- R:R 3.33 at T1, 4.84 at T2 | risk 7.22
- invalid: 5m close below 1,604.21: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.60-0.75x the 1H ATR (~$7.22-$9.03); funding runs +0.0094%/day ($+0.04/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
