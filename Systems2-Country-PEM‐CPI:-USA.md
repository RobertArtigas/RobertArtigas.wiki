
# Worked Example — United States (PEM+CPI)

Profile date: **2026-01-22**  
ISO2: **US** | Region: **Americas** | Subregion: **Northern America**

> This is a **worked example** of the PEM+CPI framework, showing how the scoring can be applied using publicly available indicators.  
> Scores are **illustrative** (to demonstrate method) and should be recalculated if you change weights, add indicators, or update data.

---

## 1. Key source indicators used (examples)

- **Freedom House (Freedom in the World 2025):** United States **84/100 (Free)** citeturn1view1  
- **Transparency International CPI 2024:** United States **65/100, rank 28/180** citeturn6view1  
- **RSF World Press Freedom Index 2025:** United States **65.487 (rank 57/180)** citeturn2view0  
- **BLS CPI-U (Dec 2025):** CPI-U **+2.7% y/y**, core **+2.6% y/y** citeturn4search2turn4search0  
- **Fed inflation objective:** **2% over the longer run (PCE)** citeturn4search1  
- **Wealth concentration:** share of net worth held by the **top 1% = 31.7% (Q3 2025)** citeturn6view0  
- **Lobbying scale (context for policy capture):** OpenSecrets reports **$4.4B** federal lobbying record in **2024** citeturn7search3  

---

## 2. Module scores (PEM+CPI)

### 2.1 Political System (PSS)

**Classification:** Electoral Democracy (federal republic) with high polarization and institutional stress.

**Rationale snapshot**
- Elections broadly competitive; rule-of-law traditions remain strong, but pressure points include polarization, electoral process disputes in some states, institutional strain, and political influence disparities noted by Freedom House. citeturn1view1

**Illustrative subscores (0–10)**
- D1 Electoral Competitiveness (EC): **8.0**
- D2 Peaceful Transfer of Power (PTP): **7.0**
- D3 Constraint on Executive Power (CEP): **7.5**
- D4 Rule of Law (RoL): **7.0**
- D5 Civil Liberties (CL): **8.0**
- D6 Media Freedom (MF): **6.5** (RSF rank/score signals mid-pack among democracies) citeturn2view0  
- D7 Participation & Civil Society (PCS): **7.5**
- D8 Accountability & Anti-Corruption (ACE): **6.5** (TI CPI suggests perceived deterioration) citeturn6view1  
- D9 Civilian Control of Security (CCSS): **8.0**
- D10 Institutional Integrity Gap (IIG): **6.5**

**PSS (weighted): `7.8 / 10`**  
Confidence: **Medium** | Volatility: **6 / 10**

---

### 2.2 Economic System (ESS)

**Classification:** Mixed Market Capitalism (highly market-based, with substantial regulation, transfers, and public procurement).

**Illustrative subscores (0–10)**
- E1 Market Price Formation (MPF): **9.0**
- E2 Ownership of Productive Assets (OPA): **9.0**
- E3 Allocation of Capital (AC): **8.5**
- E4 Enterprise Freedom & Competition (EFC): **8.0**
- E5 Trade & Capital Openness (TCO): **7.5**
- E6 Fiscal Role of State (FRS): **7.5**
- E7 Labor Market Structure (LMS): **7.5**
- E8 Innovation & Entrepreneurship (IED): **9.0**
- E9 Financial System Autonomy (FSA): **8.5**
- E10 Informality & Enforcement (IRE): **8.5**

**ESS (weighted): `8.5 / 10`**  
Confidence: **Medium** | Volatility: **4 / 10**

---

### 2.3 Monetary Order (MOS)

**Classification:** High-credibility fiat regime; global reserve currency issuer.

**Rationale snapshot**
- Inflation has cooled near ~2–3% range, with BLS reporting **2.7% y/y** for Dec 2025; Fed maintains a 2% longer-run objective. citeturn4search2turn4search1  

**Illustrative subscores (0–10)**
- M1 Currency Issuance Credibility (CIAC): **9.5**
- M2 Central Bank Independence (CBI): **8.5**
- M3 Inflation Control (ICPS): **8.0** (still above target, but close) citeturn4search2turn4search1  
- M4 Policy Transmission (MPT): **8.5**
- M5 Exchange Rate Coherence (ERRC): **9.0**
- M6 External Resilience (ERR): **9.0**
- M7 Financial Soundness (FSS): **8.0**
- M8 Monetary–Fiscal Coordination (MFC): **7.0**
- M9 Payment System Integrity (PSIA): **8.5**
- M10 Monetary Trust / Dollarization (MTD): **9.5**

