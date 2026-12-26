# ETH perp (Hyperliquid) - 2026-12-26 23:28 UTC+05:30 (17:58 UTC)
spot 1,576.85 | mark 1,577.00 | oracle 1,577.90 | OI 655,375.64 ETH (-0.014% vs last run, -0.03% 24h)
funding +0.00028%/hr (~+2.42%/yr, 20th pct of last 500h) | 24h notional $315.5m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,567.99 / 1,529.62) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 48% of prior range | 0 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 20th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -0.0%, price +0.4%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,458.00 | POC 1,563.25 | VAH 1,580.50 (width 122.50 = 7.77% of spot, 240 bars)
- developing session (75% elapsed): VAL 1,556.00 | POC 1,559.75 | VAH 1,576.00
- session VWAP 1,569.97 (+1s 1,579.18 / -1s 1,560.75) | prior session VWAP 1,585.50
- prior day: PDH 1,624.60 | PDL 1,555.10 | PDC 1,588.50 (PDH intact, PDL swept)
- floor pivots: S3 1,484.70 | S2 1,519.90 | S1 1,554.20 | P 1,589.40 | R1 1,623.70 | R2 1,658.90 | R3 1,693.20
- 1H ATR(14) 10.77 = 0.68% of spot | ATR vs 30d median x0.79
- distance to POC +1.26 ATR | VAH -0.34 ATR | VAL +11.03 ATR | closes outside value (last 20): 25%
- cross-venue funding: BinPerp +0.00035%/hr, BybitPerp +0.00021%/hr, HlPerp +0.00029%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,580.50; enter on the loss of the edge
- entry 1,580.50 | stop 1,585.89 | T1 1,563.25 | T2 1,458.00
- R:R 3.20 at T1, 22.74 at T2 | risk 5.39
- invalid: 5m close above 1,585.89: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 3.20R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,580.50 while still inside value; buy the confirmation, not the poke
- entry 1,581.58 | stop 1,575.11 | T1 1,623.70 | T2 1,658.90
- R:R 6.52 at T1, 11.96 at T2 | risk 6.46
- invalid: 1H close back below 1,580.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 6.52R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,569.97 or pivot support near 1,569.97; buy the hold, not the touch
- entry 1,569.97 | stop 1,563.50 | T1 1,579.18 | T2 1,591.52
- R:R 1.43 at T1, 3.33 at T2 | risk 6.46
- invalid: 5m close below 1,563.50: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.43R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$5.39-$6.46); funding runs +0.0066%/day ($+0.03/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
