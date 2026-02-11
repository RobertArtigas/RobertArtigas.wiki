
# U.S. Government FY 2024 — National Health KPIs (Option A)

*(Financial-ratio analogues mapped to public-sector / national accounts indicators where possible.)*

**Reference fiscal period (federal):** Fiscal year ended September 30, 2024  
**Units (currency KPIs):** USD millions unless noted  
**Version:** v1.0 (KPI build)  
**Issued:** 2026-02-11  

---

## Scope notes (Option A)

- This KPI sheet focuses on **KPIs that can be computed directly from a small set of public, primary sources** (Treasury, BEA/FRED, Census, BLS, CBO, etc.).  
- Some KPIs below are **framework KPIs** that typically require composite indices or specialized datasets; those are shown as **Not computed (out of scope)** rather than filled with weak proxies.

---

## A. Solvency & Sustainability Ratios

| KPI | Definition (formula) | FY/Year used | Result |
|---|---|---:|---:|
| **Debt-to-GDP** | Federal debt (subject to limit, end FY2024) ÷ Nominal GDP (calendar-year 2024) | FY2024 / CY2024 | **120.7%** |
| **Interest-to-Revenue** | Net interest outlays (FY2024) ÷ Federal receipts (FY2024) | FY2024 | **19.4%** |
| Dependency Ratio | (Non-working population) ÷ (Working-age population) | — | Not computed (out of scope) |
| Pension Funding Ratio | Pension assets ÷ pension obligations | — | Not computed (out of scope) |

### A.1 Inputs used (USD millions)

| Input | Amount (USD mm) |
|---|---:|
| Federal debt (subject to limit), end FY 2024 | 35,354,900 |
| Nominal GDP (annual, 2024) | 29,298,013 |
| Federal receipts (FY 2024) | 4,900,000 |
| Net interest outlays (FY 2024) | 949,000 |

---

## B. Liquidity & Shock Absorption Ratios

| KPI | Definition (formula) | FY/Year used | Result |
|---|---|---:|---:|
| **Foreign Reserves Coverage** | Official reserve assets ÷ (annual imports ÷ 12) → months of imports covered | Oct 25, 2024 / CY2024 | **0.71 months** |
| Fiscal Buffer Ratio | (Liquid fiscal buffers) ÷ (short-term obligations/outlays) | — | Not computed (out of scope) |
| Supply Chain Resilience Index | Composite index of import dependency / concentration | — | Not computed (out of scope) |

### B.1 Inputs used (USD millions)

| Input | Amount (USD mm) |
|---|---:|
| Official reserve assets (week ended Oct 25, 2024) | 245,016 |
| Imports of goods & services (annual, 2024) | 4,113,828 |
| Monthly imports (annual imports ÷ 12) | 342,819 |

---

## C. Productivity & Efficiency Ratios

| KPI | Definition (formula) | FY/Year used | Result |
|---|---|---:|---:|
| **GDP per Capita** | Nominal GDP (CY2024) ÷ Population (July 1, 2024) | CY2024 / 2024 | **$86,145 per person** |
| **Labor Participation Rate** | Civilian labor force participation rate (total, 16+, 2024) | 2024 | **62.6%** |
| Infrastructure ROI | Output ÷ infrastructure stock (or spend) | — | Not computed (out of scope) |
| Education-to-Outcome Ratio | Education spend ÷ learning/skills outcomes | — | Not computed (out of scope) |

### C.1 Inputs used

| Input | Value |
|---|---:|
| Nominal GDP (annual, 2024) | $29,298.013B |
| Population (July 1, 2024) | 340.1M persons |
| Labor force participation rate (total 16+, 2024) | 62.6% |

---

## D. Trust & Legitimacy Ratios

| KPI | Definition | Year used | Result |
|---|---|---:|---:|
| **Institutional Trust (Federal Gov’t)** | % who trust the federal government to do what is right “just about always/most of the time” | 2024 (May) | **22%** |
| **Corruption Perception Index (CPI)** | Transparency International CPI (0–100; higher = “cleaner”) | 2024 | **65 / 100** |
| **Rule of Law Index (WJP)** | WJP Rule of Law Index overall score (0–1; higher = stronger rule of law) | 2024 | **0.70** |
| **Voter Participation Rate** | % of citizen voting-age population that voted (CPS Voting & Registration Supplement) | 2024 election | **65.3%** |

---

## E. Risk & Resilience Ratios

| KPI | Definition | Status |
|---|---|---|
| Health System Surge Capacity | Crisis readiness measure | Not computed (out of scope) |
| Disaster Preparedness Index | Shock readiness composite | Not computed (out of scope) |
| Energy & Food Self-Sufficiency | Supply security ratio | Not computed (out of scope) |
| Military Readiness Ratio | Deterrence capacity proxy | Not computed (out of scope) |

---

## Sources (public, primary or widely-used)

- **Federal debt (subject to limit) at FY-end** — from the base FY2024 reconciliation document (Treasury Financial Report Note 12).
- **Nominal GDP (annual, 2024) and imports (annual, 2024)** — BEA NIPA Table 1.1.5 via FRED release table.
- **Federal receipts and net interest outlays (FY2024)** — CBO Monthly Budget Review summary for FY2024.
- **Official reserve assets** — U.S. Treasury “U.S. International Reserve Position” (week ended Oct 25, 2024).
- **Population estimate (July 1, 2024)** — U.S. Census Bureau population estimates story.
- **Labor force participation rate (2024)** — BLS (employment projections table, participation rate).
- **Trust in government (2024)** — Pew Research Center trust time series (May 19, 2024 observation).
- **CPI score (2024)** — Transparency International CPI 2024 report.
- **Rule of Law score (2024)** — WJP Rule of Law Index 2024 (compiled table).
- **Voter participation (2024 election)** — U.S. Census Bureau press release on 2024 voting & registration tables.

