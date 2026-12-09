# ETH perp (Hyperliquid) - 2026-12-09 21:50 UTC+05:30 (16:20 UTC)
spot 1,521.05 | mark 1,521.00 | oracle 1,521.99 | OI 743,822.49 ETH (-1.085% vs last run, 24h n/a until the store has a day)
funding -0.00134%/hr (~-11.71%/yr, 7th pct of last 500h) | 24h notional $898.9m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,446.06 / 1,498.32) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 37% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 7th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | n/a (needs a stored baseline) | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,416.50 | POC 1,662.75 | VAH 1,699.50 (width 283.00 = 18.61% of spot, 240 bars)
- developing session (68% elapsed): VAL 1,412.00 | POC 1,434.75 | VAH 1,476.00
- session VWAP 1,459.26 (+1s 1,496.78 / -1s 1,421.74) | prior session VWAP 1,436.33
- prior day: PDH 1,465.90 | PDL 1,406.50 | PDC 1,428.50 (PDH swept, PDL swept)
- floor pivots: S3 1,341.97 | S2 1,374.23 | S1 1,401.37 | P 1,433.63 | R1 1,460.77 | R2 1,493.03 | R3 1,520.17
- 1H ATR(14) 19.38 = 1.27% of spot | ATR vs 30d median x1.22
- distance to POC -7.31 ATR | VAH -9.21 ATR | VAL +5.39 ATR | closes outside value (last 20): 10%
- cross-venue funding: BinPerp +0.00053%/hr, BybitPerp +0.00125%/hr, HlPerp -0.00135%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,416.50; enter on the reclaim
- entry 1,416.50 | stop 1,406.81 | T1 1,662.75 | T2 1,699.50
- R:R 25.41 at T1, 29.20 at T2 | risk 9.69
- invalid: 5m close below 1,406.81: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 25.41R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,699.50 while still inside value; buy the confirmation, not the poke
- entry 1,701.44 | stop 1,689.81 | T1 1,984.44 | T2 1,736.33
- R:R 24.33 at T1, 3.00 at T2 | risk 11.63
- invalid: 1H close back below 1,699.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 24.33R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,459.26 or pivot support near 1,459.26; buy the hold, not the touch
- entry 1,459.26 | stop 1,447.63 | T1 1,496.78 | T2 1,662.75
- R:R 3.23 at T1, 17.50 at T2 | risk 11.63
- invalid: 5m close below 1,447.63: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.23R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$9.69-$11.63); funding runs -0.0321%/day ($-0.13/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
