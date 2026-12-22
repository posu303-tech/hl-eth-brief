# ETH perp (Hyperliquid) - 2026-12-22 12:57 UTC+05:30 (07:27 UTC)
spot 1,451.75 | mark 1,451.70 | oracle 1,452.46 | OI 704,582.37 ETH (-1.099% vs last run, -3.33% 24h)
funding +0.00104%/hr (~+9.14%/yr, 52th pct of last 500h) | 24h notional $684.3m

## 1) HTF bias - BALANCED (-1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,501.47 / 1,485.75) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 34% of prior range | -1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 52th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -3.3%, price -4.5%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,362.50 | POC 1,483.25 | VAH 1,510.50 (width 148.00 = 10.19% of spot, 240 bars)
- developing session (31% elapsed): VAL 1,464.50 | POC 1,487.25 | VAH 1,514.00
- session VWAP 1,479.05 (+1s 1,497.77 / -1s 1,460.33) | prior session VWAP 1,491.09
- prior day: PDH 1,542.10 | PDL 1,458.50 | PDC 1,486.80 (PDH intact, PDL swept)
- floor pivots: S3 1,365.90 | S2 1,412.20 | S1 1,449.50 | P 1,495.80 | R1 1,533.10 | R2 1,579.40 | R3 1,616.70
- 1H ATR(14) 16.05 = 1.11% of spot | ATR vs 30d median x1.06
- distance to POC -1.96 ATR | VAH -3.66 ATR | VAL +5.56 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00103%/hr, BybitPerp -0.00003%/hr, HlPerp +0.00104%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,362.50; enter on the reclaim
- entry 1,362.50 | stop 1,354.47 | T1 1,483.25 | T2 1,510.50
- R:R 15.05 at T1, 18.44 at T2 | risk 8.03
- invalid: 5m close below 1,354.47: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 15.05R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,510.50 while still inside value; buy the confirmation, not the poke
- entry 1,512.11 | stop 1,502.47 | T1 1,533.10 | T2 1,542.10
- R:R 2.18 at T1, 3.11 at T2 | risk 9.63
- invalid: 1H close back below 1,510.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 2.18R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,479.05 or pivot resistance near 1,479.05; sell the rejection, not the touch
- entry 1,479.05 | stop 1,488.68 | T1 1,460.33 | T2 1,449.50
- R:R 1.94 at T1, 3.07 at T2 | risk 9.63
- invalid: 5m close above 1,488.68: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.94R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$8.03-$9.63); funding runs +0.0250%/day ($+0.10/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
