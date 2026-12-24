# ETH perp (Hyperliquid) - 2026-12-25 00:07 UTC+05:30 (18:37 UTC)
spot 1,547.85 | mark 1,548.20 | oracle 1,548.85 | OI 681,937.74 ETH (+1.496% vs last run, +3.72% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $744.8m

## 1) HTF bias - BALANCED (+2 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price > EMA50 > EMA200 (1,534.85 / 1,503.32) | +1 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 64% of prior range | 0 |
| 20-bar structure | 1H swings higher | +1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI +3.7% with price +2.4%: new longs | +1 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,420.00 | POC 1,487.25 | VAH 1,574.00 (width 154.00 = 9.95% of spot, 240 bars)
- developing session (78% elapsed): VAL 1,554.00 | POC 1,567.25 | VAH 1,600.00
- session VWAP 1,563.44 (+1s 1,582.92 / -1s 1,543.97) | prior session VWAP 1,517.28
- prior day: PDH 1,549.20 | PDL 1,482.40 | PDC 1,525.40 (PDH swept, PDL intact)
- floor pivots: S3 1,422.00 | S2 1,452.20 | S1 1,488.80 | P 1,519.00 | R1 1,555.60 | R2 1,585.80 | R3 1,622.40
- 1H ATR(14) 15.55 = 1.00% of spot | ATR vs 30d median x1.07
- distance to POC +3.90 ATR | VAH -1.68 ATR | VAL +8.22 ATR | closes outside value (last 20): 15%
- cross-venue funding: BinPerp +0.00125%/hr, BybitPerp +0.00099%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,574.00; enter on the loss of the edge
- entry 1,574.00 | stop 1,581.77 | T1 1,487.25 | T2 1,420.00
- R:R 11.16 at T1, 19.81 at T2 | risk 7.77
- invalid: 5m close above 1,581.77: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 11.16R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,574.00 while still inside value; buy the confirmation, not the poke
- entry 1,575.55 | stop 1,566.23 | T1 1,585.80 | T2 1,622.40
- R:R 1.10 at T1, 5.02 at T2 | risk 9.33
- invalid: 1H close back below 1,574.00: the expansion failed, mirror the short at VAL
- verdict: STAND ASIDE - T1 pays 1.10R, below the 1.5R floor

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,563.44 or pivot support near 1,519.00; buy the hold, not the touch
- entry 1,519.00 | stop 1,509.67 | T1 1,549.20 | T2 1,555.60
- R:R 3.24 at T1, 3.92 at T2 | risk 9.33
- invalid: 5m close below 1,509.67: the confluence level is lost
- verdict: valid only if the trigger prints (T1 3.24R)

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$7.77-$9.33); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
