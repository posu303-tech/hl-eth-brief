# ETH perp (Hyperliquid) - 2026-12-23 22:39 UTC+05:30 (17:09 UTC)
spot 1,505.35 | mark 1,505.30 | oracle 1,506.00 | OI 657,456.33 ETH (-1.797% vs last run, -5.41% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $1,166.7m

## 1) HTF bias - BALANCED (-1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,506.39 / 1,491.03) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 72% of prior range | +1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -5.4%, price +2.6%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,415.00 | POC 1,483.25 | VAH 1,574.00 (width 159.00 = 10.56% of spot, 240 bars)
- developing session (71% elapsed): VAL 1,500.50 | POC 1,526.75 | VAH 1,531.00
- session VWAP 1,515.41 (+1s 1,529.50 / -1s 1,501.32) | prior session VWAP 1,510.65
- prior day: PDH 1,584.60 | PDL 1,446.40 | PDC 1,546.20 (PDH intact, PDL intact)
- floor pivots: S3 1,328.67 | S2 1,387.53 | S1 1,466.87 | P 1,525.73 | R1 1,605.07 | R2 1,663.93 | R3 1,743.27
- 1H ATR(14) 16.25 = 1.08% of spot | ATR vs 30d median x0.99
- distance to POC +1.36 ATR | VAH -4.22 ATR | VAL +5.56 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00087%/hr, BybitPerp +0.00037%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,574.00; enter on the loss of the edge
- entry 1,574.00 | stop 1,582.13 | T1 1,483.25 | T2 1,415.00
- R:R 11.17 at T1, 19.56 at T2 | risk 8.13
- invalid: 5m close above 1,582.13: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 11.17R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,574.00 while still inside value; buy the confirmation, not the poke
- entry 1,575.63 | stop 1,565.87 | T1 1,584.60 | T2 1,605.07
- R:R 0.92 at T1, 3.02 at T2 | risk 9.75
- invalid: 1H close back below 1,574.00: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 0.92R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,515.41 or pivot support near 1,466.87; buy the hold, not the touch
- entry 1,466.87 | stop 1,457.11 | T1 1,483.25 | T2 1,499.37
- R:R 1.68 at T1, 3.33 at T2 | risk 9.75
- invalid: 5m close below 1,457.11: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.68R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$8.13-$9.75); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
