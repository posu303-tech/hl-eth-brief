# ETH perp (Hyperliquid) - 2026-12-25 04:54 UTC+05:30 (23:24 UTC)
spot 1,557.05 | mark 1,557.10 | oracle 1,557.80 | OI 672,546.14 ETH (-1.377% vs last run, +1.27% 24h)
funding +0.00097%/hr (~+8.52%/yr, 46th pct of last 500h) | 24h notional $717.4m

## 1) HTF bias - BULLISH (+3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,536.86 / 1,505.38) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 64% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 46th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +1.3% with price +2.2%: new longs | +1 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,420.00 | POC 1,487.25 | VAH 1,574.00 (width 154.00 = 9.89% of spot, 240 bars)
- developing session (98% elapsed): VAL 1,545.00 | POC 1,563.25 | VAH 1,600.00
- session VWAP 1,559.78 (+1s 1,579.23 / -1s 1,540.33) | prior session VWAP 1,517.28
- prior day: PDH 1,549.20 | PDL 1,482.40 | PDC 1,525.40 (PDH swept, PDL intact)
- floor pivots: S3 1,422.00 | S2 1,452.20 | S1 1,488.80 | P 1,519.00 | R1 1,555.60 | R2 1,585.80 | R3 1,622.40
- 1H ATR(14) 16.79 = 1.08% of spot | ATR vs 30d median x1.15
- distance to POC +4.16 ATR | VAH -1.01 ATR | VAL +8.16 ATR | closes outside value (last 20): 15%
- cross-venue funding: BinPerp +0.00018%/hr, BybitPerp +0.00019%/hr, HlPerp +0.00098%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,574.00; enter on the loss of the edge
- entry 1,574.00 | stop 1,582.39 | T1 1,487.25 | T2 1,420.00
- R:R 10.34 at T1, 18.35 at T2 | risk 8.39
- invalid: 5m close above 1,582.39: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 10.34R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,574.00 while still inside value; buy the confirmation, not the poke
- entry 1,575.68 | stop 1,565.61 | T1 1,585.80 | T2 1,622.40
- R:R 1.00 at T1, 4.64 at T2 | risk 10.07
- invalid: 1H close back below 1,574.00: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 1.00R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,559.78 or pivot support near 1,519.00; buy the hold, not the touch
- entry 1,519.00 | stop 1,508.93 | T1 1,549.20 | T2 1,574.00
- R:R 3.00 at T1, 5.46 at T2 | risk 10.07
- invalid: 5m close below 1,508.93: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.00R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$8.39-$10.07); funding runs +0.0233%/day ($+0.10/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
