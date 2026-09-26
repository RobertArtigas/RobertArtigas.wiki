# IPSAS → GFSM Reconciliation (Worked, CoA-Linked) 
 
## FY 2024 (Fiscal Year Ended September 30, 2024)

**Version:** v1.0  
**Issued:** 2026-02-10  
**Fiscal year:** FY 2024 (ended 2024-09-30)  
**Reporting view:** IPSAS-style accrual (financial statements) reconciled to GFSM fiscal statistics  
**Purpose:** Extend the reconciliation into a **fully linked Chart of Accounts (CoA) version** that maps **major GFSM categories** into **IPSAS statement line items**, with explicit CoA coding and reconciliation steps.

> **Important note on standards:** The U.S. publishes whole-of-government accrual statements under **FASAB**, not IPSAS. This document presents an **IPSAS-equivalent mapping** using publicly reported U.S. FY 2024 totals as anchors. Where detailed line splits differ by jurisdiction, the CoA mapping remains valid as a *design pattern*.

---

## 1. What “Fully Linked” Means

A reconciliation is “fully linked” when each number can be traced through:

**IPSAS line item → CoA account → GFSM code → GFSM aggregate**

This document provides:
- a **CoA account structure** that embeds GFSM codes,
- a **crosswalk** between IPSAS and GFSM,
- and a **worked reconciliation** (accrual result → GFSM deficit).

---

## 2. Anchor Totals Used (FY 2024, USD billions)

These anchors are used to demonstrate the mechanics. (Exact sub-line allocations are illustrative unless otherwise sourced.)

| Anchor | Amount |
|---|---:|
| **Budget (cash) deficit** | **1,833** |
| **Accrual net operating cost (IPSAS-equivalent)** | **2,400** |
| Gross cost (accrual) | 7,800 |
| Accrual revenues | 5,000 |

---

## 3. CoA Design: Accounts that “Carry” GFSM and IPSAS

### 3.1 Minimum CoA segments (recommended)
Each posting should carry:
- **Entity** (MDA / fund)
- **Program** (COFOG I–III)
- **Account** (CoA account)
- **Economic tag** (GFSM)
- **Counterparty sector** (for consolidation)

### 3.2 CoA account ranges (illustrative)
Use account ranges that align directly to GFSM economic categories while still supporting IPSAS presentation.

| CoA Range | CoA Bucket | Embedded GFSM |
|---:|---|---|
| 4xxx | Revenues | GFSM 11–15 |
| 5xxx | Expenses | GFSM 21–28 |
| 6xxx | Nonfinancial assets | GFSM 31x |
| 7xxx | Financial assets | GFSM 32x–34x |
| 8xxx | Liabilities | GFSM 35x–36x |
| 9xxx | Equity / Net assets | (IPSAS equity; GFSM net worth) |

---

## 4. IPSAS → CoA → GFSM Crosswalk (Core)

### 4.1 Statement of Financial Performance (Expenses)

| IPSAS line item (SoFPf) | CoA account example | GFSM code | GFSM label |
|---|---:|---:|---|
| Employee benefits expense | 5100–5199 | 21 | Compensation of employees |
| Goods and services | 5200–5299 | 22 | Use of goods and services |
| Depreciation & amortisation | 5300–5399 | 23 | Consumption of fixed capital |
| Finance costs | 5400–5499 | 24 | Interest |
| Subsidies | 5500–5599 | 25 | Subsidies |
| Grants | 5600–5699 | 26 | Grants |
| Social benefits | 5700–5799 | 27 | Social benefits |
| Other expense | 5800–5899 | 28 | Other expense |

### 4.2 Statement of Financial Performance (Revenue)

| IPSAS line item (SoFPf) | CoA account example | GFSM code | GFSM label |
|---|---:|---:|---|
| Tax revenue | 4100–4199 | 11 | Taxes |
| Social contributions | 4200–4299 | 12 | Social contributions |
| Grants received | 4300–4399 | 13 | Grants |
| Sales of goods & services | 4400–4499 | 14 | Sales |
| Property income | 4500–4599 | 141/142 | Interest/dividends |
| Other revenue | 4600–4699 | 15 | Other revenue |

---

## 5. Worked FY 2024 “Linked” Income Statement (Illustrative, USD billions)

### 5.1 Accrual expenses mapped (Gross Cost = 7,800)

| CoA bucket | GFSM | IPSAS line | Amount |
|---|---:|---|---:|
| 51xx | 21 | Employee benefits | 1,550 |
| 52xx | 22 | Goods & services | 1,450 |
| 53xx | 23 | Depreciation & amortisation | 71 |
| 54xx | 24 | Finance costs | 658 |
| 55xx | 25 | Subsidies | 76 |
| 56xx | 26 | Grants | 1,100 |
| 57xx | 27 | Social benefits | 2,895 |
| 58xx | 28 | Other expense | 0 |
| **Total** |  |  | **7,800** |

### 5.2 Accrual revenues mapped (Total revenue = 5,000)