**MOS (weighted): `8.6 / 10`**  
Confidence: **Medium** | Volatility: **4 / 10**

---

### 2.4 Concentrated Power (CPI — Concentrated Power Index)

**Interpretation:** “How concentrated is effective decision power?” (0 = broadly distributed, 100 = closed elite control)

**Evidence anchors (examples)**
- Wealth concentration: top 1% holds **31.7%** of net worth (Q3 2025). citeturn6view0  
- Money/policy channel capacity: federal lobbying totals reached a record **$4.4B** in 2024 (OpenSecrets). citeturn7search3  
- Public-sector corruption perceptions: **65/100** on TI CPI 2024 (not the same CPI as ours, but a strong proxy for capture/impunity risk). citeturn6view1  

**Illustrative CPI dimensions (0–10)**
- C1 Wealth Concentration (WC): **8.0** citeturn6view0  
- C2 Political Finance Concentration (PFC): **7.0**
- C3 Elite Persistence & Circulation (EPC): **6.5**
- C4 Access-to-Power Barriers (APB): **6.5**
- C5 Policy Capture & Rent Allocation (PCRA): **7.0**
- C6 Legal Asymmetry & Impunity (LAI): **6.5**
- C7 Media & Narrative Concentration (MNC): **6.0**
- C8 Economic Mobility Suppression (EMS): **6.0**

**CPI (0–100): `65 / 100`**  
Control-type flags: **Plutocratic tendencies** (high wealth influence), **Oligarchic pockets** (sectoral capture)  
Confidence: **Medium**

---

## 3. Integrated Failure-Risk (IFRI)

### 3.1 Convert domain scores to risk components
- **Political Risk (PR)** = (10 − PSS) × 10 = (10 − 7.8) × 10 = **22**
- **Economic Risk (ER)** = (10 − ESS) × 10 = (10 − 8.5) × 10 = **15**
- **Monetary Risk (MR)** = (10 − MOS) × 10 = (10 − 8.6) × 10 = **14**
- **Power Risk (CPR)** = CPI = **65**

### 3.2 Base Integrated Risk (BIR)
Weights: PR 0.30, ER 0.20, MR 0.30, CPR 0.20

**BIR = 0.30·22 + 0.20·15 + 0.30·14 + 0.20·65 = 26.8**

### 3.3 CPI-driven penalties (XR_CPI)
- Structural elite capture (CPI ≥ 60): **+8**
- Democracy–oligarchy mismatch (PSS ≥ 6.5 and CPI ≥ 60): **+10**
- CPI penalties subtotal: **18** (cap 25)

### 3.4 PEM mismatch/trigger penalties (XR_PEM)
Illustrative (example) penalties:
- High polarization / institutional trust stress: **+6**  
*(You can replace these with your formal mismatch calculations.)*

### 3.5 Final IFRI
- Total XR = min(18 + 6, 40) = **24**
- **IFRI = clamp(26.8 + 24, 0, 100) = 50.8 → 51**

**IFRI Risk Band: `Elevated (40–59)`**

---

## 4. PEM+CPI Summary Profile (One Line)

**Electoral Democracy / Mixed Market Economy / High-Credibility Fiat Monetary Regime | CPI: High | IFRI: Elevated**  
(Key qualifiers: high polarization, money-in-politics pressure, high wealth concentration, still-strong monetary credibility)

---

## 5. “What would change the score fastest?” (Actionable diagnostics)

Highest-leverage improvement areas for the U.S. profile under this framework:

1. **Lower CPI (power concentration) without harming growth**
   - Reduce policy capture channels (procurement transparency, revolving-door controls, enforcement resourcing)
   - Improve political finance transparency and enforcement (drives C2/C5/C6)

2. **Improve rule-of-law and accountability signals**
   - Measurably reduce corruption perception and impunity risks (ACE, LAI)

3. **Protect monetary credibility by easing fiscal dominance risk**
   - Lower MR drivers that come from debt-service stress and political interference risk

---

## 6. Notes for analysts (how to operationalize)

- Treat this as a **template**: replace illustrative subscores with your measurement dataset.
- Keep time series:
  - PSS/ESS/MOS quarterly
  - CPI semiannual
  - IFRI monthly during stress periods
- Log “why the score moved” in plain English (what changed, what data moved).




## 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
