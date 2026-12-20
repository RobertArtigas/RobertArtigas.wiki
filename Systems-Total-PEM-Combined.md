# Country Profile Framework  (PEM Framework)

## Integrated Political + Economic + Monetary Scoring Models (PEM Framework)

This document combines the **Political System**, **Economic System**, and **Monetary Order** scoring models into a single, consistent country profile framework.

Use this to:
- classify a country’s *implemented* systems (not just formal claims),
- detect high-risk failure modes early,
- compare countries across a stable rubric,
- track direction of change over time.

---

## 1. Framework Outputs

For any country, you produce:

1. **Political System Score (PSS)** (0–10) + regime label + qualifiers  
2. **Economic System Score (ESS)** (0–10) + system label + qualifiers  
3. **Monetary Order Score (MOS)** (0–10) + regime label + qualifiers  
4. **PEM Summary Profile** (one-line classification)  
5. Optional: **Confidence** (H/M/L) and **Volatility** (0–10) per domain

---

## 2. Data Model (Fields)

### Country Identity
- Country name
- ISO2 / ISO3
- Region / subregion
- Profile date (YYYY-MM-DD)
- Data sources used (links or citations in your own repository)

### Domain Scores
- PSS (0–10) + subscores D1–D10
- ESS (0–10) + subscores E1–E10
- MOS (0–10) + subscores M1–M10

### Labels and Qualifiers
- Political classification + qualifiers
- Economic classification + qualifiers
- Monetary classification + qualifiers

### Meta
- Confidence (H/M/L) per domain
- Volatility (0–10) per domain
- Notes (short narrative)

---

## 3. Political System Module (PSS)

### 3.1 Dimensions (D1–D10)
- D1 Electoral Competitiveness (EC)
- D2 Peaceful Transfer of Power (PTP)
- D3 Constraint on Executive Power (CEP)
- D4 Rule of Law (RoL)
- D5 Civil Liberties (CL)
- D6 Media Freedom & Information Pluralism (MF)
- D7 Participation & Civil Society Capacity (PCS)
- D8 Accountability & Anti-Corruption Effectiveness (ACE)
- D9 Civilian Control of Security Sector (CCSS)
- D10 Institutional Integrity vs. “Law on Paper” Gap (IIG)

### 3.2 Default Weights
- EC 0.15, PTP 0.10, CEP 0.12, RoL 0.12, CL 0.12, MF 0.10, PCS 0.08, ACE 0.08, CCSS 0.08, IIG 0.05

### 3.3 Political Classification (by PSS)
- 8.0–10.0: Liberal Democracy
- 6.5–7.9: Electoral Democracy
- 5.0–6.4: Hybrid / Anocracy
- 3.0–4.9: Electoral Authoritarian
- 0.0–2.9: Closed Authoritarian / Totalitarian

### 3.4 Political Qualifier Flags
- Military-Influenced if CCSS ≤ 4
- Single-Party Dominance if EC ≤ 4 and opposition structurally blocked
- Theocratic Authority if religious doctrine is supreme law
- State Narrative Control if MF ≤ 3
- Weak Rule of Law if RoL ≤ 4

---

## 4. Economic System Module (ESS)

### 4.1 Dimensions (E1–E10)
- E1 Market Price Formation (MPF)
- E2 Ownership of Productive Assets (OPA)
- E3 Allocation of Capital (AC)
- E4 Enterprise Freedom & Competition (EFC)
- E5 Trade & Capital Openness (TCO)
- E6 Fiscal Role of the State (FRS)
- E7 Labor Market Structure (LMS)
- E8 Innovation & Entrepreneurial Dynamism (IED)
- E9 Financial System Autonomy (FSA)
- E10 Informality & Rule Enforcement (IRE)

### 4.2 Default Weights
- MPF 0.12, OPA 0.12, AC 0.10, EFC 0.10, TCO 0.10, FRS 0.10, LMS 0.08, IED 0.10, FSA 0.10, IRE 0.08

### 4.3 Economic Classification (by ESS)
- 8.0–10.0: Market Capitalist Economy
- 6.5–7.9: Mixed Market Economy
- 5.0–6.4: State-Influenced Mixed Economy
- 3.0–4.9: State Capitalist / Directed Economy
- 0.0–2.9: Command / Centrally Planned Economy

