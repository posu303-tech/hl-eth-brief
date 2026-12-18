# ETH perp (Hyperliquid) - 2026-12-19 03:19 UTC+05:30 (21:49 UTC)
spot 1,501.20 | mark 1,501.02 | oracle 1,501.53 | OI 774,851.81 ETH (+2.010% vs last run, +0.11% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $996.0m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,443.01 / 1,439.55) | +1 |
| 10-session value | price above the value area | +1 |
| Prior day close | closed at 53% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +0.1%, price +0.9%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price ABOVE value

- value area (10 UTC sessions, 70%): VAL 1,396.00 | POC 1,473.75 | VAH 1,495.00 (width 99.00 = 6.59% of spot, 240 bars)
- developing session (91% elapsed): VAL 1,439.00 | POC 1,498.25 | VAH 1,509.00
- session VWAP 1,465.48 (+1s 1,495.09 / -1s 1,435.87) | prior session VWAP 1,445.02
- prior day: PDH 1,508.20 | PDL 1,355.30 | PDC 1,437.10 (PDH swept, PDL intact)
- floor pivots: S3 1,205.97 | S2 1,280.63 | S1 1,358.87 | P 1,433.53 | R1 1,511.77 | R2 1,586.43 | R3 1,664.67
- 1H ATR(14) 19.24 = 1.28% of spot | ATR vs 30d median x1.02
- distance to POC +1.43 ATR | VAH +0.32 ATR | VAL +5.47 ATR | closes outside value (last 20): 30%
- cross-venue funding: BinPerp +0.00102%/hr, BybitPerp +0.00083%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (short back into value)** [SHORT]
- trigger: price is 0.3 ATR above VAH 1,495.00; arm only on a 5m close back below it, which is what confirms the failure
- entry 1,495.00 | stop 1,517.82 | T1 1,473.75 | T2 1,396.00
- R:R 0.93 at T1, 4.34 at T2 | risk 22.82
- invalid: 5m close above 1,517.82: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 0.93R, below the 1.5R floor

**S2 - Acceptance and retest (long VAH)** [LONG]
- trigger: price has been accepted 0.3 ATR above VAH 1,495.00; long the retest that holds above it
- entry 1,495.00 | stop 1,480.57 | T1 1,508.20 | T2 1,586.43
- R:R 0.91 at T1, 6.34 at T2 | risk 14.43
- invalid: 1H close back inside value (below 1,495.00) voids the acceptance
- verdict: STAND ASIDE - T1 pays 0.91R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,465.48 or pivot support near 1,465.48; buy the hold, not the touch
- entry 1,465.48 | stop 1,453.94 | T1 1,473.75 | T2 1,495.00
- R:R 0.72 at T1, 2.56 at T2 | risk 11.54
- invalid: 5m close below 1,453.94: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 0.72R, below the 1.5R floor

## 4) Risk note
Stops sit 0.60-1.19x the 1H ATR (~$11.54-$22.82) (no setup cleared the R:R floor, so these are reference stops); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
