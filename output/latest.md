# ETH perp (Hyperliquid) - 2026-12-10 12:13 UTC+05:30 (06:43 UTC)
spot 1,482.95 | mark 1,482.96 | oracle 1,483.74 | OI 741,475.31 ETH (-0.316% vs last run, -1.40% 24h)
funding +0.00015%/hr (~+1.31%/yr, 33th pct of last 500h) | 24h notional $1,191.9m

## 1) HTF bias - BALANCED (+1 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | mixed (1,466.16 / 1,497.78) | 0 |
| 10-session value | price inside the value area | 0 |
| Prior day close | closed at 78% of prior range | +1 |
| 20-bar structure | 1H swings mixed | 0 |
| Funding percentile | 33th pct of trailing history (crowded longs = headwind) | 0 |
| OI 24h | OI -1.4%, price +4.9%: no edge | 0 |

## 2) Intraday regime - rotational-balance, price INSIDE value

- value area (10 UTC sessions, 70%): VAL 1,358.50 | POC 1,438.25 | VAH 1,617.00 (width 258.50 = 17.43% of spot, 240 bars)
- developing session (28% elapsed): VAL 1,469.00 | POC 1,481.75 | VAH 1,486.50
- session VWAP 1,484.36 (+1s 1,494.68 / -1s 1,474.03) | prior session VWAP 1,475.74
- prior day: PDH 1,540.10 | PDL 1,402.10 | PDC 1,509.50 (PDH intact, PDL intact)
- floor pivots: S3 1,289.70 | S2 1,345.90 | S1 1,427.70 | P 1,483.90 | R1 1,565.70 | R2 1,621.90 | R3 1,703.70
- 1H ATR(14) 18.71 = 1.26% of spot | ATR vs 30d median x0.99
- distance to POC +2.39 ATR | VAH -7.16 ATR | VAL +6.65 ATR | closes outside value (last 20): 0%
- cross-venue funding: BinPerp -0.00028%/hr, BybitPerp -0.00016%/hr, HlPerp +0.00016%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Value rejection (short from VAH)** [SHORT]
- trigger: 5m close back inside value after tagging VAH 1,617.00; enter on the loss of the edge
- entry 1,617.00 | stop 1,626.36 | T1 1,438.25 | T2 1,358.50
- R:R 19.11 at T1, 27.63 at T2 | risk 9.36
- invalid: 5m close above 1,626.36: acceptance higher, stand down
- verdict: valid only if the trigger prints (T1 19.11R)

**S2 - Range expansion (long above VAH)** [LONG]
- trigger: 1H close above VAH 1,617.00 while still inside value; buy the confirmation, not the poke
- entry 1,618.87 | stop 1,607.64 | T1 1,703.70 | T2 1,877.37
- R:R 7.56 at T1, 23.02 at T2 | risk 11.23
- invalid: 1H close back below 1,617.00: the expansion failed, mirror the short at VAL
- verdict: valid only if the trigger prints (T1 7.56R)

**S3 - VWAP / pivot confluence (long)** [LONG]
- trigger: session VWAP 1,484.36 or pivot support near 1,427.70; buy the hold, not the touch
- entry 1,427.70 | stop 1,416.47 | T1 1,438.25 | T2 1,465.12
- R:R 0.94 at T1, 3.33 at T2 | risk 11.23
- invalid: 5m close below 1,416.47: the confluence level is lost
- verdict: STAND ASIDE - T1 pays 0.94R, below the 1.5R floor

## 4) Risk note
Stops sit 0.50-0.60x the 1H ATR (~$9.36-$11.23); funding runs +0.0036%/day ($+0.01/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
