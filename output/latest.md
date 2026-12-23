# ETH perp (Hyperliquid) - 2026-12-23 15:17 UTC+05:30 (09:47 UTC)
spot 1,519.15 | mark 1,519.10 | oracle 1,519.85 | OI 669,489.75 ETH (+0.177% vs last run, -4.98% 24h)
funding +0.00087%/hr (~+7.60%/yr, 45th pct of last 500h) | 24h notional $1,082.2m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,505.24 / 1,489.46) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 72% of prior range | +1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 45th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -5.0%, price +3.7%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,415.00 | POC 1,483.25 | VAH 1,574.00 (width 159.00 = 10.47% of spot, 240 bars)
- developing session (41% elapsed): VAL 1,516.00 | POC 1,526.75 | VAH 1,531.00
- session VWAP 1,524.57 (+1s 1,532.60 / -1s 1,516.53) | prior session VWAP 1,510.65
- prior day: PDH 1,584.60 | PDL 1,446.40 | PDC 1,546.20 (PDH intact, PDL intact)
- floor pivots: S3 1,328.67 | S2 1,387.53 | S1 1,466.87 | P 1,525.73 | R1 1,605.07 | R2 1,663.93 | R3 1,743.27
- 1H ATR(14) 16.99 = 1.12% of spot | ATR vs 30d median x1.03
- distance to POC +2.11 ATR | VAH -3.23 ATR | VAL +6.13 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp +0.00059%/hr, BybitPerp +0.00125%/hr, HlPerp +0.00087%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,574.00; enter on the loss of the edge
- entry 1,574.00 | stop 1,582.50 | T1 1,483.25 | T2 1,415.00
- R:R 10.68 at T1, 18.71 at T2 | risk 8.50
- invalid: 5m close above 1,582.50: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 10.68R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,574.00 while still inside value; buy the confirmation, not the poke
- entry 1,575.70 | stop 1,565.50 | T1 1,584.60 | T2 1,605.07
- R:R 0.87 at T1, 2.88 at T2 | risk 10.20
- invalid: 1H close back below 1,574.00: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 0.87R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,524.57 or pivot support near 1,466.87; buy the hold, not the touch
- entry 1,466.87 | stop 1,456.67 | T1 1,483.25 | T2 1,500.85
- R:R 1.61 at T1, 3.33 at T2 | risk 10.20
- invalid: 5m close below 1,456.67: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.61R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$8.50-$10.20); funding runs +0.0208%/day ($+0.09/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
