<!-- # Composite Stability & Failure-Risk Index (PEM-Risk) -->

## A Unified Index Built from Political, Economic, and Monetary Scores

This document defines a **composite stability / failure-risk index** that integrates:
- **Political System Score (PSS)**
- **Economic System Score (ESS)**
- **Monetary Order Score (MOS)**

It is designed to estimate **systemic fragility** and **near-to-medium-term breakdown risk** using the PEM scoring framework.

---

## 1. Purpose and Design Principles

### What PEM-Risk is
A standardized index that:
- converts domain scores into **risk signals**
- emphasizes **monetary and institutional early-warning indicators**
- flags **dangerous mismatches** between domains
- yields a single number suitable for dashboards

### What PEM-Risk is not
- a guarantee of crisis
- a measure of human welfare
- a substitute for country-specific context

---

## 2. Outputs

For each country/profile date, compute:

1. **Domain Risk Scores**
   - Political Risk (PR) 0–100
   - Economic Risk (ER) 0–100
   - Monetary Risk (MR) 0–100

2. **Mismatch Risk (XR)** 0–100

3. **Composite Failure-Risk Index (FRI)** 0–100

Where **higher = worse** (higher risk).

---

## 3. Step 1 — Convert Scores (0–10) into Domain Risks (0–100)

The simplest and most interpretable conversion:

- **PR = (10 − PSS) × 10**
- **ER = (10 − ESS) × 10**
- **MR = (10 − MOS) × 10**

This yields:
- Score 10 → risk 0
- Score 0 → risk 100

---

## 4. Step 2 — Apply Domain Weighting

Monetary breakdown tends to be a fast-moving trigger, and political legitimacy drives recovery capacity, so default weights are:

- Political Risk weight: **0.35**
- Economic Risk weight: **0.25**
- Monetary Risk weight: **0.40**

Compute **Base Risk (BR)**:
- **BR = 0.35·PR + 0.25·ER + 0.40·MR**

---

## 5. Step 3 — Add “Mismatch Risk” (XR)

Some combinations are more dangerous than the base scores imply.

### 5.1 Mismatch rules (additive penalties)
Compute these penalties using absolute gaps between domain scores (0–10).

Let:
- ΔPM = |PSS − MOS|
- ΔPE = |PSS − ESS|
- ΔEM = |ESS − MOS|

Add penalties:

1. **Legitimacy–Money mismatch**
   - If ΔPM ≥ 3 → +8 points
   - If ΔPM ≥ 5 → +15 points (instead of +8)

2. **Legitimacy–Economy mismatch**
   - If ΔPE ≥ 3 → +6 points
   - If ΔPE ≥ 5 → +12 points

3. **Economy–Money mismatch**
   - If ΔEM ≥ 3 → +6 points
   - If ΔEM ≥ 5 → +12 points

### 5.2 “Early crisis” overrides (subscore triggers)
Add additional penalties if key subscores are critically low.

**Political triggers**
- If (RoL ≤ 3) or (CCSS ≤ 3) → +10 points

**Economic triggers**
- If (FSA ≤ 3) or (IRE ≤ 3) → +10 points

**Monetary triggers**
- If (ICPS ≤ 3) or (MFC ≤ 3) or (MTD ≤ 3) → +15 points

### 5.3 Compute XR
- **XR = sum of all mismatch and trigger penalties**
- Cap XR at **30** by default (to avoid runaway effects)

---

## 6. Step 4 — Compute Final Failure-Risk Index (FRI)

- **FRI = clamp(BR + XR, 0, 100)**

Where clamp limits the value to the 0–100 range.

---

## 7. Risk Bands (Interpretation)

| FRI Range | Risk Band | Meaning |
|---:|---|---|
| 0–19 | Low | Stable; routine monitoring |
| 20–39 | Guarded | Some fragility; watch indicators |
| 40–59 | Elevated | Increasing instability; prepare contingencies |
| 60–79 | High | Crisis likely; active risk mitigation needed |
| 80–100 | Extreme | Breakdown/collapse conditions; rapid changes probable |

---

## 8. Outputs Template (Fillable)

### Top-line
- Country:
- ISO2 / ISO3:
- Profile date:
- Notes:

### PEM scores
- PSS:
- ESS:
- MOS:

### Domain risks
- PR:
- ER:
- MR:

### Mismatch and triggers
- ΔPM:
- ΔPE:
- ΔEM:
- XR (capped at 30):

### Final
- Base Risk (BR):
- Failure-Risk Index (FRI):
- Risk Band:

---

## 9. Worked Example (Illustrative)

Assume:
- PSS = 6.0 → PR = 40
- ESS = 7.0 → ER = 30
- MOS = 4.0 → MR = 60

Base Risk:
- BR = 0.35·40 + 0.25·30 + 0.40·60
- BR = 14 + 7.5 + 24 = 45.5

Mismatches:
- ΔPM = 2 (no penalty)
- ΔPE = 1 (no penalty)
- ΔEM = 3 → +6

Triggers:
- ICPS ≤ 3? Suppose ICPS=2 → +15

XR = 6 + 15 = 21 (≤30)

FRI = 45.5 + 21 = 66.5 → **High risk**

---

## 10. Calibration Notes

- This index is intentionally **conservative**: it penalizes early-warning monetary failures heavily.
- If your use case is long-term development rather than crisis detection, reduce monetary weight and trigger penalties.
- Confidence can be incorporated by widening uncertainty bands:
  - Confidence H: ±5 points
  - Confidence M: ±10 points
  - Confidence L: ±15 points

---

## Closing Insight

> **Most national failures are not single-cause.**  
They occur when **political legitimacy**, **economic coordination**, and **monetary trust** weaken at the same time — or become dangerously misaligned.

PEM-Risk is a compact way to measure that combined fragility.



## 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
