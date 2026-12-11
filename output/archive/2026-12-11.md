# ETH perp (Hyperliquid) - 2026-12-11 20:17 UTC+05:30 (14:47 UTC)
spot 1,420.95 | mark 1,421.20 | oracle 1,421.90 | OI 742,437.44 ETH (+0.870% vs last run, 24h n/a until the store has a day)
funding +0.00063%/hr (~+5.48%/yr, 52th pct of last 500h) | 24h notional $695.4m

## 1) HTF bias - BEARISH (-3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,458.63 / 1,486.89) | -1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 16% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 52th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | n/a (needs a stored baseline) | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,360.50 | POC 1,438.25 | VAH 1,593.50 (width 233.00 = 16.40% of spot, 240 bars)
- developing session (62% elapsed): VAL 1,439.50 | POC 1,457.75 | VAH 1,462.00
- session VWAP 1,446.43 (+1s 1,457.50 / -1s 1,435.36) | prior session VWAP 1,469.20
- prior day: PDH 1,509.70 | PDL 1,436.60 | PDC 1,448.30 (PDH intact, PDL swept)
- floor pivots: S3 1,346.93 | S2 1,391.77 | S1 1,420.03 | P 1,464.87 | R1 1,493.13 | R2 1,537.97 | R3 1,566.23
- 1H ATR(14) 15.46 = 1.09% of spot | ATR vs 30d median x0.91
- distance to POC -1.12 ATR | VAH -11.16 ATR | VAL +3.91 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00028%/hr, BybitPerp +0.00000%/hr, HlPerp +0.00065%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,360.50; enter on the reclaim
- entry 1,360.50 | stop 1,352.77 | T1 1,438.25 | T2 1,593.50
- R:R 10.06 at T1, 30.14 at T2 | risk 7.73
- invalid: 5m close below 1,352.77: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 10.06R)

**S2 - Range expansion (short below VAL)** [SHORT]
- trigger: 1H close below VAL 1,360.50 while still inside value; sell the confirmation, not the poke
- entry 1,358.95 | stop 1,368.23 | T1 1,346.93 | T2 1,125.95
- R:R 1.30 at T1, 25.12 at T2 | risk 9.28
- invalid: 1H close back above 1,360.50: the expansion failed, mirror the long at VAH
- verdict: STAND ASIDE - T1 pays 1.30R, below the 1.5R floor

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,446.43 or pivot resistance near 1,446.43; sell the rejection, not the touch
- entry 1,446.43 | stop 1,455.70 | T1 1,438.25 | T2 1,420.03
- R:R 0.88 at T1, 2.85 at T2 | risk 9.28
- invalid: 5m close above 1,455.70: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 0.88R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.50x the 1H ATR (~$7.73-$7.73); funding runs +0.0150%/day ($+0.06/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
