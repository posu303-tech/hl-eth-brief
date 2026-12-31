# ETH perp (Hyperliquid) - 2026-12-31 07:53 UTC+05:30 (02:23 UTC)
spot 1,645.25 | mark 1,645.30 | oracle 1,645.80 | OI 678,563.70 ETH (+2.078% vs last run, +2.49% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $944.2m

## 1) HTF bias - BULLISH (+3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,569.06 / 1,553.19) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 90% of prior range | +1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +2.5% with price +6.3%: new longs | +1 |

## 2) Intraday regime - rotational-balance, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,517.50 | POC 1,576.75 | VAH 1,595.50 (width 78.00 = 4.74% of spot, 240 bars)
- developing session (10% elapsed): VAL 1,624.00 | POC 1,646.25 | VAH 1,657.00
- session VWAP 1,632.83 (+1s 1,649.10 / -1s 1,616.56) | prior session VWAP 1,570.67
- prior day: PDH 1,602.10 | PDL 1,533.10 | PDC 1,595.50 (PDH swept, PDL intact)
- floor pivots: S3 1,482.70 | S2 1,507.90 | S1 1,551.70 | P 1,576.90 | R1 1,620.70 | R2 1,645.90 | R3 1,689.70
- 1H ATR(14) 18.36 = 1.12% of spot | ATR vs 30d median x1.45
- distance to POC +3.73 ATR | VAH +2.71 ATR | VAL +6.96 ATR | closes outside value (last 20): 10%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 2.7 ATR above VAH 1,595.50; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,595.50 | stop 1,654.43 | T1 1,576.75 | T2 1,517.50
- R:R 0.32 at T1, 1.32 at T2 | risk 58.93
- invalid: 5m close above 1,654.43: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.32R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 2.7 ATR above VAH 1,595.50; long the retest that holds above it
- entry 1,595.50 | stop 1,581.73 | T1 1,620.70 | T2 1,645.90
- R:R 1.83 at T1, 3.66 at T2 | risk 13.77
- invalid: 1H close back inside value (below 1,595.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 1.83R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,632.83 or pivot support near 1,632.83; buy the hold, not the touch
- entry 1,632.83 | stop 1,621.81 | T1 1,649.10 | T2 1,669.55
- R:R 1.48 at T1, 3.33 at T2 | risk 11.02
- invalid: 5m close below 1,621.81: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.48R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$13.77-$13.77); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
