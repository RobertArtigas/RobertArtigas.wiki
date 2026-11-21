# U.S. Government FY 2025 — Option A National Health KPIs (Computed Where In-Scope)

**Federal fiscal year ended September 30, 2025.** The scorecard uses USD millions for monetary inputs unless a row specifies another unit. Three KPIs are computed. The other rows retain the template’s scope and identify the definition or data needed to compute them.

---

## A. Solvency & Sustainability Ratios

| KPI | Value (FY) | Units | Inputs (FY) | Method / Formula | Notes |
|:---|---:|:---|:---|:---|:---|
| Debt-to-GDP | 1.241 | ratio | Gross federal debt at September 30, 2025: 37,637,553 USD mm. Nominal FY GDP: 30,322,847 USD mm. | Gross federal debt ÷ nominal fiscal-year GDP | Equivalent to 124.1%. Gross debt includes debt held by the public and intragovernmental holdings. The calculation uses Treasury’s underlying dollar figure before rounding the displayed input. [Treasury year-end debt observation](https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v2/accounting/od/debt_to_penny?filter=record_date:eq:2025-09-30) · [OMB Table 10.1](https://www.whitehouse.gov/wp-content/uploads/2026/04/hist10z1_fy2027.xlsx) |
| Interest-to-Revenue | 0.185 | ratio | Net interest outlays: 970,359 USD mm. Total budget receipts: 5,234,617 USD mm. | Net interest outlays ÷ total budget receipts | Equivalent to 18.5% of receipts. Both inputs use Treasury’s FY 2025 Combined Statement. [Net Interest, Outlays by Function](https://fiscal.treasury.gov/system/files/files/reports-statements/combined-statement/cs2025/2025-cs-final.pdf#page=21) · [Total Receipts, Receipts by Source](https://fiscal.treasury.gov/system/files/files/reports-statements/combined-statement/cs2025/2025-cs-final.pdf#page=19) |
| Dependency Ratio | Not computed (out of scope) | ratio | — | Non-working population ÷ working population | An age-based measure and an employment-based measure use different populations. The template leaves that choice open. |
| Pension Funding Ratio | Not computed (out of scope) | ratio | — | Pension assets ÷ pension obligations | Requires a defined set of pension plans and a common valuation basis. |

---

## B. Liquidity & Shock Absorption Ratios

| KPI | Value (FY) | Units | Inputs (FY) | Method / Formula | Notes |
|:---|---:|:---|:---|:---|:---|
| Foreign Reserves Coverage | Not computed (out of scope) | months | — | Official reserves ÷ average monthly imports | Requires a specified reserves measure, imports definition, and fiscal-year alignment. |
| Fiscal Buffer Ratio | Not computed (out of scope) | ratio | — | Emergency capacity ÷ short-term obligations or outlays | Requires a definition of emergency capacity and a time horizon for the denominator. |
| Supply Chain Resilience Index | Not computed (out of scope) | index | — | Composite of import dependency and concentration | Requires product coverage, a method for measuring concentration, and index weights. |

---

## C. Productivity & Efficiency Ratios

| KPI | Value (FY) | Units | Inputs (FY) | Method / Formula | Notes |
|:---|---:|:---|:---|:---|:---|
| GDP per Capita | 88,719 | USD per person | Nominal FY GDP: 30,322,847 USD mm. U.S. resident population on July 1, 2025: 341,784,857. | (GDP in USD mm × 1,000,000) ÷ resident population | Uses the July 1 point estimate as the template’s denominator proxy. The result is rounded to the nearest dollar. [OMB Table 10.1](https://www.whitehouse.gov/wp-content/uploads/2026/04/hist10z1_fy2027.xlsx) · [Census Vintage 2025 exact population](https://www.census.gov/newsroom/press-releases/2026/vintage-2025-pop-estimates.html) |
| Labor Participation Rate | Not computed (out of scope) | percent | — | 100 × civilian labor force ÷ civilian noninstitutional population age 16 and older | A fiscal-year figure requires a monthly aggregation method and a seasonal-adjustment convention. |
| Infrastructure ROI | Not computed (out of scope) | ratio | — | Output attributable to infrastructure ÷ infrastructure stock or spending | Requires a defined asset or spending base and a method to attribute output to infrastructure. |
| Education-to-Outcome Ratio | Not computed (out of scope) | ratio | — | Education spending ÷ outcome measure | Requires a specified outcome, population, spending scope, and period. |

---

## D. Trust & Legitimacy Ratios

| KPI | Value (FY) | Units | Inputs (FY) | Method / Formula | Notes |
|:---|---:|:---|:---|:---|:---|
| Institutional Trust Index | Not computed (out of scope) | index | — | Survey-based index | Requires a survey instrument, a definition of covered institutions, and an aggregation method. |
| Corruption Perception Index | Not computed (out of scope) | index | — | CPI score | The named composite falls outside the specified U.S. public primary-source set. |
| Rule of Law Index | Not computed (out of scope) | index | — | Index score | Requires selection of an index within the specified source scope. |
| Voter Participation Rate | Not computed (out of scope) | percent | — | 100 × ballots cast ÷ eligible or registered population | Turnout is measured by election. A fiscal-year figure requires a defined election set and denominator. |

---

## E. Risk & Resilience Ratios

| KPI | Value (FY) | Units | Inputs (FY) | Method / Formula | Notes |
|:---|---:|:---|:---|:---|:---|
| Health System Surge Capacity | Not computed (out of scope) | ratio | — | Capacity metric ÷ baseline demand metric | Requires a common capacity definition, such as staffed beds, and a matching demand baseline. |
| Disaster Preparedness Index | Not computed (out of scope) | index | — | Index score | Requires a specified preparedness index, geographic scope, and reference period. |
| Energy & Food Self-Sufficiency | Not computed (out of scope) | ratio | — | Domestic production ÷ domestic consumption | Requires a product scope and a method for combining food and energy into one measure. |
| Military Readiness Ratio | Not computed (out of scope) | ratio | — | Readiness metric ÷ requirement metric | Requires a common readiness definition, a requirement baseline, and public data for both. |

---

## Sources (all)

| Source | What it was used for |
|:---|:---|
| Treasury Fiscal Service — Debt to the Penny | September 30, 2025 `tot_pub_debt_out_amt` observation of $37,637,553,494,935.61. |
| GAO — FY 2025 and FY 2024 Schedules of Federal Debt | Corroborates the approximately $37.6 trillion gross federal debt and describes its coverage. |
| Treasury Fiscal Service — Combined Statement of Receipts, Outlays, and Balances, FY 2025 | Total Receipts on the receipts summary and Net Interest in the outlays-by-function summary. Both values are already in USD millions. |
| OMB — FY 2027 Budget, Historical Table 10.1 | FY 2025 nominal fiscal-year GDP of $30,322.847 billion in cell `B92`, converted to USD millions. |
| U.S. Census Bureau — Vintage 2025 Population Estimates | July 1, 2025 resident population of 341,784,857, used as the point-in-time denominator for GDP per capita. |

## Sources (with links)

| Source | Link |
|:---|:---|
| Treasury Fiscal Service — Debt to the Penny | [Dataset](https://fiscaldata.treasury.gov/datasets/debt-to-the-penny/) · [September 30, 2025 observation](https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v2/accounting/od/debt_to_penny?filter=record_date:eq:2025-09-30) |
| GAO — FY 2025 and FY 2024 Schedules of Federal Debt | [GAO-26-107908](https://www.gao.gov/products/gao-26-107908) |
| Treasury Fiscal Service — FY 2025 Combined Statement | [Receipts by Source, PDF page 19](https://fiscal.treasury.gov/system/files/files/reports-statements/combined-statement/cs2025/2025-cs-final.pdf#page=19) · [Outlays by Function, PDF page 21](https://fiscal.treasury.gov/system/files/files/reports-statements/combined-statement/cs2025/2025-cs-final.pdf#page=21) |
| OMB — FY 2027 Historical Tables | [Historical Tables landing page](https://www.whitehouse.gov/omb/information-resources/budget/historical-tables/) · [Table 10.1 workbook](https://www.whitehouse.gov/wp-content/uploads/2026/04/hist10z1_fy2027.xlsx) |
| Census Bureau — Vintage 2025 Population Estimates | [National population downloads](https://www.census.gov/data/datasets/time-series/demo/popest/2020s-national-total.html) · [Release with exact national total](https://www.census.gov/newsroom/press-releases/2026/vintage-2025-pop-estimates.html) |

<!--
## Appendix

| Version | Date (YYYY-MM-DD) | File Name |
|:---:|:---:|:---|
| 5 | 2026-02-15 | us_gov_fy2024_optionA_kpis_v5.md |
| 6 | 2026-11-21 | us_gov_fy2025_optionA_kpis_v6.md |

Federal fiscal year-end: 2025-09-30
Source verification date: 2026-11-21 (America/Chicago)
Change history: Updated the FY 2024 template to FY 2025 and recomputed the three in-scope indicators.

### Recreation prompt for FY 2025

Using the supplied KPI definitions, compute Option A KPIs for the U.S. Government FY 2025 using public primary sources. Use USD millions for monetary inputs where applicable. Use gross federal debt on September 30, 2025 from Treasury Debt to the Penny, nominal fiscal-year GDP from OMB FY 2027 Historical Table 10.1, FY 2025 total receipts and net interest outlays from Treasury’s FY 2025 Combined Statement, and the exact July 1, 2025 U.S. resident population from Census Vintage 2025. Calculate Debt-to-GDP and Interest-to-Revenue as ratios rounded to three decimal places. Calculate GDP per Capita in dollars per person rounded to the nearest dollar. Label the population estimate as a point-in-time denominator proxy. Mark all other KPIs “Not computed (out of scope)” when their scope or measurement convention is unspecified and explain the missing definition or data.

Create five sections in order: A. Solvency & Sustainability Ratios, B. Liquidity & Shock Absorption Ratios, C. Productivity & Efficiency Ratios, D. Trust & Legitimacy Ratios, and E. Risk & Resilience Ratios. Keep the template’s KPI names and use a raw GitHub-Flavored Markdown pipe table with alignment rows and the columns KPI, Value (FY), Units, Inputs (FY), Method / Formula, and Notes for each section. Include separate Sources (all) and Sources (with links) sections. Verify every input and calculation, and use a neutral analytical tone. Write the Markdown directly as plain text. Put the integer version, creation date, versioned filename, source verification date, and this prompt only in a hidden HTML comment at the end. The FY 2024 template was version 5, so save the FY 2025 update as us_gov_fy2025_optionA_kpis_v6.md and provide a download link.

### Exact prompt from the supplied FY 2024 template

Using the KPI definitions below, compute **Option A** KPIs for the **U.S. Government FY 2024** using a small set of public, primary sources (Treasury Financial Report / Fiscal Service, BEA/FRED, Census, BLS, CBO, etc.).  
Use USD millions for currency-based inputs/results where applicable.  
Where a KPI cannot be computed cleanly from authoritative public sources in scope, mark it as Not computed (out of scope) rather than inventing a proxy.  
Put the categories into their own unique sections: A. Solvency & Sustainability Ratios. B. Liquidity & Shock Absorption Ratios, C. Productivity & Efficiency Ratios, D. Trust & Legitimacy Ratios, and E. Risk & Resilience Ratios. Make sure each section contains their own header that contains the following fields: KPI, Value (FY), Units, Inputs (FY), Method / Formula, Notes.

If you do a search for facts or data, list all the sources in a section. If there are any sources with links, create a second section showing the sources and the links.

Maintain a neutral analytical tone.

Include the complete exact prompt in an appendix; wrap the appendix section in a comment block so it does not render in Markdown. Before the exact prompt, in the appendix, create a versioning system with an integer version number, date of document creation, and file name with the version number appended to the file name to keep track of documents. If the file version number does not exist for this specific file, start at 1. If you run into a version number in a document, update the version for this file by adding 1, update the date to today's date, and update the file name by appending the new version number to the document. Put the version information only in the hidden appendix.

Use only raw GitHub-Flavored Markdown pipe tables with alignment rows.
No ASCII tables. No conversion tools. Write the .md file as plain text.

Create an .MD file with the internal file name to download.
-->

## 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
