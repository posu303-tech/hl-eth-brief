# ETH perp (Hyperliquid) - 2026-12-22 05:51 UTC+05:30 (00:21 UTC)
spot 1,484.45 | mark 1,484.40 | oracle 1,485.00 | OI 712,410.54 ETH (-1.506% vs last run, -2.08% 24h)
funding +0.00125%/hr (~+10.95%/yr, 100th pct of last 500h) | 24h notional $620.7m

## 1) HTF bias - BEARISH (-3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,507.41 / 1,485.89) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 34% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 100th pct of trailing history (crowded longs = headwind) | -1 |
| OI 24h | OI -2.1%, price -3.2%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,362.50 | POC 1,483.25 | VAH 1,510.50 (width 148.00 = 9.97% of spot, 240 bars)
- developing session (1% elapsed): VAL 1,482.50 | POC 1,484.75 | VAH 1,485.50
- session VWAP 1,484.23 (+1s 1,485.25 / -1s 1,483.20) | prior session VWAP 1,491.09
- prior day: PDH 1,542.10 | PDL 1,458.50 | PDC 1,486.80 (PDH intact, PDL intact)
- floor pivots: S3 1,365.90 | S2 1,412.20 | S1 1,449.50 | P 1,495.80 | R1 1,533.10 | R2 1,579.40 | R3 1,616.70
- 1H ATR(14) 13.98 = 0.94% of spot | ATR vs 30d median x0.92
- distance to POC +0.09 ATR | VAH -1.86 ATR | VAL +8.72 ATR | closes outside value (last 20): 15%
- cross-venue funding: BinPerp +0.00008%/hr, BybitPerp +0.00050%/hr, HlPerp +0.00125%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,510.50; enter on the loss of the edge
- entry 1,510.50 | stop 1,517.49 | T1 1,483.25 | T2 1,362.50
- R:R 3.90 at T1, 21.17 at T2 | risk 6.99
- invalid: 5m close above 1,517.49: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 3.90R)

**S2 - Range expansion (short below VAL)** [SHORT]
- trigger: 1H close below VAL 1,362.50 while still inside value; sell the confirmation, not the poke
- entry 1,361.10 | stop 1,369.49 | T1 1,213.10 | T2 1,335.93
- R:R 17.64 at T1, 3.00 at T2 | risk 8.39
- invalid: 1H close back above 1,362.50: the expansion failed, mirror the long at VAH
- verdict: valid only if the trigger prints (T1 17.64R)

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,484.23 or pivot resistance near 1,495.80; sell the rejection, not the touch
- entry 1,495.80 | stop 1,504.19 | T1 1,483.25 | T2 1,467.83
- R:R 1.50 at T1, 3.33 at T2 | risk 8.39
- invalid: 5m close above 1,504.19: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 1.50R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$6.99-$8.39); funding runs +0.0300%/day ($+0.12/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
