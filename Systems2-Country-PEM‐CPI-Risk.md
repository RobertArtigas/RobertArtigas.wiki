# Integrated PEM + CPI Risk Index

## Incorporating Concentrated Power into Systemic Failure Risk

This document extends the **PEM-Risk (Political–Economic–Monetary Failure Risk Index)** by integrating the **Concentrated Power Index (CPI)**.

The result is a more complete model that captures **elite capture, oligarchic control, and structural exclusion** as first-class risk drivers.

---

## 1. Why Integrate CPI?

PEM-Risk detects **institutional, economic, and monetary fragility**.  
CPI detects **who actually controls outcomes**.

History shows:
- High CPI can **mask instability** under apparent macro stability.
- High CPI slows reform and **amplifies shock severity**.
- Declining legitimacy with high CPI often leads to **authoritarian hardening or collapse**, not reform.

Therefore, CPI must modify both:
- baseline risk, and
- mismatch penalties.

---

## 2. Inputs

Required inputs:
- Political System Score (PSS) 0–10
- Economic System Score (ESS) 0–10
- Monetary Order Score (MOS) 0–10
- Concentrated Power Index (CPI) 0–100

Optional:
- CPI confidence (H/M/L)
- CPI control-type flags

---

## 3. Step 1 — Convert CPI to Power Risk (CPR)

Normalize CPI to a **Power Risk score (CPR)**:

**CPR = CPI** (already 0–100)

Interpretation:
- 0 = broadly distributed power
- 100 = closed elite control

---

## 4. Step 2 — Revised Domain Weighting

Adjusted weights reflect elite capture effects:

| Risk Component | Weight |
|---|---:|
| Political Risk (PR) | 0.30 |
| Economic Risk (ER) | 0.20 |
| Monetary Risk (MR) | 0.30 |
| Power Risk (CPR) | 0.20 |

*(Compared to original PEM-Risk, monetary and political remain dominant; CPI meaningfully modifies outcomes.)*

---

## 5. Step 3 — Compute Base Integrated Risk (BIR)

Recall:
- PR = (10 − PSS) × 10
- ER = (10 − ESS) × 10
- MR = (10 − MOS) × 10

**BIR = 0.30·PR + 0.20·ER + 0.30·MR + 0.20·CPR**

Range: 0–100

---

## 6. Step 4 — CPI-Driven Penalties (Elite Capture Effects)

Add penalties based on CPI thresholds.

### 6.1 Structural Elite Capture
- If CPI ≥ 60 → +8
- If CPI ≥ 75 → +15 (instead of +8)

### 6.2 Democracy–Oligarchy Mismatch
- If PSS ≥ 6.5 and CPI ≥ 60 → +10
  - (“Democracy on paper, oligarchy in practice”)

### 6.3 Reform Blockage Risk
- If CPI ≥ 70 and ESS ≤ 6 → +8

### 6.4 Succession / Shock Fragility
- If CPI ≥ 70 and CCSS ≤ 4 → +8
  - (elite stability relies on coercion)

Cap CPI penalties at **25 points**.

---

## 7. Step 5 — Combined Mismatch & Trigger Penalties

Add the original PEM mismatch penalties:
- Political–Monetary gaps
- Political–Economic gaps
- Economic–Monetary gaps
- Early-warning subscores (RoL, ICPS, MFC, etc.)

Let:
- **XR_PEM** = original PEM mismatch/trigger penalties (cap 30)
- **XR_CPI** = CPI-driven penalties (cap 25)

**Total XR = min(XR_PEM + XR_CPI, 40)**

---

## 8. Step 6 — Final Integrated Failure-Risk Index (IFRI)

**IFRI = clamp(BIR + Total XR, 0, 100)**

Where:
- 0 = very stable
- 100 = breakdown / collapse conditions

---

## 9. Risk Bands (Updated Interpretation)

| IFRI | Risk Band | Meaning |
|---:|---|---|
| 0–19 | Low | Broad stability |
| 20–39 | Guarded | Structural weaknesses |
| 40–59 | Elevated | Elite capture or fragility emerging |
| 60–79 | High | Crisis or authoritarian hardening likely |
| 80–100 | Extreme | Collapse or coercive consolidation probable |

---

## 10. Diagnostic Overlays (High Value)

### CPI × PSS Matrix

| CPI ↓ / PSS → | High PSS | Medium PSS | Low PSS |
|---|---|---|---|
| Low CPI | Liberal democracy | Competitive politics | Weak institutions |
| Medium CPI | Captured democracy | Oligarchic hybrid | Personalist rule |
| High CPI | Oligarchy with elections | Entrenched oligarchy | Closed elite state |

### CPI × MOS Insight
- High MOS + High CPI → **stable elite rule until shock**
- Low MOS + High CPI → **fast, chaotic collapse**
- High MOS + Low CPI → **best recovery capacity**

---

## 11. Reporting Template (Integrated)

Report:
- PSS / ESS / MOS
- CPI + control flags
- IFRI score + band
- Top 3 drivers (by penalty size)
- Likely historical pattern (from transition map)

---

## Closing Insight

> **Elite capture is not a side variable — it is a force multiplier.**  
High CPI turns ordinary economic or monetary stress into regime-defining crises.

Integrating CPI into PEM-Risk makes systemic power visible where institutions alone cannot.


## 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

