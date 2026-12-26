# ETH perp (Hyperliquid) - 2026-12-26 18:18 UTC+05:30 (12:48 UTC)
spot 1,572.15 | mark 1,572.30 | oracle 1,573.00 | OI 655,467.25 ETH (+0.714% vs last run, +0.15% 24h)
funding +0.00071%/hr (~+6.19%/yr, 32th pct of last 500h) | 24h notional $514.1m

## 1) HTF bias - BALANCED (+0 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,566.30 / 1,527.26) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 48% of prior range | 0 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 32th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +0.2%, price -2.3%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,458.00 | POC 1,563.25 | VAH 1,580.50 (width 122.50 = 7.79% of spot, 240 bars)
- developing session (53% elapsed): VAL 1,556.00 | POC 1,559.75 | VAH 1,573.50
- session VWAP 1,568.70 (+1s 1,578.34 / -1s 1,559.05) | prior session VWAP 1,585.50
- prior day: PDH 1,624.60 | PDL 1,555.10 | PDC 1,588.50 (PDH intact, PDL swept)
- floor pivots: S3 1,484.70 | S2 1,519.90 | S1 1,554.20 | P 1,589.40 | R1 1,623.70 | R2 1,658.90 | R3 1,693.20
- 1H ATR(14) 12.54 = 0.80% of spot | ATR vs 30d median x0.89
- distance to POC +0.71 ATR | VAH -0.67 ATR | VAL +9.11 ATR | closes outside value (last 20): 25%
- cross-venue funding: BinPerp -0.00006%/hr, BybitPerp -0.00019%/hr, HlPerp +0.00070%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,580.50; enter on the loss of the edge
- entry 1,580.50 | stop 1,586.77 | T1 1,563.25 | T2 1,458.00
- R:R 2.75 at T1, 19.54 at T2 | risk 6.27
- invalid: 5m close above 1,586.77: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 2.75R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,580.50 while still inside value; buy the confirmation, not the poke
- entry 1,581.75 | stop 1,574.23 | T1 1,623.70 | T2 1,658.90
- R:R 5.58 at T1, 10.26 at T2 | risk 7.52
- invalid: 1H close back below 1,580.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 5.58R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,568.70 or pivot support near 1,568.70; buy the hold, not the touch
- entry 1,568.70 | stop 1,561.18 | T1 1,578.34 | T2 1,593.77
- R:R 1.28 at T1, 3.33 at T2 | risk 7.52
- invalid: 5m close below 1,561.18: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.28R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.27-$7.52); funding runs +0.0170%/day ($+0.07/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
