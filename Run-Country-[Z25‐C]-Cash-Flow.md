# U.S. Government Cash-Flow Statement (Mapped to Model National Chart of Accounts)

**Period:** Fiscal year ended September 30, 2025  
**Units:** USD millions  
**Version:** v1.0  
**Issued:** 2026-11-21

---

## Statement of Cash Flows

*Treasury’s budget-to-cash reconciliation, presented in the model chart of accounts under operating, investing, financing, and other reconciling activities.* [Treasury cash-balance statement](https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes)

### Cash flows from operating activities

| CoA Code | Line item | Amount (USD mm) |
|---:|---|---:|
| 4xxx | Total budget receipts | 5,234,600 |
| 5xxx | Total budget outlays | -7,010,000 |
| 5xxx | Net cash from budget activities (budget deficit) | -1,775,400 |
| 5xxx | Adjustments for non-cash outlays included in the budget | 895,100 |
| 5xxx | Cash interest paid (non-budget federal debt activity) | -608,300 |
| | **Net cash from operating activities** | **-1,488,600** |

### Cash flows from investing activities

| CoA Code | Line item | Amount (USD mm) |
|---:|---|---:|
| 1150/1165 | Loan disbursements and default payments | -276,900 |
| 4200 | Fees | 24,200 |
| 1150 | Principal and interest repayments | 128,800 |
| 1150 | Other collections on defaulted loans and sale of foreclosed property | 6,300 |
| 1140 | Special purpose vehicle disbursements | -200 |
| 1140 | Repayments of special purpose vehicle investments | 3,000 |
| | **Net cash from investing activities** | **-114,800** |

### Cash flows from financing activities

| CoA Code | Line item | Amount (USD mm) |
|---:|---|---:|
| 2210 | Borrowings (Treasury securities issued) | 30,689,100 |
| 2210 | Repayments (Treasury securities retired) | -28,795,900 |
| 2210 | Discount / premium (net) | -329,700 |
| | **Net cash from financing activities** | **1,563,500** |

### Other reconciling cash-flow items

| CoA Code | Line item | Amount (USD mm) |
|---:|---|---:|
| 1140 | Allocations of Special Drawing Rights | 1,700 |
| 7xxx | All other reconciling items | 48,200 |
| | **Net cash from other items** | **49,900** |

### Net change in cash and other monetary assets

Cash and other monetary assets **increased by $10,000 million** during FY 2025. [Treasury cash-balance statement](https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes)

### Reconciliation of cash balances

| CoA Code | Line item | Amount (USD mm) |
|---:|---|---:|
| 1100 | Beginning cash and other monetary assets | 1,177,700 |
| 1100 | Net change in cash and other monetary assets | 10,000 |
| 1100 | **Ending cash and other monetary assets** | **1,187,700** |

---

## Notes on mapping and totals

