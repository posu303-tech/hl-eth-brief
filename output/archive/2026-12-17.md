# ETH perp (Hyperliquid) - 2026-12-18 01:08 UTC+05:30 (19:38 UTC)
spot 1,487.45 | mark 1,487.70 | oracle 1,488.48 | OI 784,129.49 ETH (-3.963% vs last run, -2.57% 24h)
funding +0.00063%/hr (~+5.50%/yr, 39th pct of last 500h) | 24h notional $1,388.3m

## 1) HTF bias - BALANCED (+1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,410.13 / 1,434.00) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 51% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 39th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -2.6%, price +10.5%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,404.50 | POC 1,461.25 | VAH 1,497.50 (width 93.00 = 6.25% of spot, 240 bars)
- developing session (82% elapsed): VAL 1,388.00 | POC 1,390.25 | VAH 1,484.00
- session VWAP 1,440.11 (+1s 1,480.88 / -1s 1,399.35) | prior session VWAP 1,352.22
- prior day: PDH 1,414.50 | PDL 1,304.00 | PDC 1,359.90 (PDH swept, PDL intact)
- floor pivots: S3 1,193.93 | S2 1,248.97 | S1 1,304.43 | P 1,359.47 | R1 1,414.93 | R2 1,469.97 | R3 1,525.43
- 1H ATR(14) 19.22 = 1.29% of spot | ATR vs 30d median x1.16
- distance to POC +1.36 ATR | VAH -0.52 ATR | VAL +4.32 ATR | closes outside value (last 20): 40%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00064%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,497.50; enter on the loss of the edge
- entry 1,497.50 | stop 1,507.11 | T1 1,461.25 | T2 1,404.50
- R:R 3.77 at T1, 9.68 at T2 | risk 9.61
- invalid: 5m close above 1,507.11: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 3.77R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,497.50 while still inside value; buy the confirmation, not the poke
- entry 1,499.42 | stop 1,487.89 | T1 1,525.43 | T2 1,592.42
- R:R 2.26 at T1, 8.07 at T2 | risk 11.53
- invalid: 1H close back below 1,497.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.26R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,440.11 or pivot support near 1,440.11; buy the hold, not the touch
- entry 1,440.11 | stop 1,428.58 | T1 1,461.25 | T2 1,478.55
- R:R 1.83 at T1, 3.33 at T2 | risk 11.53
- invalid: 5m close below 1,428.58: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.83R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$9.61-$11.53); funding runs +0.0151%/day ($+0.06/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
