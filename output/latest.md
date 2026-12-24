# ETH perp (Hyperliquid) - 2026-12-24 16:49 UTC+05:30 (11:19 UTC)
spot 1,564.05 | mark 1,563.90 | oracle 1,564.33 | OI 671,884.48 ETH (+1.172% vs last run, +0.36% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $641.0m

## 1) HTF bias - BALANCED (+1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,522.70 / 1,498.33) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 64% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +0.4%, price +3.1%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,420.00 | POC 1,487.25 | VAH 1,574.00 (width 154.00 = 9.85% of spot, 240 bars)
- developing session (47% elapsed): VAL 1,522.00 | POC 1,531.25 | VAH 1,562.00
- session VWAP 1,546.56 (+1s 1,562.23 / -1s 1,530.90) | prior session VWAP 1,517.28
- prior day: PDH 1,549.20 | PDL 1,482.40 | PDC 1,525.40 (PDH swept, PDL intact)
- floor pivots: S3 1,422.00 | S2 1,452.20 | S1 1,488.80 | P 1,519.00 | R1 1,555.60 | R2 1,585.80 | R3 1,622.40
- 1H ATR(14) 13.45 = 0.86% of spot | ATR vs 30d median x0.90
- distance to POC +5.71 ATR | VAH -0.74 ATR | VAL +10.71 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,574.00; enter on the loss of the edge
- entry 1,574.00 | stop 1,580.72 | T1 1,487.25 | T2 1,420.00
- R:R 12.90 at T1, 22.90 at T2 | risk 6.72
- invalid: 5m close above 1,580.72: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 12.90R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,574.00 while still inside value; buy the confirmation, not the poke
- entry 1,575.34 | stop 1,567.28 | T1 1,585.80 | T2 1,622.40
- R:R 1.30 at T1, 5.83 at T2 | risk 8.07
- invalid: 1H close back below 1,574.00: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 1.30R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,546.56 or pivot support near 1,546.56; buy the hold, not the touch
- entry 1,546.56 | stop 1,538.49 | T1 1,555.60 | T2 1,562.23
- R:R 1.12 at T1, 1.94 at T2 | risk 8.07
- invalid: 5m close below 1,538.49: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.12R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.50x the 1H ATR (~$6.72-$6.72); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