1. Treasury’s statement reconciles the budget deficit to the change in cash and other monetary assets. This document applies the supplied model’s operating, investing, financing, and other categories. It assigns special purpose vehicle disbursements to account 1140, the same model account as repayments of those investments. [Treasury cash-balance statement](https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes)
2. All amounts come from the 2025 column and are converted from USD billions to USD millions by multiplying by 1,000. The model operating subtotal uses the budget deficit once, then adds the non-cash adjustments and subtracts the cash interest paid. The other three mapped subtotals match the corresponding Treasury subtotals for loan financing account activity, financing federal debt, and other items. [FY 2025 Financial Statements, printed page 64](https://fiscal.treasury.gov/system/files/2026-03/financial-statements-2025.pdf#page=13)
3. The mapped sections reconcile as follows in USD millions. Operating (−1,488,600) + investing (−114,800) + financing (1,563,500) + other (49,900) = 10,000. Adding the increase to the beginning balance of 1,177,700 gives the ending balance of 1,187,700, which also matches account 1100 in the FY 2025 balance sheet. Treasury’s balance includes cash and other monetary assets such as international monetary assets, foreign currency, gold, and silver. [Treasury cash-balance statement](https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes) · [Treasury Balance Sheets](https://fiscal.treasury.gov/accounting/us-financial-report/balance-sheets) · [Note 2 — Cash and Other Monetary Assets](https://fiscal.treasury.gov/system/files/2026-04/2025-note-2-financial-statements.pdf)

---

## Appendix — Sources and data provenance

### Primary source

Every published amount comes from the **2025 column** of the U.S. Treasury Bureau of the Fiscal Service’s *Statements of Changes in Cash Balance from Budget and Other Activities*. [Treasury web table](https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes) · [Official PDF, printed page 64](https://fiscal.treasury.gov/system/files/2026-03/financial-statements-2025.pdf#page=13) · [Full FY 2025 Financial Report](https://fiscal.treasury.gov/accounting/us-financial-report/2025-report) · [Treasury Fiscal Data downloads](https://fiscaldata.treasury.gov/datasets/u-s-government-financial-report/)

### Figure extraction map (2025 column)

| Mapped section | Source rows and calculation |
|---|---|
| Operating | Use budget receipts, outlays, and the deficit from the budget-activity block, the total adjustment for non-cash outlays, and the interest paid row. Calculate operating cash flow as the deficit plus the non-cash adjustments and the signed interest payment. [Treasury table](https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes) |
| Investing | Use all six rows for non-budget loan financing account activity, from disbursements and default payments through special purpose vehicle repayments. The mapped total matches the published subtotal. [Treasury table](https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes) |
| Financing | Use the borrowings, repayments, and discount or premium rows in the federal debt financing block. The mapped total matches the published subtotal. [Treasury table](https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes) |
| Other reconciling items | Use allocations of special drawing rights and the remaining reconciling items. The mapped total matches Treasury’s total for this block. [Treasury table](https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes) |
| Net change and cash balances | Use the final three rows of the Treasury cash-balance statement. Verify the beginning and ending balances against the corresponding 2024 and 2025 balance-sheet amounts. [Treasury cash-balance statement](https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes) · [Treasury Balance Sheets](https://fiscal.treasury.gov/accounting/us-financial-report/balance-sheets) |

<!--
Document version: v1.0
Fiscal year-end: 2025-09-30
Treasury Fiscal Data release date for FY 2025 figures: 2026-03-19
Created, issued, and source-checked: 2026-11-21 (America/Chicago)
Change history: v1.0. Initial FY 2025 mapped cash-flow statement.

Prompt to recreate this document from scratch:
Create a downloadable Markdown file titled “U.S. Government Cash-Flow Statement (Mapped to Model National Chart of Accounts)” for the fiscal year ended September 30, 2025. Use Treasury’s 2025 column in the Statements of Changes in Cash Balance from Budget and Other Activities at https://fiscal.treasury.gov/accounting/us-financial-report/statements-of-changes and cross-check the financial statements PDF at https://fiscal.treasury.gov/system/files/2026-03/financial-statements-2025.pdf#page=13. Convert USD billions to USD millions by multiplying by 1,000, preserving published precision and signs. Include the period, units, version, and issue date.

Use the model chart of accounts. Operating: 4xxx for budget receipts, 5xxx for outlays, deficit, adjustments for non-cash outlays, and non-budget cash interest. Use the deficit once when calculating the operating subtotal. Investing: 1150/1165 for loan disbursements and default payments, 4200 for fees, 1150 for principal and interest repayments and other loan collections, and 1140 for special purpose vehicle disbursements and repayments. Financing: 2210 for borrowings, repayments, and discount or premium. Other reconciling items: 1140 for allocations of special drawing rights and 7xxx for all other reconciling items. Use account 1100 for beginning balance, change, and ending balance. Use Treasury’s terminology “cash and other monetary assets.”

Verify that operating, investing, financing, and other subtotals sum to Treasury’s published net change. Add the net change to the beginning balance and check the outcome against the ending balance and the Treasury balance sheet. Explain the model reclassification, and include an appendix linking every figure or group to the official statement and relevant notes. End with a hidden HTML comment containing version, fiscal year-end, Treasury release date, creation and verification dates, change history, and this recreation prompt.
-->



## 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
