## Banking Institution Health Metrics and Verification Framework

**Version:** 1.0  
**Date:** 2026-09-20  
**Scope:** U.S. commercial banks, savings associations, and bank holding companies, with Basel references where useful

## Purpose

This handbook explains the major categories, ratios, calculations, and source documents used to assess a banking institution. It is designed for analysts, investors, lenders, directors, due-diligence teams, and researchers who need to know:

- what each risk category measures;
- how the principal ratios are calculated;
- where reported values can be verified online;
- which important items normally require a direct request to the bank; and
- which public institutions supervise individual banks and monitor the banking sector.

This is an analytical framework, not investment advice, a credit rating, or a substitute for supervisory examination. Regulatory definitions and filing requirements vary by charter, size, complexity, reporting date, and jurisdiction.

---

## 1. Define the Entity Before Calculating Anything

A bank subsidiary and its holding company are different legal and reporting entities. Never combine numerators from one with denominators from the other.

| Entity | Primary public report | Main verification source |
|---|---|---|
| FDIC-insured bank or savings association | FFIEC 031, 041, or 051 Call Report | [FFIEC Central Data Repository](https://cdr.ffiec.gov/public/ManageFacsimiles.aspx), [FDIC BankFind Suite](https://banks.data.fdic.gov/bankfind-suite/financialreporting) |
| Bank holding company, savings and loan holding company, or U.S. intermediate holding company | FR Y-9C, or FR Y-9SP for qualifying smaller companies | [Federal Reserve FR Y-9C forms and instructions](https://www.federalreserve.gov/apps/reportingforms/Report/Index/FR_Y-9C) |
| Publicly traded banking organization | Form 10-K, Form 10-Q, Form 8-K, proxy statement, earnings supplement | [SEC EDGAR](https://www.sec.gov/search-filings), [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) |
| Large or internationally active banking organization | Regulatory-capital, liquidity, Pillar 3, and stress-test disclosures | Bank investor-relations site, [Federal Reserve stress tests](https://www.federalreserve.gov/supervisionreg/stress-tests-capital-planning.htm), [Basel disclosure framework](https://www.bis.org/committees/bcbs/basel-framework/standard/dis?allChapters=true) |

For each calculation, record the entity, reporting period, units, quarterly-versus-year-to-date convention, annualization method, average-balance method, and source line items.

---

# Health and Risk Categories

## 2. Capital Adequacy

### What it measures

Capital adequacy measures the institution's capacity to absorb unexpected losses while remaining solvent and continuing to serve customers. Risk-based ratios adjust the denominator for asset and off-balance-sheet risk; leverage ratios provide a non-risk-weighted backstop.

| Metric | Calculation | Interpretation | Public verification |
|---|---|---|---|
| CET1 ratio | Common Equity Tier 1 capital / Risk-weighted assets | Highest-quality going-concern loss-absorbing capital | Call Report Schedule RC-R; FR Y-9C Schedule HC-R; regulatory-capital disclosure |
| Tier 1 capital ratio | Tier 1 capital / Risk-weighted assets | CET1 plus eligible Additional Tier 1 instruments | RC-R; HC-R |
| Total capital ratio | Total regulatory capital / Risk-weighted assets | Tier 1 plus eligible Tier 2 capital | RC-R; HC-R |
| U.S. Tier 1 leverage ratio | Tier 1 capital / Average total consolidated assets, subject to regulatory adjustments | Simple balance-sheet leverage backstop | RC-R; HC-R |
| Supplementary leverage ratio, where applicable | Tier 1 capital / Total leverage exposure | Broader exposure measure including specified off-balance-sheet items | HC-R or Pillar 3/regulatory-capital disclosure |
| Tangible common equity ratio | Tangible common equity / Tangible assets | Non-regulatory common-equity buffer excluding goodwill and other intangibles | Calculate from Call Report, 10-K, or earnings supplement; definitions vary |

The Basel leverage ratio is not simply Tier 1 capital divided by total assets: its exposure measure also includes derivatives, securities-financing transactions, and off-balance-sheet exposures. See the [Basel leverage-ratio calculation](https://www.bis.org/basel_framework/chapter/LEV/20.htm) and [Basel definition of capital](https://www.bis.org/committees/bcbs/basel-framework/standard/cap?allChapters=true).

### Key cautions

- Compare reported ratios with the institution's applicable minimums, buffers, stress capital buffer, and any G-SIB surcharge—not with one universal threshold.
- Risk-weighted ratios can look strong while absolute leverage, concentration, or interest-rate risk is high.
- Capital at the holding company may not be freely transferable to an insured bank subsidiary.

## 3. Asset Quality

### What it measures

Asset quality measures how much of the loan and investment portfolio is impaired, delinquent, criticized, concentrated, or likely to generate losses. Trends, underwriting vintage, collateral coverage, and migration into worse risk grades matter more than one quarter's level.

| Metric | Calculation | Interpretation | Public verification |
|---|---|---|---|
| Nonperforming loan ratio | Nonaccrual loans plus loans 90+ days past due and still accruing / Gross loans and leases | Current volume of seriously troubled loans | Call Report Schedules RC-C and RC-N; UBPR asset-quality pages |
| Early-stage delinquency ratio | Loans 30–89 days past due / Gross loans | Potential pipeline into nonperformance | RC-N; bank disclosures may provide portfolio detail |
| Net charge-off ratio | Annualized net charge-offs / Average loans and leases | Realized credit loss rate | Call Report Schedule RI-B and average loans; UBPR |
| ACL-to-loans ratio | Allowance for credit losses on loans and leases / Gross loans and leases | Reserve buffer relative to portfolio size | Call Report balance sheet, RC-C, and RI-B; bank earnings supplement |
| ACL coverage of nonperforming loans | ACL on loans and leases / Nonperforming loans | Reserve coverage of currently identified problem loans | Call Report balance sheet, RI-B, RC-N, and RC-C |
| Texas ratio | Nonperforming assets plus other real estate owned / Tangible common equity plus applicable loan-loss reserves | Pressure of problem assets on tangible loss-absorbing resources | Derived from Call Report or FDIC data; define components explicitly |
| Classified-assets ratio | Classified assets / Tier 1 capital plus ACL, or another declared denominator | Internal severity of substandard, doubtful, and loss classifications | Usually confidential; request from bank |

### Key cautions

- “NPL” is not perfectly standardized across banks; publish the exact definition.
- ACL is based on expected-credit-loss estimates and management assumptions. A high reserve may signal prudence, risk, or both.
- Classified and criticized assets are generally more informative than public nonaccrual figures but are usually not public.

## 4. Earnings Quality

### What it measures

Earnings quality measures whether recurring operations generate enough income to build capital, fund growth, absorb credit costs, and cover operating expenses. Sustainable, diversified earnings are stronger than gains driven by reserve releases, securities sales, one-time items, or unusually low funding costs.

| Metric | Calculation | Interpretation | Public verification |
|---|---|---|---|
| Return on average assets (ROAA) | Annualized net income / Average total assets | Overall profitability per dollar of assets | Call Report Schedules RI and RC-K; UBPR; 10-K/10-Q |
| Return on average equity (ROAE) | Annualized net income / Average equity | Profitability relative to accounting equity | Call Report RI and RC-K; 10-K/10-Q |
| Net interest margin (NIM) | Annualized tax-equivalent or reported net interest income / Average earning assets | Profitability of interest-earning intermediation | UBPR; 10-K/10-Q; earnings supplement |
| Efficiency ratio | Noninterest expense / Net interest income plus noninterest income, with stated adjustments | Cost required to generate revenue; lower is generally better | Call Report RI; earnings supplement |
| Pre-provision net revenue (PPNR) | Net interest income plus noninterest income minus noninterest expense, with stated adjustments | Earnings available before credit provisions and taxes | Call Report RI; FR Y-9C HI; stress-test disclosures |
| Provision coverage | PPNR / Provision for credit losses | Ability of recurring pre-provision earnings to absorb credit costs | Derived from RI or HI |
| Revenue concentration | Largest recurring revenue source / Total revenue | Dependence on a single business line | Segment disclosures; often requires bank data |

### Key cautions

- State whether ratios are annualized and whether averages use two-point, five-quarter, or daily balances.
- Banks use different efficiency-ratio and PPNR adjustments. Reconcile management's non-GAAP measure to GAAP.
- ROE can rise because equity is thin; review it with capital and leverage.

## 5. Liquidity and Funding Risk

### What it measures

Liquidity risk is the danger that the bank cannot meet withdrawals, collateral calls, loan commitments, or other obligations when due without unacceptable losses. Funding risk also asks whether the liability base is stable, diversified, and affordable.

| Metric | Calculation | Interpretation | Public verification |
|---|---|---|---|
| Loan-to-deposit ratio | Net or gross loans, as defined / Deposits | Degree to which deposits fund loans | Call Report RC-C and RC-E; BankFind; UBPR |
| Cash-to-assets ratio | Cash and balances due from depository institutions / Total assets | Immediate cash buffer | Call Report RC-A and RC |
| Liquid-assets ratio | Unencumbered cash plus eligible marketable securities / Total assets or short-term liabilities | Readily monetizable buffer | Public estimate from RC, RC-A, and RC-B; true unencumbered amount may require bank data |
| Wholesale-funding dependence | Short-term wholesale funding minus short-term investments / Long-term assets, or another declared formula | Dependence on rate-sensitive market funding | UBPR provides standardized measures; Call Report components available publicly |
| Liquidity Coverage Ratio | High-quality liquid assets / 30-day net cash outflows | Ability to survive a severe 30-day liquidity stress | Public for covered firms through regulatory disclosure; [Basel LCR framework](https://www.bis.org/committees/bcbs/basel-framework/standard/lcr?allChapters=true) |
| Net Stable Funding Ratio | Available stable funding / Required stable funding | Structural funding resilience over a one-year horizon | Public for covered firms; [Basel NSFR framework](https://www.bis.org/committees/bcbs/basel-framework/standard/nsf?allChapters=true) |
| Available borrowing capacity | Immediately available secured and unsecured capacity after collateral haircuts | Contingent liquidity buffer | Usually request from bank; public filings may summarize |

### Key cautions

- LCR and NSFR are not required of every bank.
- Securities are not fully liquid if pledged, operationally unavailable, underwater, or subject to large haircuts.
- Deposit outflow assumptions, collateral readiness, and same-day operational capacity are usually not visible in public filings.

## 6. Credit Risk and Concentration

### What it measures

Credit risk is the possibility that borrowers or counterparties fail to perform. Concentration risk measures whether losses could become disproportionate because exposures share a borrower, guarantor, geography, industry, collateral type, loan vintage, or economic sensitivity.

| Metric | Calculation | Interpretation | Public verification |
|---|---|---|---|
| Largest borrower exposure | Total exposure to borrower group / Tier 1 capital or total capital | Vulnerability to one borrower or connected group | Usually confidential; request from bank |
| Top-10 or top-20 concentration | Aggregate largest borrower exposures / Capital | Concentration not visible in broad loan categories | Usually confidential |
| Construction and development concentration | Construction, land development, and other land loans / Total risk-based capital | Exposure to volatile development lending | Call Report RC-C and RC-R |
| Total CRE concentration | CRE loans as defined by interagency guidance / Total risk-based capital | Sensitivity to CRE values, rents, refinancing, and vacancy | Call Report components; verify definition against [interagency CRE guidance](https://www.occ.treas.gov/news-issuances/bulletins/2006/bulletin-2006-46.html) |
| Consumer delinquency ratio | Delinquent consumer loans / Consumer loans | Stress in household credit portfolios | Call Report RC-C and RC-N; disclosures may provide product detail |
| Counterparty exposure | Current exposure plus potential future exposure / Capital | Loss potential from derivatives, securities financing, or correspondent relationships | Partial public data in RC-L/HC-L; full data usually requested |

The interagency CRE criteria—100% of capital for construction lending, or 300% for total CRE together with specified growth—are supervisory screening criteria, not automatic legal limits or proof of unsafe lending.

## 7. Interest-Rate Risk in the Banking Book

### What it measures

Interest-rate risk measures how changes in rates, yield-curve shape, basis relationships, and customer options affect net interest income and the economic value of equity. It includes repricing, basis, yield-curve, and option risk.

| Metric | Calculation | Interpretation | Availability |
|---|---|---|---|
| Repricing gap | Rate-sensitive assets minus rate-sensitive liabilities within each time bucket | Direction and size of repricing mismatch | Usually bank-requested ALCO data |
| Asset-sensitivity ratio | Rate-sensitive assets / Rate-sensitive liabilities for a declared horizon | Above 1 suggests assets reprice faster, subject to betas and options | Usually bank-requested |
| Duration gap | Duration of assets minus (Market value of liabilities / Market value of assets × Duration of liabilities) | Approximate economic-value exposure; superior to the unadjusted duration difference | Usually bank-requested |
| ΔNII | Projected NII under rate scenario minus baseline NII | Earnings sensitivity over a stated horizon, commonly 12 months | Sometimes disclosed; otherwise request |
| ΔEVE | EVE under rate scenario minus baseline EVE | Long-term economic-value sensitivity | Sometimes disclosed under applicable rules; otherwise request |
| Deposit beta | Change in deposit rate / Change in reference market rate | How much market-rate change passes through to deposit cost | Calculate from internal product data or disclosures |
| Deposit decay or average life | Modeled runoff and repricing behavior of nonmaturity deposits | Critical behavioral assumption in IRR and liquidity models | Request from bank |

Use multiple shocks: parallel up/down, steepener, flattener, and short-rate shocks. Basel requires standardized IRRBB disclosures in applicable jurisdictions; see [IRRBB disclosure requirements](https://www.bis.org/basel_framework/chapter/DIS/70.htm) and the [OCC Interest Rate Risk handbook](https://www.occ.treas.gov/publications-and-resources/publications/comptrollers-handbook/files/interest-rate-risk/index-interest-rate-risk.html).

## 8. Market Risk and Securities Valuation

### What it measures

Market risk measures losses caused by changes in rates, credit spreads, equity prices, foreign exchange, commodities, and market liquidity. For traditional banks, securities valuation and interest-rate exposure may matter more than trading-book VaR.

| Metric | Calculation | Interpretation | Public verification |
|---|---|---|---|
| Value at Risk (VaR) | Model-estimated loss threshold over a stated horizon and confidence level | Normal-market trading risk, not worst-case loss | Large-bank 10-K/10-Q and Pillar 3 disclosures |
| Stressed VaR or stress loss | Loss under historical or hypothetical severe scenarios | Tail-risk complement to VaR | Large-bank disclosures; request for smaller banks |
| AFS unrealized-loss ratio | Pretax net unrealized losses on available-for-sale securities / CET1, tangible common equity, or portfolio amortized cost | Potential capital and liquidity sensitivity | Call Report RC-B/RC; 10-K/10-Q |
| HTM unrealized-loss ratio | Pretax net unrealized losses on held-to-maturity securities / CET1, tangible common equity, or portfolio amortized cost | Economic loss not fully reflected in GAAP equity | Call Report RC-B; 10-K/10-Q fair-value footnote |
| Trading revenue volatility | Standard deviation or downside distribution of trading revenue | Stability of market-making and trading income | 10-K/10-Q; Call Report RI and trading schedules |

Do not add AFS and HTM losses to capital mechanically without considering taxes, hedges, accounting treatment, maturity, funding needs, and deposit behavior.

## 9. Deposit Franchise Strength

### What it measures

Deposit-franchise strength measures the stability, diversification, cost, and customer value of the deposit base. A strong franchise tends to retain granular operating deposits without paying the highest market rate.

| Metric | Calculation | Interpretation | Public verification |
|---|---|---|---|
| Core-deposit ratio | Defined core deposits / Total deposits | Reliance on relationship funding rather than brokered or volatile funds | UBPR; Call Report RC-E; define “core” |
| Estimated uninsured-deposit ratio | Estimated uninsured deposits / Total deposits | Exposure to depositors with stronger incentives to run | Call Report RC-O and RC-E; see [FDIC reporting expectations](https://www.fdic.gov/news/financial-institution-letters/2023/estimated-uninsured-deposits-reporting-expectations) |
| Brokered-deposit ratio | Brokered deposits / Total deposits | Dependence on potentially rate-sensitive third-party funding | Call Report RC-E/RC-O; UBPR |
| Deposit growth rate | (Current deposits − prior-period deposits) / Prior-period deposits | Expansion or contraction of funding base | Call Report RC-E; BankFind |
| Cost of deposits | Annualized deposit interest expense / Average interest-bearing deposits | Funding cost | Call Report RI and RC-K; earnings supplement |
| Deposit concentration | Largest depositor balances / Total deposits | Run vulnerability from a small group | Usually confidential; request from bank |
| Retention or churn | Retained customers or balances / Opening customers or balances | Relationship durability | Internal data; request from bank |

Estimated uninsured deposits are reported values, not exact depositor-level insurance determinations.

## 10. Operational Resilience and Efficiency

### What it measures

Operational risk covers failures of people, processes, systems, third parties, physical infrastructure, cybersecurity, fraud controls, compliance, and business continuity. Efficiency metrics measure cost productivity but do not show whether controls are being underfunded.

| Metric | Calculation | Interpretation | Availability |
|---|---|---|---|
| Assets per employee | Average assets / Average full-time-equivalent employees | Scale and labor productivity | Employee count may appear in 10-K; Call Report includes limited personnel information |
| Revenue per employee | Operating revenue / Average FTEs | Revenue productivity | Public for listed banks if FTEs disclosed |
| Cost-to-income ratio | Operating expenses / Operating income | Broad cost efficiency | 10-K/10-Q; reconcile definition |
| Operational-loss rate | Operational losses / Revenue or capital | Frequency and severity of control failures | Usually confidential; large banks may disclose material events |
| System availability | Uptime or successful-transaction rate | Reliability of critical services | Request from bank |
| High-severity control findings | Open material findings by age and remediation status | Control weakness and remediation discipline | Confidential; request from bank |

Qualitative review should cover cyber defenses, third-party concentration, disaster recovery, fraud, model risk, data governance, anti-money-laundering controls, and regulatory remediation.

## 11. CAMELS Supervisory Framework

CAMELS covers:

1. Capital adequacy
2. Asset quality
3. Management
4. Earnings
5. Liquidity
6. Sensitivity to market risk

CAMELS component and composite ratings are confidential supervisory information and are not publicly available. A public analyst may organize work around the same dimensions but should never label an estimated score as the bank's official CAMELS rating. Management quality requires judgment about governance, controls, compliance, audit, risk culture, and responsiveness—not a single public ratio.

## 12. Stress Testing

### What it measures

Stress testing estimates whether capital, earnings, and liquidity remain adequate under severe but plausible conditions. It exposes nonlinear losses, correlated risks, concentration effects, and weaknesses hidden by current performance.

| Metric | Calculation or output | Verification |
|---|---|---|
| Post-stress CET1 ratio | Projected CET1 capital / Projected RWA under stress | Public for covered large firms in [Federal Reserve stress-test results](https://www.federalreserve.gov/supervisionreg/dfa-stress-tests-2026.htm); internal otherwise |
| Peak-to-trough CET1 decline | Starting CET1 ratio minus minimum stressed CET1 ratio | Federal Reserve results or bank model |
| Cumulative credit losses | Sum of projected charge-offs or model losses by portfolio | Federal Reserve results for covered firms; request otherwise |
| Stressed PPNR | Projected pre-provision net revenue under scenario | Federal Reserve results or internal model |
| CRE stress loss | Exposure × scenario probability of default × loss given default, or full bank model | Usually internal; request assumptions and results |
| Liquidity survival horizon | Time until available liquidity is exhausted under stress | Internal liquidity stress test; request from bank |

Request scenario paths, balance-sheet assumptions, management actions, loss models, deposit runoff, collateral haircuts, and results both before and after assumed actions.

## 13. Franchise Value and Market Position

### What it measures

Franchise value measures the economic durability of customer relationships, distribution, market position, brand, and low-cost funding capacity.

| Metric | Calculation | Public source |
|---|---|---|
| Deposit market share | Institution deposits in market / Total market deposits | [FDIC Summary of Deposits](https://banks.data.fdic.gov/bankfind-suite/sod) |
| Branch density | Branches / Population, area, or customer base | BankFind locations and Summary of Deposits; population from Census data |
| Customer retention | Retained customers / Opening customers | Usually request from bank |
| Primary-bank relationship | Customers treating institution as primary / Active customers | Survey or internal transaction data; request from bank |
| Product penetration | Products per household or customer | Internal data; may be disclosed in investor presentations |

## 14. Public-Market Valuation

### What it measures

Valuation measures how investors price expected profitability, growth, risk, and capital returns. It is a market assessment, not a direct measure of safety and soundness.

| Metric | Calculation | Verification |
|---|---|---|
| Price-to-book | Market price per share / Book value per share | Market data plus 10-K/10-Q |
| Price-to-tangible-book | Market price per share / Tangible book value per share | Calculate from GAAP equity less goodwill and relevant intangibles; reconcile management measure |
| Tangible book value per share | Tangible common equity / Common shares outstanding | 10-K/10-Q or earnings supplement |
| Price-to-earnings | Market price per share / Diluted earnings per share | Market data plus 10-K/10-Q |
| Dividend payout ratio | Common dividends / Net income available to common shareholders | 10-K/10-Q and cash-flow/equity statements |
| Total shareholder payout | Dividends plus net repurchases / Net income | SEC filings; review regulatory capital constraints |

---

# Composite Analyst Health Score

## 15. Illustrative Weights

| Category | Weight |
|---|---:|
| Capital adequacy | 20% |
| Asset quality | 20% |
| Earnings quality | 15% |
| Liquidity and funding | 15% |
| Credit risk and concentration | 10% |
| Interest-rate risk | 5% |
| Market risk | 5% |
| Deposit franchise | 5% |
| Operational resilience and efficiency | 5% |
| **Total** | **100%** |

### Recommended calculation

1. Select three to six non-duplicative indicators per category.
2. Compare each value with the bank's history and a genuinely comparable peer group.
3. Convert each indicator to a 0–100 score using documented thresholds or peer percentiles.
4. Reverse risk metrics so that a higher score always means better health.
5. Average indicators within each category, then apply the category weight.
6. Publish the data date, missing values, threshold logic, and sensitivity to alternative weights.
7. Apply explicit red-flag overrides for issues such as capital-rule breach, going-concern doubt, severe liquidity stress, material control failure, or unresolved enforcement action.

`Composite score = Σ (Category score × Category weight)`

| Score | Non-regulatory analytical assessment |
|---:|---|
| 90–100 | Exceptional |
| 80–89 | Strong |
| 70–79 | Healthy |
| 60–69 | Adequate |
| 50–59 | Weak |
| Below 50 | Distressed |

These bands are illustrative. They are not CAMELS ratings, regulatory classifications, deposit-insurance determinations, or default probabilities. A weighted average must not conceal a fatal weakness in capital, liquidity, governance, or compliance.

---

# Where to Verify Statistics Online

## 16. Public Source Map

| Source | What it provides | Best use |
|---|---|---|
| [FFIEC Central Data Repository](https://cdr.ffiec.gov/public/ManageFacsimiles.aspx) | Quarterly Call Reports and UBPRs for most FDIC-insured banks | Bank-level capital, balance sheet, income, asset quality, deposits, and peer ratios |
| [FFIEC bulk data](https://cdr.ffiec.gov/public/PWS/DownloadBulkData.aspx) | Downloadable Call Report and UBPR files | Multi-bank and time-series analysis |
| [FFIEC 041 forms and instructions](https://www.ffiec.gov/resources/reporting-forms/ffiec041) | Definitions and current reporting instructions | Verifying line-item meaning and calculation scope |
| [FDIC BankFind Suite](https://banks.data.fdic.gov/bankfind-suite/) | Institution identity, regulator, financial reports, branches, history, failures, and APIs | Institution lookup and accessible trend analysis |
| [FDIC BankFind API](https://api.fdic.gov/banks/docs) | Machine-readable institution, financial, branch, and failure data | Reproducible analysis |
| [FDIC Quarterly Banking Profile](https://www.fdic.gov/quarterly-banking-profile) | Aggregate FDIC-insured banking-sector condition | Sector benchmarks and macro trends |
| [Federal Reserve FR Y-9C](https://www.federalreserve.gov/apps/reportingforms/Report/Index/FR_Y-9C) | Consolidated holding-company financial statements and instructions | Holding-company analysis |
| [SEC EDGAR](https://www.sec.gov/search-filings) | 10-K, 10-Q, 8-K, proxy, XBRL, and other public-company filings | GAAP disclosures, risks, fair values, segments, and management discussion |
| [SEC EDGAR data APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | Company submissions and XBRL facts | Programmatic public-company analysis |
| Bank investor-relations site | Earnings releases, supplements, presentations, regulatory disclosures | Management-defined KPIs, deposit betas, NIM outlook, capital and liquidity disclosures |
| [Federal Reserve stress tests](https://www.federalreserve.gov/supervisionreg/stress-tests-capital-planning.htm) | Scenarios, methodology, data, and bank-level results for covered firms | Forward-looking capital resilience |
| [Federal Reserve H.8](https://www.federalreserve.gov/releases/h8/about.htm) | Weekly estimated aggregate balance sheets for U.S. commercial banks | Banking-sector credit and funding trends, not individual-bank analysis |
| [Basel Framework](https://www.bis.org/committees/bcbs/basel-framework) | International standards for capital, leverage, liquidity, risk, and disclosure | Definitions and international comparison; national implementation controls legally |
| [FDIC Summary of Deposits](https://banks.data.fdic.gov/bankfind-suite/sod) | Annual branch-level deposits and market share | Franchise footprint and deposit market share |

## 17. Useful Call Report Schedules

| Schedule | Main contents |
|---|---|
| RC | Balance sheet |
| RI | Income statement |
| RC-B | Securities |
| RC-C | Loans and leases |
| RC-E | Deposit liabilities |
| RC-G | Other liabilities, including allowance-related items as applicable |
| RC-K | Quarterly averages |
| RC-L | Derivatives and off-balance-sheet items |
| RC-N | Past-due, nonaccrual, and restructured loan information |
| RC-O | Deposit-insurance assessment data, including estimated uninsured deposits where required |
| RC-R | Regulatory capital and risk-weighted assets |
| RI-B | Charge-offs and recoveries and allowance changes |

Always use the instructions for the exact reporting form and quarter because schedules and line items change.

---

# Publicly Calculable Versus Bank-Requested Items

## 18. Calculation Availability Checklist

| Calculation or analysis | Publicly reproducible? | Primary source or request |
|---|---|---|
| CET1, Tier 1, total capital, and Tier 1 leverage ratios | Yes | Call Report RC-R; FR Y-9C HC-R; regulatory-capital disclosure |
| Tangible common equity to tangible assets | Usually | Call Report or 10-K/10-Q; publish intangible-asset adjustments |
| NPL, delinquency, ACL, and net charge-off ratios | Yes at reported portfolio granularity | RC-C, RC-N, RI-B, UBPR |
| Classified-assets ratio and risk-grade migration | Usually no | Request classified, criticized, and watch-list balances and migrations |
| ROAA, ROAE, NIM, efficiency ratio, and PPNR | Yes | Call Report RI/RC-K, UBPR, FR Y-9C HI, or SEC filings |
| Loan-to-deposit, cash-to-assets, brokered-deposit, and uninsured-deposit ratios | Yes | RC, RC-A, RC-C, RC-E, RC-O, UBPR |
| True unencumbered liquidity and available borrowing capacity | Partly | Public estimate plus bank collateral and facility schedules |
| LCR and NSFR | Only for firms required to disclose them | Regulatory or Pillar 3 disclosure; otherwise request analogous internal measures |
| Construction and total CRE concentration | Generally yes | RC-C and RC-R using the interagency definition |
| Largest borrower, top-20 borrower, industry, and depositor concentrations | Usually no | Request aggregated internal concentration reports |
| AFS and HTM unrealized-loss ratios | Yes | RC-B, Call Report balance sheet, and fair-value footnotes |
| Repricing gap, duration gap, ΔNII, and ΔEVE | Sometimes summarized; generally no | Request ALCO and IRR model outputs, assumptions, and limits |
| Deposit beta | Sometimes estimable | Public deposit cost and market rates for a rough estimate; request product-level internal calculation |
| Deposit decay, average life, churn, and stress runoff | No | Request model assumptions and behavioral studies |
| VaR and market stress losses | Public for many large trading banks | 10-K/10-Q or Pillar 3; request otherwise |
| Post-stress capital | Public for Federal Reserve-tested firms | Federal Reserve results; request internal stress test for other banks |
| Liquidity survival horizon | Generally no | Request internal liquidity stress-test results |
| Branch deposit market share | Yes | FDIC Summary of Deposits |
| Customer retention and product penetration | Generally no | Request internal customer analytics |
| Operational-loss rate and material control findings | Generally no | Request aggregated operational-risk, audit, and remediation reports |
| Price-to-book, price-to-tangible-book, P/E, and payout ratios | Yes for public companies | Market data and SEC filings |

# Information to Request Directly From a Bank

## 19. Due-Diligence Request List

Some items below are confidential supervisory information, contain customer data, are competitively sensitive, or are protected by security rules. A bank may decline to provide them, provide only summaries, or require an NDA and secure data room. Never request personally identifiable customer information when aggregated data will suffice.

### Capital and planning

- Current and forecast capital ratios by legal entity.
- Internal capital adequacy assessment and capital plan.
- Risk-weighted-asset bridge and major model or rule assumptions.
- Dividend, repurchase, and parent-subsidiary capital-transfer capacity.
- Recovery and contingency capital actions.

### Credit and asset quality

- An anonymized loan tape with balance, type, geography, industry, origination vintage, rate, maturity, risk grade, collateral, LTV, DSCR, delinquency, modification, and nonaccrual status.
- Criticized and classified asset totals, migrations, and top exposures.
- Top borrower and connected-counterparty concentrations.
- CRE concentrations by property type, geography, maturity, occupancy, LTV, and DSCR.
- ACL methodology, qualitative factors, scenario weights, model validation, and sensitivity analysis.
- Vintage delinquency and loss curves; exceptions to underwriting policy.

### Liquidity and deposits

- Liquidity stress-test results and survival horizon.
- Contingency funding plan and latest test results.
- Available borrowing capacity by facility after haircuts and operational constraints.
- Unencumbered collateral inventory and time required to pledge or monetize it.
- Deposits segmented by insurance status, depositor type, industry, product, channel, geography, size band, and operational-versus-nonoperational status.
- Top depositor concentrations, deposit betas, decay rates, churn, and stress runoff assumptions.
- Brokered, reciprocal, listing-service, and public-fund deposits.

### Interest-rate and market risk

- ALCO package and approved risk limits.
- Repricing-gap report by time bucket.
- ΔNII and ΔEVE under parallel and nonparallel shocks, including key assumptions.
- Nonmaturity-deposit beta, floor, lag, and average-life assumptions.
- Prepayment, early-withdrawal, and embedded-option assumptions.
- AFS and HTM security-level duration, convexity, unrealized loss, hedge, and collateral status.
- VaR, stress losses, back-testing, and limit breaches for material trading activity.

### Earnings and franchise

- Product, branch, geography, and customer-segment profitability.
- Recurring versus one-time revenue and expense bridge.
- Customer retention, primary-relationship, product penetration, and acquisition cost.
- Deposit pricing strategy and exception reporting.
- Forecast NIM, fee income, expenses, credit costs, and balance-sheet growth with sensitivities.

### Operational resilience, governance, and compliance

- Material operational-loss history and near misses.
- Cybersecurity and third-party-risk summaries; concentration in critical vendors.
- Business-continuity and disaster-recovery test results.
- Model inventory, validation findings, and overdue remediation.
- Internal-audit plan, material findings, aging, and closure validation.
- Compliance complaints, fraud losses, AML issues, and remediation trends.
- Board and risk-committee reporting, risk-appetite limits, breaches, and exceptions.
- Material litigation, enforcement actions, consent orders, and regulatory commitments that may lawfully be disclosed.

---

# Institutions Responsible for Bank and Sector Health

## 20. U.S. Supervisory and Stability Architecture

| Institution | Principal role |
|---|---|
| [Office of the Comptroller of the Currency](https://www.occ.treas.gov/about/index-about.html) | Charters, regulates, and supervises national banks, federal savings associations, and federal branches and agencies of foreign banks. |
| [Federal Reserve](https://www.federalreserve.gov/supervisionreg.htm) | Supervises bank holding companies, savings and loan holding companies, state member banks, and certain foreign banking operations; conducts large-bank stress tests; operates monetary policy and financial-stability functions. |
| [Federal Deposit Insurance Corporation](https://www.fdic.gov/about/what-we-do) | Insures eligible deposits, supervises state nonmember banks and state-chartered savings associations, acts as backup supervisor, and resolves failed insured institutions. |
| State banking departments | Charter and supervise state-chartered banks alongside the applicable federal regulator. The OCC provides a concise [charter-to-regulator map](https://occ.treas.gov/topics/charters-and-licensing/financial-institution-lists/index-financial-institution-lists.html). |
| [Consumer Financial Protection Bureau](https://www.consumerfinance.gov/compliance/supervision-examinations/institutions/) | Supervises compliance with federal consumer financial laws at banks, thrifts, and credit unions over the applicable asset threshold, plus specified nonbanks. |
| [FFIEC](https://www.ffiec.gov/about/mission) | Promotes uniform examination principles, standards, report forms, and examiner education; it coordinates but does not itself regulate banks. |
| [Financial Stability Oversight Council](https://home.treasury.gov/policy-issues/financial-markets-financial-institutions-and-fiscal-service/fsoc) | Identifies and coordinates responses to threats to U.S. financial stability across banks, nonbanks, and markets. |
| [U.S. Treasury Office of Financial Institutions](https://home.treasury.gov/about/offices/domestic-finance/financial-institutions) | Develops and coordinates policy affecting depositories and the broader financial-services sector. |
| [SEC](https://www.sec.gov/search-filings) | Oversees public-company securities disclosure and securities markets; relevant to listed banking organizations but not their primary prudential bank supervisor. |
| [FASB](https://www.fasb.org/) | Establishes U.S. GAAP accounting standards used in public financial reporting, including credit-loss and fair-value accounting. |
| [Basel Committee on Banking Supervision](https://www.bis.org/bcbs/) | Develops international prudential standards; it does not directly supervise U.S. banks, and U.S. law and regulation determine domestic applicability. |

Credit unions have a separate primary federal supervisor and insurer, the [National Credit Union Administration](https://ncua.gov/), and require different reporting forms and peer comparisons.

## 21. Banking-Sector Health Indicators

Individual-bank analysis should be placed in sector context:

- capital, earnings, asset-quality, and deposit trends in the [FDIC Quarterly Banking Profile](https://www.fdic.gov/quarterly-banking-profile);
- weekly aggregate credit, securities, cash, deposits, and borrowings in the [Federal Reserve H.8 release](https://www.federalreserve.gov/releases/h8/about.htm);
- credit conditions in the [Senior Loan Officer Opinion Survey](https://www.federalreserve.gov/data/sloos.htm);
- systemic vulnerabilities in [FSOC reports](https://home.treasury.gov/policy-issues/financial-markets-financial-institutions-and-fiscal-service/fsoc); and
- supervisory themes and emerging risks published by the OCC, Federal Reserve, and FDIC.

Sector strength does not prove that a particular bank is healthy, and one weak bank does not establish sector-wide distress.

---

# Practical Review Workflow

## 22. Recommended Sequence

1. Identify the legal entity, charter, FDIC certificate, RSSD ID, holding company, and primary regulators.
2. Download at least five years of Call Reports or FR Y-9C data and the latest UBPR.
3. Reconcile regulatory data to the 10-K/10-Q and management's earnings supplement.
4. Calculate capital, asset-quality, earnings, liquidity, funding, concentration, and securities-risk trends.
5. Compare with appropriate peers by size, business model, geography, and complexity.
6. Review footnotes, fair values, maturity schedules, off-balance-sheet commitments, legal matters, and risk factors.
7. Request the confidential items that public data cannot resolve.
8. Run capital, credit, liquidity, deposit-run, and interest-rate sensitivities.
9. Document every formula, source line, adjustment, assumption, and data limitation.
10. Reach a conclusion by category before calculating any composite score.

## 23. Minimum Calculation Package

At minimum, calculate:

- CET1, Tier 1, total capital, and applicable leverage ratios;
- tangible common equity to tangible assets;
- NPL, early delinquency, net charge-off, ACL-to-loans, and ACL-coverage ratios;
- ROAA, ROAE, NIM, efficiency ratio, and PPNR;
- loan-to-deposit, cash-to-assets, brokered-deposit, uninsured-deposit, and wholesale-funding ratios;
- construction and total CRE concentration ratios;
- AFS and HTM unrealized losses relative to tangible common equity and CET1;
- deposit growth, cost, beta, and concentration where available;
- ΔNII and ΔEVE under multiple shocks where available;
- post-stress capital and liquidity survival horizon; and
- valuation ratios for public institutions, kept separate from prudential health scores.

---

# References

- [FFIEC Central Data Repository and UBPR information](https://cdr.ffiec.gov/public/HelpFiles/WelcomeAdditionalInfo.htm)
- [FDIC Bank Data Guide](https://www.fdic.gov/resources/tools/bank-data-guide/guide.pdf)
- [Federal Reserve FR Y-9C forms and instructions](https://www.federalreserve.gov/apps/reportingforms/Report/Index/FR_Y-9C)
- [SEC EDGAR data access](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data)
- [Basel Framework](https://www.bis.org/committees/bcbs/basel-framework)
- [Federal Reserve stress tests](https://www.federalreserve.gov/supervisionreg/stress-tests-capital-planning.htm)
- [OCC Interest Rate Risk handbook](https://www.occ.treas.gov/publications-and-resources/publications/comptrollers-handbook/files/interest-rate-risk/index-interest-rate-risk.html)
- [Interagency CRE concentration guidance](https://www.occ.treas.gov/news-issuances/bulletins/2006/bulletin-2006-46.html)
- [FDIC uninsured-deposit reporting expectations](https://www.fdic.gov/news/financial-institution-letters/2023/estimated-uninsured-deposits-reporting-expectations)
- [FDIC Quarterly Banking Profile](https://www.fdic.gov/quarterly-banking-profile)

---

*Prepared as an educational and due-diligence reference. Ratios must be recalculated using the instructions and regulatory definitions applicable to the specific institution and reporting period.*

## 
### 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

Never mistake my silence for weakness. <br/>
No one plans a _**murder**_ out loud. <br/>
**- Unknown** <br/>

##

[Dies Irae - Day of Wrath](https://www.youtube.com/watch?v=Vj7R9LeiJPE) <br/>
Gregorian Chant <br/>
 <br/>
Mors stupebit et natura <br/>
Cum resurget creatura <br/>
Judicanti responsura <br/>
 <br/>
Liber scriptus proferetur <br/>
In quo totum continetur <br/>
Unde mundus judicetur <br/>
 <br/>
Judex ergo cum sedebit <br/>
Quidquid latet apparebit: <br/>
Nil inultum remanebit <br/>
 <br/>
Quid sum miser tunc dicturus? <br/>
Quem patronum rogaturus <br/>
Cum vix justus sit securus? <br/>
 <br/>
Rex tremendæ majestatis <br/>
Qui salvandos salvas gratis <br/>
Salva me, fons pietatis <br/>
 <br/>
Recordare, Jesu pie <br/>
Quod sum causa tuæ viæ: <br/>
Ne me perdas illa die <br/>
 <br/>
Quærens me, sedisti lassus: <br/>
Redemisti Crucem passus: <br/>
Tantus labor non sit cassus <br/>
 <br/>
Juste Judex ultionis <br/>
Donum fac remissionis <br/>
Ante diem rationis <br/>
 <br/>
Ingemisco, tamquam reus: <br/>
Culpa rubet vultus meus: <br/>
Supplicanti parce, Deus <br/>
 <br/>
Qui Mariam absolvisti <br/>
Et latronem exaudisti <br/>
Mihi quoque spem dedisti <br/>

Preces meæ non sunt dignæ; <br/>
Sed tu bonus fac benigne <br/>
Ne perenni cremer igne <br/>
 <br/>
Inter oves locum præsta <br/>
Et ab hædis me sequestra <br/>
Statuens in parte dextra <br/>
 <br/>
Confutatis maledictis <br/>
Flammis acribus addictis <br/>
Voca me cum benedictis <br/>
 <br/>
Oro supplex et acclinis <br/>
Cor contritum quasi cinis <br/>
Gere curam mei finis <br/>
 <br/>
Lacrimosa dies illa <br/>
Qua resurget ex favilla <br/>
Judicandus homo reus <br/>
Huic ergo parce, Deus: <br/>
 <br/>
Pie Jesu Domine <br/>
Dona eis requiem.  <br/>
**Amen** <br/>

##

**Dies Irae — Day of Wrath** <br/>
*English translation from the Latin*

Death and nature shall stand amazed,  
When all creation rises again,  
To answer before the Judge.

A written book shall be brought forth,  
In which everything is contained,  
By which the world shall be judged.

When therefore the Judge takes His seat,  
Whatever is hidden shall be revealed,  
Nothing shall remain unpunished.

What shall I, poor wretch, then say?  
Whom shall I ask to plead for me,  
When even the righteous are scarcely safe?

King of tremendous majesty,  
Who freely saves those to be saved,  
Save me, O fountain of mercy.

Remember, merciful Jesus,  
That I am the reason for Your journey;  
Do not forsake me on that day.

Seeking me, You sat down weary;  
You redeemed me by suffering on the Cross;  
Let such great labor not be in vain.

Righteous Judge of retribution,  
Grant me the gift of forgiveness  
Before the day of reckoning.

I groan as one who stands accused;  
My face reddens with guilt;  
Spare me, O God, as I plead before You.

You who absolved Mary  
And heard the plea of the thief,  
To me also You have given hope.

My prayers are unworthy;  
But You, in Your goodness, show me mercy,  
That I may not burn in everlasting fire.

Grant me a place among the sheep,  
And separate me from the goats,  
Placing me at Your right hand.

When the accursed have been condemned  
And consigned to the bitter flames,  
Call me among the blessed.

I pray, kneeling and bowed down,  
My heart contrite and humbled to ashes;  
Watch over me at my final hour.

How tearful shall that day be,  
When from the ashes shall arise  
Guilty humanity, to be judged.  
Spare them, therefore, O God.

Merciful Lord Jesus,  
Grant them eternal rest.  
**Amen.**

##

<!--StartFragment-->
| Original Latin | English Translation |
| :--- | :--- |
| Dies iræ, dies illa,<br />Solvet sæclum in favilla,<br />Teste David cum Sibylla. | Day of wrath, that day<br />Shall turn the world to ashes,<br />As David and the Sibyl bear witness. |
| Quantus tremor est futurus,<br />Quando Judex est venturus,<br />Cuncta stricte discussurus! | How great the trembling shall be<br />When the Judge comes<br />To weigh all things with utmost care! |
| Tuba mirum spargens sonum<br />Per sepulcra regionum,<br />Coget omnes ante thronum. | The trumpet, sounding its wondrous call<br />Through the tombs of every land,<br />Shall summon all before the throne. |
| Mors stupebit et natura<br />Cum resurget creatura<br />Judicanti responsura | Death and nature shall stand amazed,<br />When all creation rises again,<br />To answer before the Judge. |
| Liber scriptus proferetur<br />In quo totum continetur<br />Unde mundus judicetur | A written book shall be brought forth,<br />In which everything is contained,<br />By which the world shall be judged. |
| Judex ergo cum sedebit<br />Quidquid latet apparebit:<br />Nil inultum remanebit | When therefore the Judge takes His seat,<br />Whatever is hidden shall be revealed,<br />Nothing shall remain unpunished. |
| Quid sum miser tunc dicturus?<br />Quem patronum rogaturus<br />Cum vix justus sit securus? | What shall I, poor wretch, then say?<br />Whom shall I ask to plead for me,<br />When even the righteous are scarcely safe? |
| Rex tremendæ majestatis<br />Qui salvandos salvas gratis<br />Salva me, fons pietatis | King of tremendous majesty,<br />Who freely saves those to be saved,<br />Save me, O fountain of mercy. |
| Recordare, Jesu pie<br />Quod sum causa tuæ viæ:<br />Ne me perdas illa die | Remember, merciful Jesus,<br />That I am the reason for Your journey;<br />Do not forsake me on that day. |
| Quærens me, sedisti lassus:<br />Redemisti Crucem passus:<br />Tantus labor non sit cassus | Seeking me, You sat down weary;<br />You redeemed me by suffering on the Cross;<br />Let such great labor not be in vain. |
| Juste Judex ultionis<br />Donum fac remissionis<br />Ante diem rationis | Righteous Judge of retribution,<br />Grant me the gift of forgiveness<br />Before the day of reckoning. |
| Ingemisco, tamquam reus:<br />Culpa rubet vultus meus:<br />Supplicanti parce, Deus | I groan as one who stands accused;<br />My face reddens with guilt;<br />Spare me, O God, as I plead before You. |
| Qui Mariam absolvisti<br />Et latronem exaudisti<br />Mihi quoque spem dedisti | You who absolved Mary<br />And heard the plea of the thief,<br />To me also You have given hope. |
| Preces meæ non sunt dignæ;<br />Sed tu bonus fac benigne<br />Ne perenni cremer igne | My prayers are unworthy;<br />But You, in Your goodness, show me mercy,<br />That I may not burn in everlasting fire. |
| Inter oves locum præsta<br />Et ab hædis me sequestra<br />Statuens in parte dextra | Grant me a place among the sheep,<br />And separate me from the goats,<br />Placing me at Your right hand. |
| Confutatis maledictis<br />Flammis acribus addictis<br />Voca me cum benedictis | When the accursed have been condemned<br />And consigned to the bitter flames,<br />Call me among the blessed. |
| Oro supplex et acclinis<br />Cor contritum quasi cinis<br />Gere curam mei finis | I pray, kneeling and bowed down,<br />My heart contrite and humbled to ashes;<br />Watch over me at my final hour. |
| Lacrimosa dies illa<br />Qua resurget ex favilla Judicandus homo reus<br />Huic ergo parce, Deus: | How tearful shall that day be,<br />When from the ashes shall arise Guilty humanity, to be judged.<br />Spare them, therefore, O God. |
| Pie Jesu Domine<br />Dona eis requiem.<br />**Amen** | Merciful Lord Jesus,<br />Grant them eternal rest.<br />**Amen.** |

<!--EndFragment-->

##