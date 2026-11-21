# U.S. Government Program-Level Expense Breakdown (Budget Outlays)

*(Mapped to the model national Chart of Accounts)*

**Period:** Fiscal year ended September 30, 2025  
**Units:** USD millions (outlays, current dollars)  
**Version:** v1.0  
**Issued:** 2026-11-21

---

## Statement — Outlays by Program (Budget Function)

The statement presents actual FY 2025 federal budget outlays by policy purpose, using the Office of Management and Budget’s budget function classification. The amounts use the federal budget’s accounting basis. [OMB Historical Table 3.1](https://www.whitehouse.gov/wp-content/uploads/2026/04/hist03z1_fy2027.xlsx) · [OMB notes on budget functions](https://www.govinfo.gov/content/pkg/BUDGET-2027-TAB/pdf/BUDGET-2027-TAB-1.pdf)

| CoA Code | Program / Function | Amount (USD mm) |
|---:|---|---:|
| 5110 | National Defense | 916,140 |
| 5120 | International Affairs | 45,171 |
| 5130 | General Science, Space, and Technology | 41,966 |
| 5140 | Administration of Justice | 83,146 |
| 5150 | General Government | 40,546 |
| 5210 | Health (non-Medicare) | 978,511 |
| 5215 | Medicare | 996,718 |
| 5220 | Social Security | 1,580,673 |
| 5230 | Income Security | 701,609 |
| 5240 | Veterans Benefits and Services | 377,163 |
| 5310 | Education, Training, Employment, and Social Services | 72,042 |
| 5410 | Transportation | 145,320 |
| 5420 | Community and Regional Development | 82,374 |
| 5510 | Natural Resources and Environment | 89,834 |
| 5520 | Energy | 20,765 |
| 5530 | Agriculture | 47,447 |
| 5540 | Commerce and Housing Credit | -28,131 |
| 5710 | Net Interest | 970,065 |
| 5990 | Undistributed offsetting receipts (contra-outlays) | -150,254 |
| | **Total (sum of listed functions)** | **7,011,105** |

---

## Notes on alignment with the model Chart of Accounts

1. **Program definition.** Each line corresponds to a federal budget function or the undistributed offsetting receipts line. OMB classifies activities by their primary purpose. The model label “Health (non-Medicare)” maps to OMB’s “Health” row, with Medicare on its own line. [OMB notes on budget functions](https://www.govinfo.gov/content/pkg/BUDGET-2027-TAB/pdf/BUDGET-2027-TAB-1.pdf)
2. **Model codes and signs.** The account codes and presentation order follow the supplied model. The Commerce and Housing Credit and undistributed offsetting receipts rows retain the negative signs published by OMB. Superfunction subtotals and on-budget/off-budget detail are omitted to avoid double counting. OMB displays dots for FY 2025 Allowances, so there is no amount to include for that line. [OMB Historical Table 3.1 workbook](https://www.whitehouse.gov/wp-content/uploads/2026/04/hist03z1_fy2027.xlsx)
3. **Reconciliation.** The 19 displayed rows sum to $7,011,105 million, which matches both OMB Historical Table 3.1 and Historical Table 1.1. The companion cash-flow statement uses Treasury’s published $7,010,000 million in budget outlays. The difference between the two published presentations is $1,105 million at their displayed precision. [OMB Historical Table 3.1](https://www.whitehouse.gov/wp-content/uploads/2026/04/hist03z1_fy2027.xlsx) · [OMB Historical Table 1.1](https://www.whitehouse.gov/wp-content/uploads/2026/04/hist01z1_fy2027.xlsx) · [Treasury cash-balance statement](https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes)

---

## Appendix — Sources and data provenance

### Primary source for all function amounts

Office of Management and Budget, *Historical Tables, Budget of the United States Government, Fiscal Year 2027*, Table 3.1, *Outlays by Superfunction and Function: 1940–2031*. Use worksheet `Table`, column `CJ` (2025), in the **In millions of dollars** section. The White House and GovInfo downloads contain the same workbook. [OMB Historical Tables](https://www.whitehouse.gov/omb/information-resources/budget/historical-tables/) · [White House workbook](https://www.whitehouse.gov/wp-content/uploads/2026/04/hist03z1_fy2027.xlsx) · [GovInfo catalog record](https://www.govinfo.gov/app/details/BUDGET-2027-TAB/BUDGET-2027-TAB-4-1) · [GovInfo workbook](https://www.govinfo.gov/content/pkg/BUDGET-2027-TAB/xls/BUDGET-2027-TAB-4-1.xlsx)

### Extraction map (FY 2025 column)

| Model CoA code | Source cell in worksheet `Table` |
|---:|---|
| 5110 | `CJ4` |
| 5120 | `CJ26` |
| 5130 | `CJ27` |
| 5140 | `CJ29` |
| 5150 | `CJ30` |
| 5210 | `CJ7` |
| 5215 | `CJ8` |
| 5220 | `CJ10` |
| 5230 | `CJ9` |
| 5240 | `CJ13` |
| 5310 | `CJ6` |
| 5410 | `CJ20` |
| 5420 | `CJ21` |
| 5510 | `CJ16` |
| 5520 | `CJ15` |
| 5530 | `CJ28` |
| 5540 | `CJ17` |
| 5710 | `CJ22` |
| 5990 | `CJ32` |
| Federal outlay total | `CJ35` |

<!--
Document version: v1.0
Fiscal year-end: 2025-09-30
Source edition: FY 2027 President’s Budget Historical Tables
Source edition issue date: 2026-04-03 (GovInfo)
Created, issued, and source-checked: 2026-11-21 (America/Chicago)
Change history: v1.0. Initial FY 2025 mapped budget outlays statement.

Prompt to recreate this document from scratch:
Create a downloadable Markdown document titled “U.S. Government Program-Level Expense Breakdown (Budget Outlays)” with the subtitle “Mapped to the model national Chart of Accounts” for the fiscal year ended September 30, 2025. Use the FY 2027 Budget edition of OMB Historical Table 3.1, available at https://www.whitehouse.gov/wp-content/uploads/2026/04/hist03z1_fy2027.xlsx or https://www.govinfo.gov/content/pkg/BUDGET-2027-TAB/xls/BUDGET-2027-TAB-4-1.xlsx. Read the FY 2025 actual amounts in worksheet Table, column CJ, under In millions of dollars. Preserve current-dollar amounts and source signs. Maintain the period, units, version and issue date block, and the three-column CoA Code, Program / Function, and Amount (USD mm) layout.

Use this model order and source row mapping: 5110 National Defense (4), 5120 International Affairs (26), 5130 General Science, Space, and Technology (27), 5140 Administration of Justice (29), 5150 General Government (30), 5210 Health (non-Medicare) (7), 5215 Medicare (8), 5220 Social Security (10), 5230 Income Security (9), 5240 Veterans Benefits and Services (13), 5310 Education, Training, Employment, and Social Services (6), 5410 Transportation (20), 5420 Community and Regional Development (21), 5510 Natural Resources and Environment (16), 5520 Energy (15), 5530 Agriculture (28), 5540 Commerce and Housing Credit (17), 5710 Net Interest (22), and 5990 Undistributed offsetting receipts (contra-outlays) (32). Leave the total uncoded. Exclude superfunction subtotals, on-budget/off-budget detail, and the Allowances row when it has no FY 2025 amount.

Verify the 19 listed rows sum to the OMB total in CJ35 and cross-check it against FY 2027 Budget Historical Table 1.1. Explain that the figures are budget outlays by function and that the model chart codes are a mapping overlay. Keep OMB’s total when comparing with Treasury’s cash-balance statement, and document any difference using the published amounts. Include a source appendix with the landing page, direct downloads, and cell references. End with a hidden HTML comment containing version, fiscal year-end, source edition and issue date, creation and review dates, change history, and this recreation prompt.
-->


## 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