### 4.4 Economic Qualifier Flags
- Rentier Economy if ≥30% state revenue from natural resources
- Developmental State if directed capital + export-led strategy
- Welfare State if high FRS + broad transfers
- Financially Repressed if FSA ≤ 4
- High Informality if IRE ≤ 4

---

## 5. Monetary Order Module (MOS)

### 5.1 Dimensions (M1–M10)
- M1 Currency Issuance Authority & Credibility (CIAC)
- M2 Central Bank Independence (CBI)
- M3 Inflation Control & Price Stability (ICPS)
- M4 Monetary Policy Transmission (MPT)
- M5 Exchange Rate Regime Coherence (ERRC)
- M6 External Resilience & Reserves (ERR)
- M7 Financial System Soundness (FSS)
- M8 Monetary–Fiscal Coordination (MFC)
- M9 Payment System Integrity & Access (PSIA)
- M10 Monetary Trust & Dollarization Pressure (MTD)

### 5.2 Default Weights
- CIAC 0.10, CBI 0.12, ICPS 0.12, MPT 0.10, ERRC 0.08, ERR 0.10, FSS 0.10, MFC 0.10, PSIA 0.10, MTD 0.08

### 5.3 Monetary Classification (by MOS)
- 8.0–10.0: Credible Independent Monetary Regime
- 6.5–7.9: Stable Managed Monetary Regime
- 5.0–6.4: Fragile / Politically Influenced Regime
- 3.0–4.9: Monetary Stress Regime
- 0.0–2.9: Monetary Breakdown / Crisis Regime

### 5.4 Monetary Qualifier Flags
- Fiscal Dominance if MFC ≤ 4
- High Inflation Risk if ICPS ≤ 4
- Dollarized Economy if MTD ≤ 4
- Banking Fragility if FSS ≤ 4
- FX Distortion if ERRC ≤ 4

---

## 6. Integrated PEM Summary

### 6.1 One-line profile format
**[Political Label] / [Economic Label] / [Monetary Label] (Key qualifiers)**

**Example**
Electoral Democracy / Mixed Market Economy / Stable Managed Monetary Regime (Weak Rule of Law; High Informality)

### 6.2 Cross-domain “Mismatch Warnings”
These mismatches often predict instability:

- **High ESS + Low PSS** → growth may be real but legitimacy risk rises
- **High PSS + Low MOS** → democratic stress and polarization risk increases
- **Low ESS + High MOS** → monetary discipline may suppress growth (backlash risk)
- **Low MOS + Fiscal Dominance + High Informality** → high probability of monetary crisis

---

## 7. Scorecard Template (Fillable)

### 7.1 Country header
- Country:
- ISO2 / ISO3:
- Region:
- Profile date (YYYY-MM-DD):
- Analyst:
- Data sources:
- Notes:

### 7.2 Top-line outputs
| Domain | Score (0–10) | Confidence (H/M/L) | Volatility (0–10) | Label | Key qualifiers |
|---|---:|---|---:|---|---|
| Political (PSS) |  |  |  |  |  |
| Economic (ESS) |  |  |  |  |  |
| Monetary (MOS) |  |  |  |  |  |

### 7.3 Subscores (recommended)

#### Political subscores (D1–D10)
| D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 | D9 | D10 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|  |  |  |  |  |  |  |  |  |  |

#### Economic subscores (E1–E10)
| E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | E9 | E10 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|  |  |  |  |  |  |  |  |  |  |

#### Monetary subscores (M1–M10)
| M1 | M2 | M3 | M4 | M5 | M6 | M7 | M8 | M9 | M10 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|  |  |  |  |  |  |  |  |  |  |

---

## 8. Using the Framework

Recommended cadence:
- **Quarterly** for stable countries
- **Monthly** for stressed countries
- **Weekly** during crisis transitions

Best practice:
- Keep raw subscores; they explain *why* the label changed.

---

## Closing Insight

> Countries are governed by a **three-part operating system**:  
> **Political legitimacy**, **Economic coordination**, and **Monetary trust**.  
> PEM scoring makes those operating conditions measurable and comparable.



## 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
