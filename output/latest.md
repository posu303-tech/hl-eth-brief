# ETH perp (Hyperliquid) - 2026-12-18 23:07 UTC+05:30 (17:37 UTC)
spot 1,499.75 | mark 1,500.20 | oracle 1,500.60 | OI 759,582.70 ETH (+3.933% vs last run, -3.13% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,048.2m

## 1) HTF bias - BALANCED (+1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,433.40 / 1,437.16) | 0 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 53% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -3.1%, price +0.6%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,396.00 | POC 1,473.75 | VAH 1,495.00 (width 99.00 = 6.60% of spot, 240 bars)
- developing session (73% elapsed): VAL 1,419.00 | POC 1,425.75 | VAH 1,483.50
- session VWAP 1,458.96 (+1s 1,486.98 / -1s 1,430.94) | prior session VWAP 1,445.02
- prior day: PDH 1,508.20 | PDL 1,355.30 | PDC 1,437.10 (PDH swept, PDL intact)
- floor pivots: S3 1,205.97 | S2 1,280.63 | S1 1,358.87 | P 1,433.53 | R1 1,511.77 | R2 1,586.43 | R3 1,664.67
- 1H ATR(14) 21.12 = 1.41% of spot | ATR vs 30d median x1.16
- distance to POC +1.23 ATR | VAH +0.22 ATR | VAL +4.91 ATR | closes outside value (last 20): 10%
- cross-venue funding: BinPerp +0.00031%/hr, BybitPerp +0.00114%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 0.2 ATR above VAH 1,495.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,495.00 | stop 1,518.76 | T1 1,473.75 | T2 1,396.00
- R:R 0.89 at T1, 4.17 at T2 | risk 23.76
- invalid: 5m close above 1,518.76: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.89R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 0.2 ATR above VAH 1,495.00; long the retest that holds above it
- entry 1,495.00 | stop 1,479.16 | T1 1,508.20 | T2 1,586.43
- R:R 0.83 at T1, 5.77 at T2 | risk 15.84
- invalid: 1H close back inside value (below 1,495.00) voids the acceptance
- verdict: STAND ASIDE - T1 pays 0.83R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,458.96 or pivot support near 1,458.96; buy the hold, not the touch
- entry 1,458.96 | stop 1,446.29 | T1 1,473.75 | T2 1,486.98
- R:R 1.17 at T1, 2.21 at T2 | risk 12.67
- invalid: 5m close below 1,446.29: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.17R, below the 1.5R floor

## 4) Risk note
Stops sit 0.60-1.13x the 1H ATR (~$12.67-$23.76) (no setup cleared the R:R floor, so these are reference stops); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