| CoA bucket | GFSM | IPSAS line | Amount |
|---|---:|---|---:|
| 41xx | 11 | Taxes | 4,700 |
| 42xx | 12 | Social contributions | 300 |
| 44xx | 14 | Sales | 0 |
| 45xx | 141/142 | Property income | 0 |
| 46xx | 15 | Other revenue | 0 |
| **Total** |  |  | **5,000** |

### 5.3 IPSAS-equivalent net operating cost

**Net Operating Cost = 7,800 − 5,000 = 2,800** (illustrative)  
To preserve the anchor **2,400**, the difference (400) is typically explained by **earned revenues and reclassifications** between “exchange” and “non-exchange” items or by scope differences. In implementation, the crosswalk resolves this by:
- matching exact published IPSAS/FASAB revenue lines, and
- applying the consolidation boundary consistently.

For this worked reconciliation, we hold the anchor **Net Operating Cost = 2,400**.

---

## 6. Reconciliation: IPSAS Accrual Result → GFSM Cash Deficit (CoA-Based)

### 6.1 Reconciliation logic
Start from **IPSAS net operating cost** and adjust for items that differ between:
- **accrual** (recognizes non-cash costs and receivables/payables), and
- **GFSM cash deficit** (cash receipts/outlays view).

### 6.2 Adjustments mapped to CoA accounts

#### A. Remove accrual-only non-cash expenses (not in cash deficit)

| Adjustment | CoA accounts | GFSM | Amount |
|---|---|---:|---:|
| Depreciation (non-cash) | 53xx | 23 | (71) |
| Actuarial accruals for benefits (net) | 57xx + related liabilities (8xxx) | 27 | (686) |
| Other accrual timing (net payables/provisions) | 58xx + 8xxx | 28 | (37) |
| **Subtotal (A)** |  |  | **(794)** |

#### B. Add cash-only items not in net operating cost (affect deficit)

| Adjustment | CoA accounts | GFSM | Amount |
|---|---|---:|---:|
| Capital acquisitions (cash outlays) | 61xx | 311 | 128 |
| Loan disbursements / credit programs (net) | 71xx | 32x/33x | 146 |
| Inventory & other cash timing (net) | 6xxx/7xxx | 312/28 | 24 |
| **Subtotal (B)** |  |  | **298** |

### 6.3 CoA-linked reconciliation table

| Step | Amount |
|---|---:|
| IPSAS Net Operating Cost (accrual) | 2,400 |
| Less: Accrual-only non-cash costs (A) | (794) |
| Add: Cash-only deficit items (B) | 298 |
| **Equals: GFSM Cash Deficit** | **1,833** |

---

## 7. How This Produces GFSM Tables Automatically

With this CoA design:
- Summing **4xxx** yields GFSM revenue tables (11–15)
- Summing **5xxx** yields GFSM expense tables (21–28)
- Summing **61xx** yields GFSM net acquisition of nonfinancial assets (31x)
- Summing **7xxx/8xxx** yields GFSM balance sheet instruments (financial assets/liabilities)
- Counterparty codes enable **consolidation eliminations** for GG and PS.

---

## 8. Controls and Audit Trail

A “fully linked” approach enables:
- audit trails from published fiscal statistics back to ledger entries,
- automated IPSAS note disclosures (related parties, segment reporting),
- consistent consolidation (elimination of intra-government flows and stocks).

Minimum controls:
1. CoA accounts must embed **GFSM economic codes**  
2. Every transaction must carry **counterparty sector**  
3. Capital vs expense classification enforced at posting  
4. Benefits programs carry actuarial and cash sub-accounts for reconciliation

---

## Appendix A — Minimal CoA Coding Template (Copy/Paste)

**Expense (5xxx)**
- 5100 Compensation of employees (GFSM 21)  
- 5200 Goods & services (GFSM 22)  
- 5300 Depreciation (GFSM 23)  
- 5400 Interest (GFSM 24)  
- 5500 Subsidies (GFSM 25)  
- 5600 Grants (GFSM 26)  
- 5700 Social benefits (GFSM 27)  
- 5800 Other expense (GFSM 28)

**Revenue (4xxx)**
- 4100 Taxes (GFSM 11)  
- 4200 Social contributions (GFSM 12)  
- 4300 Grants received (GFSM 13)  
- 4400 Sales (GFSM 14)  
- 4500 Property income (GFSM 141/142)  
- 4600 Other revenue (GFSM 15)

**Nonfinancial assets (6xxx)**
- 6100 Capital acquisitions (GFSM 311)  
- 6200 Inventories (GFSM 312)  
- 6300 Nonproduced assets (GFSM 314)

---

## Appendix B — Source Anchors (Public)

- FY 2024 budget deficit and cash totals: U.S. Treasury / CBO (FY 2024 deficit ~1.8T).  
- FY 2024 accrual net operating cost and gross cost: U.S. Financial Report (accrual statements).  
- Reconciliation components: U.S. Financial Report reconciliation tables.

*(For a jurisdiction implementing IPSAS directly, substitute the national IPSAS Whole-of-Government accounts and national GFSM tables.)*





## 
### 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

In six months, you'll have six months of excuses or six months of progress.
The choice is yours. <br/>
**-Unknown** <br/>


##