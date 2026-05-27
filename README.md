# 📐 Pivot Points Alert — `Pivot_Points_001.mq4`

> **MQL4 Script for MetaTrader 4**  
> Calculates standard daily pivot point levels (P, R1–R3, S1–S3) from the previous day's OHLC and fires real-time alerts when price crosses any significant level.

---

## Overview

Pivot points are one of the oldest and most widely used tools in technical analysis, employed by floor traders, bank desks, and algorithmic strategies alike. They define key intraday support and resistance levels calculated purely from the previous session's price action.

This script automatically computes the full pivot suite at startup and then continuously monitors the current price, alerting the trader the moment price crosses or touches any pivot level.

---

## Pivot Level Formulas

Levels are calculated from the **previous day's** High (H), Low (L), and Close (C):

| Level | Formula |
|---|---|
| **Pivot (P)** | `(H + L + C) / 3` |
| **R1** | `(2 × P) - L` |
| **R2** | `P + (H - L)` |
| **R3** | `H + 2 × (P - L)` |
| **S1** | `(2 × P) - H` |
| **S2** | `P - (H - L)` |
| **S3** | `L - 2 × (H - P)` |

These are the **classic standard pivot** formulas, identical to those used by institutional floor traders.

---

## How It Works

1. On startup, `CalculatePivotLevels()` fetches yesterday's D1 High, Low, Close via `iHigh()`, `iLow()`, `iClose()` with shift = 1, then computes all seven levels
2. All calculated levels are printed to the Experts log for reference
3. The script then enters a polling loop (every 60 seconds), comparing the current close price against each level:

| Condition | Alert Fired |
|---|---|
| `price >= R1` | Price crossed above R1 |
| `price <= S1` | Price crossed below S1 |
| `price >= R2` | Price crossed above R2 |
| `price <= S2` | Price crossed below S2 |
| `price >= R3` | Price crossed above R3 |
| `price <= S3` | Price crossed below S3 |
| `price ≈ Pivot` | Price touched the Pivot Point |

---

## Input Parameters

| Parameter | Default | Type | Description |
|---|---|---|---|
| `TradeSymbol` | `"EURUSD"` | string | Symbol to monitor |
| `Timeframe` | `PERIOD_H1` | ENUM_TIMEFRAMES | Timeframe for price polling |
| `EnableAlerts` | `true` | bool | Trigger MT4 sound alerts |
| `EnableEmail` | `false` | bool | Send email notifications |
| `EnablePush` | `false` | bool | Send push notifications to mobile |

---

## Alert Signals

```
Price crossed above R1 detected on EURUSD (Timeframe: PERIOD_H1)
Price: 1.09250, Pivot Level: 1.09180
```
```
Price touched the Pivot Point detected on EURUSD (Timeframe: PERIOD_H1)
Price: 1.08950, Pivot Level: 1.08940
```

All pivot values and alerts are logged to the MT4 **Experts journal**.

---

## Startup Log Output

On initialization, all calculated levels are printed:

```
Pivot Levels Calculated:
Pivot: 1.08940, R1: 1.09180, R2: 1.09450, R3: 1.09690, S1: 1.08700, S2: 1.08430, S3: 1.08190
```

---

## Installation

1. Copy `Pivot_Points_001.mq4` to:
   ```
   MetaTrader 4/MQL4/Scripts/
   ```
2. Restart MT4 or right-click **Navigator** → **Refresh**
3. Drag the script onto any chart
4. Configure inputs and click **OK**

---

## Trading Applications

Pivot levels are versatile tools used across multiple strategies:

| Strategy | Application |
|---|---|
| **Range Trading** | Sell near R1/R2, buy near S1/S2 when market is ranging |
| **Breakout Trading** | Enter long on confirmed close above R1, short below S1 |
| **Trend Confirmation** | Price above Pivot = bullish bias; below = bearish bias |
| **Target Setting** | Use next pivot level as profit target |
| **Stop Placement** | Place stops just beyond the next pivot level |

---

## Notification Setup

| Channel | Requirement |
|---|---|
| Sound Alert | MT4 running, `EnableAlerts = true` |
| Email | SMTP configured in MT4 → Tools → Options → Email |
| Push | MetaQuotes ID set in MT4 → Tools → Options → Notifications |

---

## Requirements

- MetaTrader 4 (Build 600+)
- At least 2 days of D1 history loaded for the symbol
- `#property strict` compliance (enforced)
- MT4 must remain running for continuous monitoring

---

## Disclaimer

This script is provided for **educational and informational purposes only**. Pivot levels are derived from historical data and do not predict future price with certainty. Always use additional confluence before executing trades. Test on a demo account before live use.

---

## License

MIT License — free to use, modify, and distribute with attribution.
