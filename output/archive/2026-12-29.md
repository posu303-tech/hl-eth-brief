# ETH perp (Hyperliquid) - 2026-12-30 00:11 UTC+05:30 (18:41 UTC)
spot 1,530.85 | mark 1,530.90 | oracle 1,531.71 | OI 676,001.86 ETH (+3.250% vs last run, +1.52% 24h)
funding +0.00032%/hr (~+2.83%/yr, 21th pct of last 500h) | 24h notional $500.1m

## 1) HTF bias - BALANCED (-1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,558.93 / 1,547.81) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 86% of prior range | +1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 21th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +1.5% with price -0.7%: new shorts | -1 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,515.50 | POC 1,562.25 | VAH 1,589.50 (width 74.00 = 4.83% of spot, 240 bars)
- developing session (78% elapsed): VAL 1,528.50 | POC 1,545.75 | VAH 1,565.50
- session VWAP 1,555.97 (+1s 1,571.33 / -1s 1,540.61) | prior session VWAP 1,549.04
- prior day: PDH 1,582.50 | PDL 1,521.60 | PDC 1,573.90 (PDH swept, PDL intact)
- floor pivots: S3 1,475.27 | S2 1,498.43 | S1 1,536.17 | P 1,559.33 | R1 1,597.07 | R2 1,620.23 | R3 1,657.97
- 1H ATR(14) 12.97 = 0.85% of spot | ATR vs 30d median x1.03
- distance to POC -2.42 ATR | VAH -4.52 ATR | VAL +1.18 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00047%/hr, BybitPerp +0.00066%/hr, HlPerp +0.00033%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,515.50; enter on the reclaim
- entry 1,515.50 | stop 1,509.01 | T1 1,562.25 | T2 1,589.50
- R:R 7.21 at T1, 11.41 at T2 | risk 6.49
- invalid: 5m close below 1,509.01: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 7.21R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,589.50 while still inside value; buy the confirmation, not the poke
- entry 1,590.80 | stop 1,583.01 | T1 1,597.07 | T2 1,620.23
- R:R 0.81 at T1, 3.78 at T2 | risk 7.78
- invalid: 1H close back below 1,589.50: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 0.81R, below the 1.5R floor

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,555.97 or pivot resistance near 1,555.97; sell the rejection, not the touch
- entry 1,555.97 | stop 1,563.76 | T1 1,540.61 | T2 1,530.02
- R:R 1.97 at T1, 3.33 at T2 | risk 7.78
- invalid: 5m close above 1,563.76: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.97R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.49-$7.78); funding runs +0.0077%/day ($+0.03/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
