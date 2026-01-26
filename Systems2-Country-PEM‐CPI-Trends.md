# Time-Series Change Model for PEM+CPI

## Trend Risk, Acceleration Warnings, and Early-Detection Signals

This document defines a **time-series change model** for monitoring countries using the **PEM+CPI framework** and the **PEM+CPI Risk Index**.

It focuses on:
- trend risk (direction and persistence),
- acceleration warnings (rate-of-change spikes),
- regime-shift detection (structural breaks),
- and early-warning triggers that often precede transitions.

---

## 1. Why Time-Series Matters

Most national failures are **nonlinear**:
- systems look stable until a few metrics shift quickly,
- legitimacy collapses after prolonged drift,
- monetary crises can emerge fast once trust breaks.

A time-series model detects:
- **slow decay**,
- **rapid deterioration**,
- **unstable oscillation** (political churn),
- and **false recoveries** (temporary rebounds).

---

## 2. Inputs (per time period)

At each time point *t* (e.g., monthly or quarterly), record:

### Top-line scores
- PSS(t) 0–10
- ESS(t) 0–10
- MOS(t) 0–10
- CPI(t) 0–100
- PEM+CPI Risk Index IFRI(t) 0–100

### Key subscores for early warnings (recommended)
- Political: RoL(t), CCSS(t), MF(t)
- Economic: FSA(t), IRE(t)
- Monetary: ICPS(t), MFC(t), MTD(t)

---

## 3. Standardize Sampling Cadence

Recommended cadence by stability:
- **Stable countries:** quarterly updates
- **Stressed countries:** monthly updates
- **Active crisis:** weekly updates (or event-driven updates)

Rule:
- All change metrics should compare equal intervals (e.g., month-to-month).

---

## 4. Change Metrics

Define the following:

### 4.1 First difference (Δ)
- ΔX(t) = X(t) − X(t−1)

Interpretation:
- Positive Δ for PSS/ESS/MOS = improvement
- Negative Δ for PSS/ESS/MOS = deterioration
- Positive Δ for CPI/IFRI = worse (risk rising)

### 4.2 Rate of change in risk (ΔIFRI)
- ΔIFRI(t) = IFRI(t) − IFRI(t−1)

### 4.3 Acceleration (Δ²)
- Δ²X(t) = ΔX(t) − ΔX(t−1)
- Δ²IFRI(t) = ΔIFRI(t) − ΔIFRI(t−1)

Interpretation:
- Δ² < 0 for PSS/ESS/MOS indicates worsening is accelerating
- Δ² > 0 for IFRI indicates risk rise is accelerating

### 4.4 Moving averages (smoothing)
Use rolling window (e.g., 3 periods):
- MA3(X)(t) = average of X(t), X(t−1), X(t−2)

Purpose:
- Reduce noise from one-off events or measurement gaps.

---

## 5. Trend Risk Model

### 5.1 Trend categories (per domain)
Classify each domain’s trend using the last N periods (default N=3):

- **Improving:** ΔX positive in ≥2 of last 3 periods
- **Stable:** net change is near zero (|ΔX_sum| ≤ threshold)
- **Deteriorating:** ΔX negative in ≥2 of last 3 periods
- **Volatile:** sign flips repeatedly (at least 2 flips in last 3)

Recommended thresholds:
- For PSS/ESS/MOS (0–10): threshold = **0.3**
- For CPI/IFRI (0–100): threshold = **3**

### 5.2 Risk trend label (IFRI)
Apply same trend categories to IFRI:
- Improving (risk falling)
- Stable
- Deteriorating (risk rising)
- Volatile

---

## 6. Acceleration Warnings (High-Value Alerts)

Acceleration warnings trigger when change is not just bad, but **getting worse faster**.

### 6.1 Risk spike warning
Trigger if:
- ΔIFRI(t) ≥ **+8** in one period (monthly), or
- ΔIFRI(t) ≥ **+15** in one quarter

### 6.2 Accelerating risk warning
Trigger if:
- Δ²IFRI(t) ≥ **+5** (risk rise accelerating)

### 6.3 Domain collapse warning
Trigger if any of these occur:
- MOS drops by **≥1.0** in one quarter (or ≥0.5 monthly)
- PSS drops by **≥1.0** in one quarter
- ESS drops by **≥1.0** in one quarter
- CPI rises by **≥10** in one year (or ≥5 in a quarter)

---

## 7. Structural Break Detection (Regime-Shift Alerts)

A structural break is when the system moves to a new operating range.

### 7.1 Score regime breaks
Trigger if:
- PSS crosses a regime boundary (e.g., from ≥6.5 to <6.5)
- MOS crosses below 6.5 (stable → fragile)
- MOS crosses below 5.0 (fragile → stressed)
- IFRI crosses into a higher risk band (e.g., Guarded → Elevated)

### 7.2 Persistence rule
To avoid false alarms, require the new zone persists for:
- **2 periods** (monthly cadence) or
- **1 period** (quarterly cadence)

---

## 8. Early-Warning Trigger Trajectories

Some subscores serve as leading indicators.

### 8.1 Monetary leading indicators
Issue a **Monetary Early Warning** if any of:
- ICPS ≤ 3
- MFC ≤ 3
- MTD ≤ 3
OR if any drop by ≥1 within 2 periods.

### 8.2 Political leading indicators
Issue a **Legitimacy Early Warning** if:
- RoL ≤ 4 and falling
- CCSS ≤ 4 and falling
- MF ≤ 3

### 8.3 Economic capacity leading indicators
Issue a **Capacity Warning** if:
- IRE ≤ 4 and falling
- FSA ≤ 4 and falling

---

## 9. Composite Alert Levels

Combine all signals into an alert level.

### Alert levels
- **Green:** no warnings; IFRI stable or improving
- **Yellow:** trend deterioration OR one warning triggered
- **Orange:** acceleration warning OR structural break detected
- **Red:** multiple warnings + IFRI ≥ 60 OR MOS ≤ 4

Suggested logic:
- Yellow if (IFRI trend deteriorating) or (any early-warning triggered)
- Orange if (ΔIFRI spike) or (Δ²IFRI high) or (regime break)
- Red if (Orange conditions) AND (IFRI high band or monetary stress)

---

## 10. Recommended Monitoring Outputs (Dashboard Fields)

For each time point, store:

- PSS, ESS, MOS, CPI, IFRI
- ΔPSS, ΔESS, ΔMOS, ΔCPI, ΔIFRI
- Δ²PSS, Δ²MOS, Δ²IFRI
- MA3(IFRI)
- Risk band and band changes
- Alert level (Green/Yellow/Orange/Red)
- Notes on drivers

---

## 11. Worked Example Template (Fillable)

| Date | IFRI | ΔIFRI | Δ²IFRI | MOS | ΔMOS | CPI | ΔCPI | Alert |
|---|---:|---:|---:|---:|---:|---:|---:|---|
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |

---

## Closing Insight

> **Stability is a trajectory, not a snapshot.**  
The time-series model focuses on **direction, speed, and persistence** — the factors that historically distinguish slow decay from sudden collapse.


## 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

