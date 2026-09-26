
# Appendix — Conversion from Government CoA 
## To a Standard Business / Corporate CoA Using Numeric Account Ranges

Version: v1.3  
Issued: 2026-02-10  

This appendix is suitable for ERP configuration, IPO data rooms, and forward‑looking financial modeling.

---

## 1. Reference: Government Chart of Accounts Ranges

| Government CoA Range | Meaning | Notes |
|---:|---|---|
| 1xxx | Budgetary & appropriation control | Legal authority, commitments, obligations |
| 2xxx | Cash & treasury control | Treasury Single Account, bank accounts |
| 3xxx | Clearing & inter-entity accounts | Consolidation, eliminations, suspense |
| 4xxx | Revenues | GFSM 11–15 |
| 5xxx | Expenses | GFSM 21–28 |
| 6xxx | Nonfinancial assets | GFSM 31x |
| 7xxx | Financial assets | GFSM 32x–34x |
| 8xxx | Liabilities | GFSM 35x–36x |
| 9xxx | Equity / net assets | IPSAS equity; GFSM net worth |

---

## 2. Reference: Standard Business CoA Ranges

| Business CoA Range | Meaning |
|---:|---|
| 1xxx | Assets |
| 2xxx | Liabilities |
| 3xxx | Equity |
| 4xxx | Revenue |
| 5xxx | Cost of sales / operating expenses |
| 6xxx | Operating expenses (SG&A, D&A) |
| 7xxx | Finance income / expense & other |
| 8xxx | Non-operating / exceptional |
| 9xxx | Statistical / memorandum (optional) |

---

## 3. High-Level Range Mapping

| Government CoA Range | Business CoA Range | Notes |
|---:|---:|---|
| 1xxx | Not used | Budgetary control only |
| 2xxx | 1xxx | Cash & cash equivalents |
| 3xxx | 9xxx | Clearing, eliminated on consolidation |
| 4xxx | 4xxx | Revenue / other income |
| 5xxx | 5xxx–7xxx | Costs and finance items |
| 6xxx | 1xxx | Nonfinancial assets |
| 7xxx | 1xxx | Financial assets |
| 8xxx | 2xxx | Liabilities |
| 9xxx | 3xxx | Equity |

---

## 4. Revenue Conversion (Government 4xxx)

| Government CoA | Business CoA | Government Label | Business Meaning |
|---|---:|---|---|
| 41xx | Excluded | Taxes | Not revenue |
| 42xx | Excluded | Social contributions | Not revenue |
| 43xx | 47xx | Grants received | Other income |
| 44xx | 41xx–44xx | Sales of goods & services | Operating revenue |
| 45xx | 47xx | Property income | Interest/dividends |
| 46xx | 47xx | Other revenue | Miscellaneous income |

---

## 5. Expense Conversion (Government 5xxx)

| Government CoA | Business CoA | Government Label | Business Meaning |
|---|---:|---|---|
| 51xx | 61xx | Compensation | Payroll & benefits |
| 52xx | 51xx–52xx | Goods & services | COGS / operating costs |
| 53xx | 63xx | Depreciation | Depreciation & amortization |
| 54xx | 71xx | Interest | Finance costs |
| 55xx | 78xx | Subsidies | Non-operating expense |
| 56xx | 78xx | Grants | Non-operating expense |
| 57xx | Excluded | Social benefits | Redistribution |
| 58xx | 62xx | Other expense | SG&A |

---

## 6. Nonfinancial Asset Conversion (Government 6xxx)

| Government CoA | Business CoA | Government Label | Business Meaning |
|---|---:|---|---|
| 61xx | 11xx | Fixed assets | Property, plant & equipment |
| 62xx | 12xx | Inventories | Inventories |
| 63xx | 13xx | Valuables | Other assets |
| 64xx | 14xx | Nonproduced assets | Land & intangibles |

---

## 7. Financial Asset Conversion (Government 7xxx)

| Government CoA | Business CoA | Government Label | Business Meaning |
|---|---:|---|---|
| 71xx | 10xx | Currency & deposits | Cash |
| 72xx | 15xx | Debt securities | Investments |
| 73xx | 16xx | Loans | Loans receivable |
| 74xx | 17xx | Equity investments | Subsidiaries / associates |
| 75xx | 18xx | Pension assets | Pension assets |
| 76xx | 19xx | Trade receivables | Accounts receivable |

---

## 8. Liability Conversion (Government 8xxx)

| Government CoA | Business CoA | Government Label | Business Meaning |
|---|---:|---|---|
| 81xx | 21xx | Currency & deposits | Customer deposits |
| 82xx | 22xx | Debt securities | Bonds payable |
| 83xx | 23xx | Loans | Loans & borrowings |
| 84xx | 24xx | Pension obligations | Pension liabilities |
| 85xx | 25xx | Trade payables | Accounts payable |
| 86xx | 26xx | Other liabilities | Provisions & accruals |

---

## 9. Equity Conversion (Government 9xxx)

| Government CoA | Business CoA | Government Label | Business Meaning |
|---|---:|---|---|
| 91xx | 31xx | Accumulated surplus | Retained earnings |
| 92xx | 32xx | Revaluation reserve | Revaluation reserve |
| 93xx | 33xx | Actuarial gains/losses | OCI reserve |
| 94xx | 34xx | Capital contributed | Share capital / APIC |
| 99xx | 39xx | Net worth balancing | Total equity |

---

## 10. Explicit Exclusions in Business Reporting

| Government CoA | Reason |
|---|---|
| 1xxx | Budgetary control (legal, not economic) |
| 41xx–42xx | Compulsory levies, not revenue |
| 57xx | Redistribution, not business expense |
| 3xxx (net) | Internal eliminations |

---

## 11. Implementation Guidance

1. Maintain the government CoA as the system of record  
2. Apply numeric mapping in the reporting or consolidation layer  
3. Lock mappings before IPO or financing  
4. Restate historical comparatives consistently  
5. Document the bridge in accounting policy notes  

---

Closing note:  
This version adds front-loaded clarity on government account ranges and uses clean numeric mappings throughout, making the appendix suitable for legislation, accounting manuals, ERP design, and investor-facing documentation.



## 
### 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

Stop using your energy to worry. <br/>
Use your energy to believe, create, love, grow, glow, manifest, and heal. <br/>
**- Unknown** <br/>


##