---

## Appendix: Prompt used to generate these KPI tables

> Using the KPI definitions below, compute **Option A** KPIs for the **U.S. Government FY 2024** using a small set of **public, primary sources** (Treasury Financial Report / Fiscal Service, BEA/FRED, Census, BLS, CBO, etc.).  
>  
> Requirements:  
> - Present results in **formatted Markdown tables** by KPI category.  
> - Use **USD millions** for currency-based inputs/results where applicable.  
> - Where a KPI cannot be computed cleanly from authoritative public sources in scope, mark it as **Not computed (out of scope)** rather than inventing a proxy.  
> - Include an appendix with the **exact prompt** used to generate the tables.

---
##
# Prompt Reconstruction --- U.S. Government FY 2024 National Health KPIs (Option A)

This document reconstructs the structured prompt and technical
requirements needed to recreate:

**"U.S. Government FY 2024 --- National Health KPIs (Option A)"**

------------------------------------------------------------------------

# I. Master Prompt to Recreate the Document

Generate a structured Markdown report titled:

**"U.S. Government FY 2024 --- National Health KPIs (Option A)"**

The document must:

1.  Present national-level KPI ratios framed as financial ratio
    analogues.
2.  Focus only on **Option A KPIs** --- those that can be computed
    directly from a limited set of authoritative public sources.
3.  Use fiscal year 2024 for federal budget figures and calendar year
    2024 where macroeconomic data is required.
4.  Maintain a formal analytical tone appropriate for publication.
5.  Use structured Markdown tables with right-aligned numeric columns.

------------------------------------------------------------------------

# II. Structural Requirements

The document must follow this hierarchy:

Title\
Subtitle (financial-ratio analogue framing)\
Reference fiscal period\
Units specification\
Version\
Issued date

Section: Scope Notes (Option A explanation)

Section A --- Solvency & Sustainability Ratios\
• KPI table\
• Inputs table (USD millions)

Section B --- Liquidity & Shock Absorption Ratios\
• KPI table\
• Inputs table (USD millions)

Section C --- Productivity & Efficiency Ratios\
• KPI table\
• Inputs table (mixed units allowed)

Section D --- Trust & Legitimacy Ratios\
• KPI table

Section E --- Risk & Resilience Ratios\
• KPI table (show "Not computed (out of scope)" where applicable)

Section --- Sources (public, primary or widely-used)

Appendix --- Exact prompt used to generate the KPI tables

------------------------------------------------------------------------

# III. Quantitative Requirements

1.  Currency Units
    -   All currency inputs must be expressed in **USD millions** unless
        clearly labeled otherwise.
    -   Use thousands separators.
    -   Percentages must be shown to one decimal place unless otherwise
        appropriate.
2.  Data Rules
    -   Use authoritative public sources only (Treasury, BEA/FRED,
        Census, BLS, CBO, Pew, Transparency International, WJP).
    -   Clearly label fiscal-year vs calendar-year data.
    -   Do not mix periods without explicit notation.
3.  Computation Rules
    -   Debt-to-GDP = Federal debt (subject to limit, end FY) ÷ Nominal
        GDP (CY).
    -   Interest-to-Revenue = Net interest outlays ÷ Federal receipts
        (same FY).
    -   Foreign Reserves Coverage = Official reserve assets ÷ (Annual
        imports ÷ 12).
    -   GDP per Capita = Nominal GDP ÷ Population.
    -   If a KPI cannot be computed cleanly from reliable public
        sources, mark: "Not computed (out of scope)"
4.  Presentation Rules
    -   Bold computed KPI results.
    -   Separate KPI tables from input tables.
    -   Do not fabricate proxy data.
    -   Maintain internal mathematical consistency.

------------------------------------------------------------------------

# IV. Formatting Requirements

-   Use Markdown tables with numeric columns right-aligned.
-   Use section dividers (---).
-   Keep tone neutral and analytical.
-   Do not include commentary outside document structure.
-   Ensure GitHub-compatible Markdown rendering.

------------------------------------------------------------------------

# V. Data Source Requirements

Include a structured Sources section referencing:

-   Treasury Financial Report (Debt subject to limit)
-   BEA NIPA Table 1.1.5 (GDP and imports)
-   CBO Monthly Budget Review (receipts and net interest)
-   Treasury International Reserve Position
-   Census population estimates
-   BLS labor participation rate
-   Pew Research trust survey
-   Transparency International CPI
-   World Justice Project Rule of Law Index
-   Census Voting & Registration data

All sources must be institutional and publicly accessible.

------------------------------------------------------------------------

# Appendix: Exact Prompt to Recreate the KPI Tables

> Using national-level KPI definitions framed as financial ratio
> analogues, compute **Option A** KPIs for the **U.S. Government FY
> 2024** using authoritative public sources (Treasury Financial Report,
> BEA/FRED, Census, BLS, CBO, Pew, Transparency International, WJP).
>
> Requirements:\
> - Present results in structured Markdown tables organized by KPI
> category.\
> - Use USD millions for currency-based inputs.\
> - Clearly distinguish fiscal-year and calendar-year data.\
> - Bold final KPI results.\
> - Where a KPI cannot be reliably computed from authoritative public
> sources, mark it as "Not computed (out of scope)" rather than
> inventing a proxy.\
> - Include a Sources section listing all public institutional
> references used.\
> - Include this exact prompt in an appendix at the end of the document.



## 
### 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
