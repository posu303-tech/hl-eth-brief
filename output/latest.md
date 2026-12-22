# ETH perp (Hyperliquid) - 2026-12-23 02:51 UTC+05:30 (21:21 UTC)
spot 1,532.15 | mark 1,531.50 | oracle 1,532.10 | OI 723,371.91 ETH (+4.075% vs last run, +1.54% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $719.2m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,490.21 / 1,484.22) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 34% of prior range | -1 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +1.5% with price +4.0%: new longs | +1 |

## 2) Intraday regime - rotational-balance, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,362.50 | POC 1,483.25 | VAH 1,510.50 (width 148.00 = 9.66% of spot, 240 bars)
- developing session (89% elapsed): VAL 1,448.50 | POC 1,465.25 | VAH 1,498.00
- session VWAP 1,484.38 (+1s 1,508.43 / -1s 1,460.33) | prior session VWAP 1,491.09
- prior day: PDH 1,542.10 | PDL 1,458.50 | PDC 1,486.80 (PDH intact, PDL swept)
- floor pivots: S3 1,365.90 | S2 1,412.20 | S1 1,449.50 | P 1,495.80 | R1 1,533.10 | R2 1,579.40 | R3 1,616.70
- 1H ATR(14) 17.74 = 1.16% of spot | ATR vs 30d median x1.16
- distance to POC +2.76 ATR | VAH +1.22 ATR | VAL +9.57 ATR | closes outside value (last 20): 5%
- cross-venue funding: BinPerp +0.00106%/hr, BybitPerp +0.00081%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 1.2 ATR above VAH 1,510.50; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,510.50 | stop 1,550.97 | T1 1,483.25 | T2 1,362.50
- R:R 0.67 at T1, 3.66 at T2 | risk 40.47
- invalid: 5m close above 1,550.97: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.67R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 1.2 ATR above VAH 1,510.50; long the retest that holds above it
- entry 1,510.50 | stop 1,497.20 | T1 1,533.10 | T2 1,542.10
- R:R 1.70 at T1, 2.38 at T2 | risk 13.30
- invalid: 1H close back inside value (below 1,510.50) voids the acceptance
- verdict: valid only if the trigger prints (T1 1.70R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,484.38 or pivot support near 1,495.80; buy the hold, not the touch
- entry 1,495.80 | stop 1,485.16 | T1 1,508.43 | T2 1,531.27
- R:R 1.19 at T1, 3.33 at T2 | risk 10.64
- invalid: 5m close below 1,485.16: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.19R, below the 1.5R floor

## 4) Risk note
Stops sit 0.75-0.75x the 1H ATR (~$13.30-$13.30); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
