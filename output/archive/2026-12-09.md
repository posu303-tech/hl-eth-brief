# ETH perp (Hyperliquid) - 2026-12-09 07:56 UTC+05:30 (02:26 UTC)
spot 1,426.15 | mark 1,426.10 | oracle 1,426.82 | OI 751,980.40 ETH (+0.808% vs last run, +0.81% 24h)
funding +0.00074%/hr (~+6.49%/yr, 59th pct of last 500h) | 24h notional $703.3m

## 1) HTF bias - BALANCED (-2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,439.69 / 1,505.48) | -1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 37% of prior range | 0 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 59th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI +0.8%, price -0.8%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,416.50 | POC 1,662.75 | VAH 1,699.50 (width 283.00 = 19.84% of spot, 240 bars)
- developing session (10% elapsed): VAL 1,427.50 | POC 1,433.75 | VAH 1,435.50
- session VWAP 1,431.19 (+1s 1,434.38 / -1s 1,427.99) | prior session VWAP 1,436.33
- prior day: PDH 1,465.90 | PDL 1,406.50 | PDC 1,428.50 (PDH intact, PDL intact)
- floor pivots: S3 1,341.97 | S2 1,374.23 | S1 1,401.37 | P 1,433.63 | R1 1,460.77 | R2 1,493.03 | R3 1,520.17
- 1H ATR(14) 14.30 = 1.00% of spot | ATR vs 30d median x0.84
- distance to POC -16.54 ATR | VAH -19.11 ATR | VAL +0.67 ATR | closes outside value (last 20): 15%
- cross-venue funding: BinPerp -0.00032%/hr, BybitPerp -0.00057%/hr, HlPerp +0.00073%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (long from VAL)** [LONG]
- trigger: 5m close back inside value after tagging VAL 1,416.50; enter on the reclaim
- entry 1,416.50 | stop 1,409.35 | T1 1,662.75 | T2 1,699.50
- R:R 34.43 at T1, 39.57 at T2 | risk 7.15
- invalid: 5m close below 1,409.35: value rejected lower, stand down
- verdict: valid only if the trigger prints (T1 34.43R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,699.50 while still inside value; buy the confirmation, not the poke
- entry 1,700.93 | stop 1,692.35 | T1 1,983.93 | T2 1,726.68
- R:R 32.97 at T1, 3.00 at T2 | risk 8.58
- invalid: 1H close back below 1,699.50: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 32.97R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,431.19 or pivot support near 1,401.37; buy the hold, not the touch
- entry 1,401.37 | stop 1,392.78 | T1 1,429.98 | T2 1,460.77
- R:R 3.33 at T1, 6.92 at T2 | risk 8.58
- invalid: 5m close below 1,392.78: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.33R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$7.15-$8.58); funding runs +0.0178%/day ($+0.07/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
