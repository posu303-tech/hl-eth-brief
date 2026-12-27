# ETH perp (Hyperliquid) - 2026-12-27 14:06 UTC+05:30 (08:36 UTC)
spot 1,596.25 | mark 1,596.30 | oracle 1,597.10 | OI 653,074.05 ETH (-0.532% vs last run, +0.35% 24h)
funding +0.00018%/hr (~+1.54%/yr, 17th pct of last 500h) | 24h notional $226.6m

## 1) HTF bias - BULLISH (+3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,573.04 / 1,536.50) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 64% of prior range | 0 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 17th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI +0.3%, price +1.9%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,476.00 | POC 1,563.25 | VAH 1,581.00 (width 105.00 = 6.58% of spot, 240 bars)
- developing session (36% elapsed): VAL 1,574.00 | POC 1,576.75 | VAH 1,583.50
- session VWAP 1,582.12 (+1s 1,588.83 / -1s 1,575.41) | prior session VWAP 1,571.71
- prior day: PDH 1,593.40 | PDL 1,551.60 | PDC 1,578.50 (PDH swept, PDL intact)
- floor pivots: S3 1,513.80 | S2 1,532.70 | S1 1,555.60 | P 1,574.50 | R1 1,597.40 | R2 1,616.30 | R3 1,639.20
- 1H ATR(14) 8.87 = 0.56% of spot | ATR vs 30d median x0.84
- distance to POC +3.72 ATR | VAH +1.72 ATR | VAL +13.56 ATR | closes outside value (last 20): 15%
- cross-venue funding: BinPerp +0.00009%/hr, BybitPerp +0.00034%/hr, HlPerp +0.00018%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 1.7 ATR above VAH 1,581.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,581.00 | stop 1,600.68 | T1 1,563.25 | T2 1,476.00
- R:R 0.90 at T1, 5.33 at T2 | risk 19.68
- invalid: 5m close above 1,600.68: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.90R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 1.7 ATR above VAH 1,581.00; long the retest that holds above it
- entry 1,581.00 | stop 1,574.35 | T1 1,593.40 | T2 1,597.40
- R:R 1.86 at T1, 2.47 at T2 | risk 6.65
- invalid: 1H close back inside value (below 1,581.00) voids the acceptance
- verdict: valid only if the trigger prints (T1 1.86R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,582.12 or pivot support near 1,582.12; buy the hold, not the touch
- entry 1,582.12 | stop 1,576.80 | T1 1,588.83 | T2 1,593.40
- R:R 1.26 at T1, 2.12 at T2 | risk 5.32
- invalid: 5m close below 1,576.80: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.26R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$6.65-$6.65); funding runs +0.0042%/day ($+0.02/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
