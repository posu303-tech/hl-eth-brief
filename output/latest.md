# ETH perp (Hyperliquid) - 2027-01-02 23:40 UTC+05:30 (18:10 UTC)
spot 1,510.05 | mark 1,510.00 | oracle 1,510.90 | OI 603,255.85 ETH (-3.073% vs last run, -5.45% 24h)
funding -0.00078%/hr (~-6.81%/yr, 4th pct of last 500h) | 24h notional $974.5m

## 1) HTF bias - BEARISH (-3 of +-6)

| component | read | score |
|---|---|---|
| EMA stack | price < EMA50 < EMA200 (1,558.34 / 1,565.24) | -1 |
| 10-session value | price below the value area | -1 |
| Prior day close | closed at 9% of prior range | -1 |
| 20-bar structure | 1H swings lower | -1 |
| Funding percentile | 4th pct of trailing history (crowded longs = headwind) | +1 |
| OI 24h | OI -5.4%, price -6.4%: no edge | 0 |

## 2) Intraday regime - trend-down, price BELOW value

- value area (10 UTC sessions, 70%): VAL 1,534.00 | POC 1,576.75 | VAH 1,604.50 (width 70.50 = 4.67% of spot, 240 bars)
- developing session (76% elapsed): VAL 1,501.50 | POC 1,523.25 | VAH 1,549.50
- session VWAP 1,515.03 (+1s 1,534.90 / -1s 1,495.17) | prior session VWAP 1,585.81
- prior day: PDH 1,628.00 | PDL 1,541.80 | PDC 1,549.60 (PDH intact, PDL swept)
- floor pivots: S3 1,432.07 | S2 1,486.93 | S1 1,518.27 | P 1,573.13 | R1 1,604.47 | R2 1,659.33 | R3 1,690.67
- 1H ATR(14) 16.78 = 1.11% of spot | ATR vs 30d median x1.18
- distance to POC -3.97 ATR | VAH -5.63 ATR | VAL -1.43 ATR | closes outside value (last 20): 70%
- cross-venue funding: BinPerp -0.00053%/hr, BybitPerp -0.00120%/hr, HlPerp -0.00068%/hr

## 3) Setups (conditional - trigger first, then act)

**S1 - Failed auction (long back into value)** [LONG]
- trigger: price is 1.4 ATR below VAL 1,534.00; arm only on a 5m close back above it, which is what confirms the failure
- entry 1,534.00 | stop 1,501.66 | T1 1,576.75 | T2 1,604.50
- R:R 1.32 at T1, 2.18 at T2 | risk 32.34
- invalid: 5m close below 1,501.66: the sweep was acceptance
- verdict: STAND ASIDE - T1 pays 1.32R, below the 1.5R floor

**S2 - Acceptance and retest (short VAL)** [SHORT]
- trigger: price has been accepted 1.4 ATR below VAL 1,534.00; short the retest that fails at it
- entry 1,534.00 | stop 1,546.59 | T1 1,518.27 | T2 1,486.93
- R:R 1.25 at T1, 3.74 at T2 | risk 12.59
- invalid: 1H close back inside value (above 1,534.00) voids the acceptance
- verdict: STAND ASIDE - T1 pays 1.25R, below the 1.5R floor

**S3 - VWAP / pivot confluence (short)** [SHORT]
- trigger: session VWAP 1,515.03 or pivot resistance near 1,515.03; sell the rejection, not the touch
- entry 1,515.03 | stop 1,525.10 | T1 1,495.17 | T2 1,481.46
- R:R 1.97 at T1, 3.33 at T2 | risk 10.07
- invalid: 5m close above 1,525.10: the confluence level is lost
- verdict: valid only if the trigger prints (T1 1.97R)

## 4) Risk note
Stops sit 0.60-0.60x the 1H ATR (~$10.07-$10.07); funding runs -0.0187%/day ($-0.08/hr per $10k notional), so size so one ATR of adverse excursion is survivable and treat VAH/VAL pokes as noise until a 1H close confirms.

_Levels are conditional triggers derived from observed candles; no price forecast is implied._
