# ETH perp (Hyperliquid) - 2026-12-27 21:29 UTC+05:30 (15:59 UTC)
spot 1,598.15 | mark 1,598.10 | oracle 1,598.91 | OI 655,343.37 ETH (+0.347% vs last run, -0.00% 24h)
funding +0.00052%/hr (~+4.54%/yr, 28th pct of last 500h) | 24h notional $293.4m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,577.89 / 1,540.32) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 64% of prior range | 0 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 28th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -0.0%, price +1.5%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,476.00 | POC 1,563.25 | VAH 1,581.00 (width 105.00 = 6.57% of spot, 240 bars)
- developing session (67% elapsed): VAL 1,579.00 | POC 1,592.75 | VAH 1,600.50
- session VWAP 1,586.52 (+1s 1,594.54 / -1s 1,578.50) | prior session VWAP 1,571.71
- prior day: PDH 1,593.40 | PDL 1,551.60 | PDC 1,578.50 (PDH swept, PDL intact)
- floor pivots: S3 1,513.80 | S2 1,532.70 | S1 1,555.60 | P 1,574.50 | R1 1,597.40 | R2 1,616.30 | R3 1,639.20
- 1H ATR(14) 11.22 = 0.70% of spot | ATR vs 30d median x1.13
- distance to POC +3.11 ATR | VAH +1.53 ATR | VAL +10.88 ATR | closes outside value (last 20): 45%
- cross-venue funding: BinPerp +0.00073%/hr, BybitPerp +0.00020%/hr, HlPerp +0.00052%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 1.5 ATR above VAH 1,581.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,581.00 | stop 1,603.76 | T1 1,563.25 | T2 1,476.00
- R:R 0.78 at T1, 4.61 at T2 | risk 22.76
- invalid: 5m close above 1,603.76: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.78R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 1.5 ATR above VAH 1,581.00; long the retest that holds above it
- entry 1,581.00 | stop 1,572.58 | T1 1,593.40 | T2 1,616.30
- R:R 1.47 at T1, 4.19 at T2 | risk 8.42
- invalid: 1H close back inside value (below 1,581.00) voids the acceptance
- verdict: STAND ASIDE - T1 pays 1.47R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,586.52 or pivot support near 1,586.52; buy the hold, not the touch
- entry 1,586.52 | stop 1,579.78 | T1 1,593.40 | T2 1,608.97
- R:R 1.02 at T1, 3.33 at T2 | risk 6.73
- invalid: 5m close below 1,579.78: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.02R, below the 1.5R floor

## 4) Risk note
Stops sit 0.60-2.03x the 1H ATR (~$6.73-$22.76) (no setup cleared the R:R floor, so these are reference stops); funding runs +0.0124%/day ($+0.05/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
