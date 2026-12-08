# Corporate Investment Evaluation Framework (Using SEC 10-K and Annual Reports)

**Version:** 1.0 · **Created and sources reviewed:** November 8, 2026  
**Scope:** A research framework for U.S. SEC-reporting operating companies, with adaptations for foreign issuers and specialized industries. The numerical thresholds and rating labels are the framework's own screening rules; they are not SEC standards or an empirically calibrated forecast.

## Start Here: Required Filings, Their Purpose, and Where to Find Them

**The framework combines financial performance, financial resilience, valuation, competitive advantage, regulatory exposure, industry structure, and management quality.** The forms below supply different parts of that evidence. Read them together: an annual report establishes the baseline, interim reports update it, current reports disclose important developments, and proxy materials explain governance and incentives.

“Required” here means the research documents needed to apply this framework, where available and applicable. It does not mean every company is legally required to file every listed form. These are reports to retrieve and analyze, not forms the investor must submit.

The principal securities regulator is the [U.S. Securities and Exchange Commission (SEC)](https://www.sec.gov/). Retrieve actual company filings through [SEC EDGAR Search](https://www.sec.gov/edgar/search/) or the [SEC filing-search directory](https://www.sec.gov/search-filings). A blank form explains the disclosure structure; the company's completed filing provides the data. For general navigation, see [the SEC's guide to researching investments with EDGAR](https://www.sec.gov/search-filings/edgar-search-assistance/using-edgar-research-investments).

### Core documents for a typical domestic reporting company

| Document and official reference | What it provides | Why this framework uses it | Suggested research coverage |
|:---|:---|:---|:---|
| **[Form 10-K: official SEC form and instructions](https://www.sec.gov/files/form10-k.pdf)** | Annual business disclosures, risks, management discussion, audited financial statements, notes, and other required disclosures | Primary financial baseline for growth, cash flow, debt, valuation inputs, segments, risks, and capital allocation | Latest filing plus enough earlier annual statements for a consistent 3–5-year comparison; inspect amendments |
| **[Form 10-Q: official SEC form and instructions](https://www.sec.gov/files/form10-q.pdf)** | Interim financial statements, management discussion, and updates between annual reports | Refreshes liquidity, debt, results, and risks; supplies interim inputs for trailing-twelve-month calculations | Latest available interim report and comparable prior-year interim report; domestic issuers generally use it for their first three fiscal quarters |
| **[Form 8-K: official SEC form and instructions](https://www.sec.gov/files/form8-k.pdf)** | Specified current events, potentially including acquisitions, financing, management changes, and financial-result exhibits | Identifies developments after the latest annual or quarterly report that may change a score | Review relevant reports since the latest periodic filing and material events across the analysis period |
| **DEF 14A: definitive proxy statement; [Schedule 14A disclosure requirements](https://www.ecfr.gov/current/title-17/chapter-II/part-240/section-240.14a-101)** | Voting matters, board and executive information, compensation, ownership, and related-party disclosures as applicable | Supports management, incentives, ownership, governance, and conflicts analysis | Latest applicable proxy; follow any 10-K incorporation-by-reference references |
| **Annual report to shareholders: [SEC explanation of annual reports](https://www.investor.gov/introduction-investing/investing-basics/glossary/annual-report)** | A shareholder-facing presentation that may reproduce the 10-K or package financial statements with additional narrative | Adds strategic context and helps locate company explanations; reconcile numerical claims to the underlying filing | Latest report on the company's official investor-relations site; use prior reports when useful |

A shareholder annual report and a Form 10-K can overlap, but do not assume the shareholder package is identical to the entire SEC filing. The audited financial statements are one component; other narrative and presentation materials do not automatically have the same audit coverage. DEF 14A is an EDGAR filing designation for definitive proxy materials, rather than the name of a quarterly financial-report form.

### Conditional forms and documents

| Situation | Forms or source | Reason for use |
|:---|:---|:---|
| Insider ownership and transactions matter | [Forms 3, 4, and 5: SEC investor guide](https://www.investor.gov/introduction-investing/investing-basics/glossary/forms-3-4-and-5) | Distinguish initial ownership, changes, and certain annual reports. Read transaction codes and footnotes; grants, exercises, tax withholding, and open-market purchases are different events. |
| A foreign private issuer uses a different reporting regime | [SEC international forms directory: Forms 20-F, 40-F, and 6-K](https://www.sec.gov/about/divisions-offices/division-corporation-finance/international-business-rules-regulations-forms) | Use the applicable annual and interim/current disclosures. Do not assume a foreign issuer supplies domestic 10-Q, 8-K, or proxy materials on the same basis. |
| A filing is amended or restated | Amendment in the [company's EDGAR record](https://www.sec.gov/edgar/search/), such as 10-K/A or 10-Q/A | Read what changed and retain the original filing context; an amendment may cover only specified portions. |
| Bank-specific capital and credit quality are material | [FDIC BankFind financial/regulatory reporting](https://banks.data.fdic.gov/bankfind-suite/financialreporting/report) | Adds bank-level regulatory data, including Call Reports; distinguish the bank subsidiary from its public parent. |
| A transaction, license, product approval, or enforcement matter is material | Relevant regulator's record and company filing; source directory below | Confirms the exact scope, status, conditions, and potential financial consequences. |

### What to read inside the filings

For a 10-K, begin with **Item 1 (Business)**, **Item 1A (Risk Factors)** where applicable, **Item 3 (Legal Proceedings)**, **Item 7 (Management's Discussion and Analysis)**, **Item 8 (Financial Statements and Supplementary Data)**, and **Item 9A (Controls and Procedures)**. Check Part III and incorporated proxy disclosures for governance and pay, and Item 15 for relevant exhibits. Requirements and scaled disclosures vary by issuer; follow the [current 10-K instructions](https://www.sec.gov/files/form10-k.pdf).

For a 10-Q, start with Part I financial statements and management discussion, then examine Part II updates and relevant exhibits. For an 8-K, identify the reported item and read the attached agreement or earnings release. Some disclosures are furnished rather than filed; preserve that distinction when describing their legal status. See the [10-Q instructions](https://www.sec.gov/files/form10-q.pdf) and [8-K instructions](https://www.sec.gov/files/form8-k.pdf).

### Build the evidence record before scoring

Record the legal company name, ticker, SEC Central Index Key (CIK), share class, currency, fiscal year, valuation date, and information cutoff. For each important input or claim, retain the exact document link, form, filing date, reporting period, item/page/note, value or finding, and any adjustment made. A portal link helps locate evidence; a completed company evaluation should cite the specific filing or agency record that supports its conclusion.

For a historical evaluation, use only information publicly available by its cutoff date. Apply consistent GAAP/adjusted definitions, reporting periods, and share counts. Reconcile automated data to the filing's statements and notes; the [SEC's public EDGAR API documentation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) explains submissions and XBRL company-facts access but does not replace that review.

---

## Purpose

This framework evaluates a publicly traded operating company, subject to the scope and industry adaptations above, using SEC 10-K filings, annual reports, market statistics, valuation ratios, financial strength metrics, competitive positioning, and legislative/regulatory factors.

The output is a score from **-10 to +10**:

| Score Range | Action | Interpretation |
|------------|--------|----------------|
| +8 to +10 | Strong Buy | Exceptional fundamentals and favorable industry conditions |
| +4 to +7 | Buy | Attractive risk/reward profile |
| +1 to +3 | Weak Buy | Modestly favorable |
| 0 | Neutral | Balanced positives and negatives under the rubric |
| -1 to -3 | Weak Sell | Mild concerns |
| -4 to -7 | Sell | Significant risks or overvaluation |
| -8 to -10 | Strong Sell | Severe deterioration or major overvaluation |


### Scoring conventions

- Preserve both the **raw total** and the final total capped at −10 to +10. Capping compresses different raw scores into the same rating.
- The scoring tables below retain the source framework's seven components. Their thresholds are research heuristics, not findings established by the linked regulators.
- This edition corrects two heading/table inconsistencies: the listed competitive-advantage rules actually span **−1 to +2**, and the regulatory component, combining its positive and negative sub-scores, spans **−2 to +2**. The rules as written therefore allow raw totals from **−14 to +15**.
- Half-point scores are allowed where stated. For qualitative industry-structure and management judgments, ±1 may represent an intermediate outcome between the published anchors; explain it explicitly.
- For fractional final scores, apply the rating bands continuously: **0 < score < 4 = Weak Buy; 4 ≤ score < 8 = Buy; 8 ≤ score ≤ 10 = Strong Buy**. Mirror those bands for negative scores; exactly 0 is Neutral. The integer ranges in the overview table remain convenient examples.
- Missing or inapplicable evidence is **not automatically neutral**. Mark it N/A, explain the limitation, and report a partial assessment rather than a fully comparable final rating. Document industry-specific substitutions before applying them.
- A score of 0 means the framework's weighted positives and negatives balance. It does not independently establish fair value. Buy/sell labels summarize the rubric rather than a demonstrated probability of investment success.

---

## Step 1: Financial Quality Score (-3 to +3)

**Evidence:** Revenue and EPS from the income statement and EPS note; operating cash flow and capital spending from the cash-flow statement and notes in the [10-K](https://www.sec.gov/files/form10-k.pdf) and latest [10-Q](https://www.sec.gov/files/form10-q.pdf). Compare growth with management's discussion of volume, pricing, acquisitions, and currency effects.

```text
Revenue CAGR = (Ending annual revenue / Beginning annual revenue)^(1 / n) − 1
n = Number of years between the two observations
FCF, for this framework = Operating cash flow − Capital expenditures
```

Use a stated 3–5-year window consistently across companies. CAGR needs positive beginning and ending values; do not force it through losses or zero. For EPS or FCF that change sign, describe the trend and its causes. Define “strong,” “stable,” and “declining” against an explicit comparison period before scoring.

FCF is not a standardized GAAP subtotal. Identify which capital-expenditure line items are included, reconcile company-adjusted figures, and examine working-capital swings and stock-based compensation. [SEC guidance on non-GAAP measures, including FCF and EBITDA](https://www.sec.gov/rules-regulations/staff-guidance/corporation-finance-interpretations/non-gaap-financial-measures).


### Revenue Growth

| Metric | Score |
|----------|----------|
| >15% CAGR | +1 |
| 5% to 15% CAGR, inclusive | +0.5 |
| 0% to less than 5% CAGR | 0 |
| Negative | -1 |

### Earnings Growth

| Metric | Score |
|----------|----------|
| Strong multi-year EPS growth | +1 |
| Stable EPS | 0 |
| Declining EPS | -1 |

### Cash Flow Quality

| Metric | Score |
|----------|----------|
| Consistent FCF growth | +1 |
| Stable FCF | 0 |
| Negative FCF trend | -1 |

---

## Step 2: Balance Sheet Strength (-2 to +2)

**Evidence:** Balance sheet plus debt, lease, liquidity, commitment, and covenant notes; subsequent financing disclosures in [8-K reports](https://www.sec.gov/files/form8-k.pdf). [The SEC's financial-statement guide](https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide) explains the statements and common ratios.

```text
Debt / Equity = Interest-bearing debt / Common shareholders' equity
Current ratio = Current assets / Current liabilities
```

This framework defines debt as interest-bearing borrowing, rather than all liabilities. State whether lease liabilities are included and apply that choice consistently. Negative or negligible equity can make debt/equity misleading. Check maturities, interest coverage, cash restrictions, and refinancing capacity in addition to the thresholds below.

The current-ratio and debt/equity cutoffs are not universal industry standards. Banks, insurers, REITs, and other specialized businesses need suitable capital, liquidity, or coverage measures. Record any replacement rubric and avoid directly comparing its score with an unmodified industrial-company score.


### Debt Analysis

| Metric | Score |
|----------|----------|
| Debt/Equity < 0.5 | +1 |
| Debt/Equity 0.5-1.5 | 0 |
| Debt/Equity > 1.5 | -1 |

### Liquidity

| Metric | Score |
|----------|----------|
| Current Ratio > 2 | +1 |
| Current Ratio 1-2 | 0 |
| Current Ratio < 1 | -1 |

---

## Step 3: Valuation (-2 to +2)

**Evidence:** Dated price from [Nasdaq historical market data](https://www.nasdaq.com/market-activity/quotes/historical) or a documented exchange/broker data source; shares, debt, cash, EPS, and operating results from issuer filings. Calculate peer ratios on the same date and accounting basis. [Fidelity's valuation-ratio guide](https://www.fidelity.com/learning-center/trading-investing/fundamental-analysis/company-valuation-ratios) provides definitions and interpretation.

```text
Equity market capitalization = Share price × Shares outstanding
P/E = Share price / TTM diluted EPS
Enterprise value (EV) ≈ Equity market cap + Debt + Preferred equity
                        + Noncontrolling interests − Cash and cash equivalents
EBITDA = Net income + Income tax expense + Interest expense
         + Depreciation + Amortization
EV / EBITDA = Enterprise value / TTM EBITDA
FCF yield = TTM FCF / Equity market capitalization
Dividend yield = Annual dividend per share / Share price
```

TTM means trailing twelve months. Specify any changes to the simplified EV bridge, including treatment of leases and cash that is restricted or needed to operate. If a provider's EBITDA definition differs, reconcile it to the selected common basis. Specify whether dividend yield uses trailing payments or the indicated forward rate; separate special dividends. [SEC non-GAAP guidance](https://www.sec.gov/rules-regulations/staff-guidance/corporation-finance-interpretations/non-gaap-financial-measures).

Choose peers by business model, growth, margins, geography, and leverage. Record the peer list, sample size, statistic used, and dispersion; a peer median can be more robust than a mean. Define “meaningfully below” and “significantly above” before seeing the result. Negative EPS or EBITDA makes the usual positive-multiple comparison inapplicable. Do not award +1 solely because a denominator is distorted.


Compare to industry averages.

### P/E Ratio

| Condition | Score |
|----------|----------|
| Meaningfully below peers with similar growth | +1 |
| Near peer average | 0 |
| Significantly above peers | -1 |

### EV/EBITDA

| Condition | Score |
|----------|----------|
| Discount to peers | +1 |
| Fairly valued | 0 |
| Premium valuation | -1 |

---

## Step 4: Competitive Advantage (Moat) (-1 to +2)

**Evidence:** Business and segment disclosures, customer concentration, profitability over time, competitor filings, and independent industry evidence. Verify patent claims with [USPTO patent-search resources](https://www.uspto.gov/patents/search). Patent counts alone do not establish economic value, enforceability, remaining protection, or freedom to operate.

Support each moat claim with an observable mechanism and result: retention and renewal behavior for switching costs, unit economics for scale, or durable pricing power for brand. Cross-check management's claims against competitors rather than treating an investor presentation as independent confirmation. The extra moat-factor award is capped at +1 in total, not +1 for each factor.


### Market Position

| Characteristic | Score |
|----------|----------|
| Dominant market leader | +1 |
| Strong niche position | +0.5 |
| Commodity business | -0.5 |
| Weak competitive position | -1 |

### Moat Factors

Award up to +1 total for:

- Brand strength
- Network effects
- Switching costs
- Scale advantages
- Intellectual property
- Regulatory barriers

---

## Step 5: Legislative and Regulatory Analysis (-2 to +2)

**Evidence:** Start with the company's risk factors, legal proceedings, and contingency notes, then verify material claims with the relevant agency, statute, rule, docket, order, or court record. Use the linked source directory below.

Score the **company-specific net economic effect**, not regulation or competition in the abstract. Increased regulation can protect incumbents but also raise compliance costs; deregulation can create opportunity; antitrust action may be an allegation rather than a final finding. Avoid automatically rewarding market concentration or penalizing every increase in competition.

For each material issue, record the authority and document ID, affected business, jurisdiction, current procedural status, publication and effective dates, expected timing, financial mechanism, uncertainty, and exact source link. Distinguish a proposed bill from enacted law, a proposed rule from a final effective rule, and a pending case from a final order. If legal status is unclear, state the uncertainty rather than assuming an outcome.

```text
Regulatory score = Positive legislative sub-score + Negative competition sub-score
Positive sub-score: 0 to +2; negative sub-score: −2 to 0
Combined range: −2 to +2
```

Use a single net view of each issue to avoid counting the same advantage or risk twice. The example lists below are prompts to investigate, not automatic score assignments.


### Monopoly Trend Assessment

#### Positive Legislative Factors (+)

Examples:

- Increased regulation favoring large incumbents
- Licensing requirements
- Infrastructure barriers
- Government procurement preferences
- Industry consolidation approvals
- Patent protections

Scoring:

| Impact | Score |
|----------|----------|
| Strong advantage | +2 |
| Moderate advantage | +1 |
| Neutral | 0 |

#### Competition Trend Assessment (-)

Examples:

- Deregulation
- Antitrust enforcement
- Lower barriers to entry
- Open standards mandates
- Import competition incentives
- Price controls

Scoring:

| Impact | Score |
|----------|----------|
| Severe disadvantage | -2 |
| Moderate disadvantage | -1 |
| Neutral | 0 |

---

## Step 6: Industry Structure (-2 to +2)

**Evidence:** Company and competitor filings, supplier/customer disclosures, [BLS industry and labor data](https://www.bls.gov/data/), [BEA economic and industry data](https://www.bea.gov/data), and relevant regulatory records. Use [FRED](https://fred.stlouisfed.org/) for macroeconomic and financial series, retaining the underlying producer and series identifier.

For each of the five forces, explain the evidence and its likely effect on margins or returns on capital. Apply the same industry boundary and geography to all comparisons. Cite exact datasets or reports in a completed evaluation; a database homepage alone does not substantiate a company market-share claim.


### Porter-Type Assessment

Evaluate:

1. Threat of New Entrants
2. Supplier Power
3. Buyer Power
4. Substitute Products
5. Industry Rivalry

| Outcome | Score |
|----------|----------|
| Favorable structure | +2 |
| Average structure | 0 |
| Highly competitive | -2 |

---

## Step 7: Management Quality (-2 to +2)

**Evidence:** Latest [definitive proxy materials and Schedule 14A disclosures](https://www.ecfr.gov/current/title-17/chapter-II/part-240/section-240.14a-101), relevant [Forms 3/4/5](https://www.investor.gov/introduction-investing/investing-basics/glossary/forms-3-4-and-5), buyback disclosures, acquisition notes, and current reports.

Compare promises with outcomes: acquisition returns and impairments, repurchase prices versus business value, dilution after compensation, debt-funded distributions, related-party transactions, and disclosure quality. Ownership and compensation are evidence of incentives; they are not substitutes for assessing results.


Evaluate:

- Capital allocation
- Share repurchases
- Insider ownership
- Acquisition discipline
- Transparency

| Outcome | Score |
|----------|----------|
| Exceptional | +2 |
| Average | 0 |
| Poor | -2 |

---

## Final Rating Calculation

Final Score =

Financial Quality
+ Balance Sheet
+ Valuation
+ Competitive Advantage
+ Legislative Factors
+ Industry Structure
+ Management Quality

```text
Raw score = Sum of the seven component scores
Final score = max(−10, min(+10, Raw score))
```

Report each component, the raw total, the capped final score, the rating, and the supporting evidence. Do not round away half-points before applying the continuous rating bands. A missing component prevents a fully comparable final score unless an explicitly documented alternative methodology was established beforehand.

---

## Example Interpretation

### Example A: Dominant Software Company

Financial Quality: +3

Balance Sheet: +2

Valuation: -1

Competitive Advantage: +2

Legislative Factors: +1

Industry Structure: +1

Management: +2

Total = +10 (Strong Buy)

Reasoning:

- Strong recurring revenue
- High margins
- Network effects
- Regulatory advantages
- Industry consolidation trend

---

### Example B: Commodity Producer

Financial Quality: 0

Balance Sheet: -1

Valuation: +1

Competitive Advantage: -1

Legislative Factors: -1

Industry Structure: -2

Management: 0

Total = -4 (Sell)

Reasoning:

- Weak moat
- Cyclical earnings
- Heavy competition
- Unfavorable regulatory environment

---

## Linked Data and Regulatory Source Directory

### Company Filings and Supporting Documents

| Source | Data to collect | How to use it |
|:---|:---|:---|
| [SEC EDGAR filing search](https://www.sec.gov/edgar/search/) | Actual 10-K, 10-Q, 8-K, DEF 14A, amendments, ownership filings, and foreign-issuer reports as applicable | Search by legal company name, ticker, or CIK; retain the specific filing link and date |
| [SEC public-data APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | Filing histories and tagged financial facts | Check units, period, fiscal year, context, and amendments against the filing; not every useful fact is standardized or tagged |
| Company's official investor-relations website | Shareholder annual reports, earnings releases, presentations, dividend history, and company-hosted calls/transcripts | Identify the official site from the issuer's corporate identity; link the actual document in a completed evaluation. No company-specific URL is supplied because no ticker has been selected. |
| Issuer release, conference-call recording, or identified transcript provider | Management explanations, guidance, and questions | Separate management forecasts from historical audited results; record the call date and transcript source |
| [Nasdaq historical prices](https://www.nasdaq.com/market-activity/quotes/historical), or a documented exchange/broker feed | Share price and date; price adjustment convention | Ratios may be provider-calculated and use different dates. Recalculate key ratios from disclosed inputs; avoid mismatching split-adjusted prices and share counts. |

For TTM revenue, net income, or cash flow with cumulative interim reporting, a common construction is **latest full fiscal year + current-year interim period − matching prior-year interim period**. Do not add cumulative year-to-date figures as though they were separate quarters. Account for fiscal-year changes and restatements. EPS and changing share counts require a separate consistency check.

### Legislation, Rules, and Competition

| Agency or public source | Direct source link | What it establishes |
|:---|:---|:---|
| **SEC** | [Rules, regulations, and staff guidance](https://www.sec.gov/rules-regulations) | Securities disclosure and related regulatory materials; distinguish rules, proposals, and staff interpretations |
| **Congress / Library of Congress** | [Congress.gov](https://www.congress.gov/) | Bill text, actions, and enacted-law references; an introduced bill is not an enacted law |
| **Office of the Federal Register / Government Publishing Office** | [FederalRegister.gov](https://www.federalregister.gov/) and [eCFR](https://www.ecfr.gov/) | Rulemaking documents and consolidated regulatory text; verify effective dates, amendments, and applicable historical versions. Use the official publication link for formal legal-text verification. |
| **Participating federal agencies' docket portal** | [Regulations.gov](https://www.regulations.gov/) and [EPA explanation of docket access](https://www.epa.gov/dockets/access-epa-dockets) | Docket documents and public comments; comments do not themselves establish adopted policy |
| **Federal Trade Commission (FTC)** | [Cases and proceedings](https://www.ftc.gov/legal-library/browse/cases-proceedings) | Competition and consumer-protection matters, with documents and case status |
| **Department of Justice, Antitrust Division** | [Antitrust case filings](https://www.justice.gov/atr/antitrust-case-filings-alpha) | Complaints, other case filings, and judgments where available; inspect the document and procedural status |
| **U.S. Patent and Trademark Office (USPTO)** | [Patent-search resources](https://www.uspto.gov/patents/search) | Patent records to investigate claimed intellectual-property protection |

Congress.gov, FRED, and the rulemaking portals are sources of evidence, not all regulatory agencies. Agency announcements and complaints are not interchangeable with final rules, orders, or court decisions. For state or non-U.S. exposure, add the relevant jurisdiction's legislature, regulator, and court records.

### Industry-Specific Agencies and Data

Use the agencies relevant to the company's business rather than assuming the SEC covers all operating regulation.

| Industry or exposure | Agency and source | Typical research use |
|:---|:---|:---|
| Drugs and regulated health products | [Food and Drug Administration (FDA)](https://www.fda.gov/) and [drug approvals and databases](https://www.fda.gov/drugs/development-approval-process-drugs/drug-approvals-and-databases) | Product-approval status, labeling, safety actions, and product-specific records |
| Communications | [Federal Communications Commission (FCC)](https://www.fcc.gov/) | Communications rules, licensing, and relevant proceedings |
| Interstate energy markets and infrastructure | [Federal Energy Regulatory Commission (FERC)](https://www.ferc.gov/) | Relevant energy proceedings, orders, and regulated-market issues; state utility commissions may also matter |
| Environmental compliance | [Environmental Protection Agency (EPA) dockets](https://www.epa.gov/dockets/access-epa-dockets) | Relevant environmental rulemaking and docket evidence |
| Banking | [FDIC financial/regulatory data](https://banks.data.fdic.gov/bankfind-suite/financialreporting/report) | Bank-level capital, assets, earnings, and credit-quality evidence; add the institution's relevant primary supervisor |
| Economy, labor, rates, and industry demand | [BLS](https://www.bls.gov/data/), [BEA](https://www.bea.gov/data), [FRED](https://fred.stlouisfed.org/) | Industry context, labor costs, economic activity, inflation, and financial conditions; retain exact series and release dates |

Some agency portals restrict automated access or require an interactive browser. A portal's presence in this directory does not imply that a particular company's license, filing, or case has been examined.

---

## Decision Philosophy

The framework intentionally rewards:

- Durable competitive advantages
- Strong financial performance
- Rational valuation
- Beneficial regulatory positioning

The framework penalizes:

- Excessive debt
- Overvaluation
- Weak competitive moats
- Regulatory threats
- Industries trending toward greater competition and lower returns on capital



## Evidence and Output Template

```text
Company / ticker / CIK / share class:
Valuation date and information cutoff:
Fiscal periods, currency, and accounting basis:
Documents reviewed, with exact links and filing dates:
Peer group and comparison date:

Component                  Score    Evidence / exact source / rationale
Financial quality          ...      ...
Balance sheet              ...      ...
Valuation                  ...      ...
Competitive advantage      ...      ...
Legislation/regulation     ...      ...
Industry structure         ...      ...
Management quality         ...      ...

Raw total:
Capped final score and continuous-band rating:
Missing evidence, inapplicable measures, and methodology changes:
Principal thesis and strongest counterargument:
Developments that would change the score:
```

The two company examples above illustrate the scoring arithmetic only. They are not evaluations of identified securities and do not have company-specific source records. In an actual evaluation, connect each material score to the exact evidence rather than citing only this framework or a source homepage.

<!--
DOCUMENT VERSION AND RECREATION METADATA
Version: 1.0
Created: 2026-11-08
Last revised: 2026-11-08
Sources reviewed: 2026-11-08
Timezone: America/Chicago
Source: User-supplied Corporate Investment Evaluation Framework text; no source version specified.
Revision history:
1.0 (2026-11-08): Added front-of-document forms guide, regulator and data links, filing navigation, evidence guidance, formulas, source directory, and output template. Clarified heuristic scoring, corrected two component-range labels, removed overlap in the revenue bands, and explained fractional ratings and incomplete evidence. Preserved seven components and original example totals.
Visibility: This comment is hidden in ordinary rendered Markdown, not confidential or encrypted.

VERBATIM USER REQUEST
Read the document above. Lets improve the document above by adding links to the reference to the forms and sources of data. Add an explanation at the front of the documentation the forms required for this framework and the reason for their uses making sure you provide the links to the regulatory agencies. Add a hidden section with versioning, dates, and a complete prompt to recreate this document.

COMPLETE RECREATION PROMPT
Create a downloadable Markdown document named corporate-investment-evaluation-framework.md using the complete original source embedded below. Title it Corporate Investment Evaluation Framework (Using SEC 10-K and Annual Reports). Preserve the seven-component investment framework, original qualitative examples, decision philosophy, and main scoring tables. Improve its references, source usability, and internal consistency. Use document version 1.0 and creation/review date November 8, 2026, America/Chicago, for an archival recreation; later revisions should increment the version, record the new date, preserve a change log, and reverify current sources. This is a methodology guide, not an evaluation of a selected ticker.

Put the explanation of required research documents at the front, before the Purpose and scoring sections. Explain what each form contains, why it supplies evidence for the framework, and whether it is core or conditional. Link the SEC regulator, actual EDGAR search, blank official forms and instructions for 10-K, 10-Q, 8-K, Schedule 14A requirements for DEF 14A, the SEC's shareholder-annual-report explanation, and the guide to using EDGAR. Distinguish a blank form from a completed company filing; annual report from 10-K; audited statements from the rest of the reporting package; and research requirements from legal filing obligations. Explain the first-three-quarters role of 10-Q without adding unnecessary deadline rules. Include conditional Forms 3/4/5, amendments, foreign-issuer 20-F/40-F/6-K, bank regulatory data, and event-specific agency evidence. Explain where to look in a 10-K and 10-Q and how to follow incorporated proxy information.

Use primary sources, browse to verify references, and place descriptive Markdown links near claims or in source tables. Do not invent company-specific investor-relations URLs because no ticker is supplied. Instead explain how to locate and record exact company documents. Link SEC public APIs for submissions and XBRL, explain that automated facts need period/unit/context checks, and do not require a paid data service. Link Nasdaq historical data or a documented market-data alternative for dated prices. Explain exact evidence logging: legal name, ticker, CIK, class, currency, fiscal year, price date, information cutoff, document URL, form, filing date, period, item/page/note, value/finding, and adjustments. Historical analyses must respect publication dates.

Add short evidence-and-calculation guidance beneath each of the seven component headings. Define revenue CAGR over an explicit 3-5-year window; FCF as operating cash flow minus capital expenditures; interest-bearing debt/common equity (disclose lease treatment); current assets/current liabilities; P/E using TTM diluted EPS; market cap as price times shares; simplified EV as market cap plus debt, preferred equity and noncontrolling interests minus cash; EBITDA from net income plus tax, interest, depreciation and amortization; EV/TTM EBITDA; FCF/market cap; and annual dividends/share divided by price, with trailing versus indicated basis stated. Explain negative denominators, changing shares, cumulative interim TTM construction, non-GAAP reconciliation, and industry exceptions. Define research choices rather than presenting arbitrary thresholds as SEC rules.

Preserve original scoring as far as possible and transparently fix inconsistencies: Step 4's listed rules span -1 to +2, so label that actual range; Step 5 combines positive [0,+2] and negative [-2,0] sub-scores and therefore spans -2 to +2, not -3 to +3. The total raw range is -14 to +15. Keep raw total visible and cap the final total using max(-10,min(10,raw)). Make revenue bands nonoverlapping: >15% +1; 5%-15% inclusive +.5; 0% to below5% zero; negative -1. Keep the original rating table as integer examples, with continuous fractional interpretation: 0<s<4 Weak Buy, 4<=s<8 Buy, 8<=s<=10 Strong Buy; mirror negatives, and exactly0 Neutral. Zero means balanced rubric points, not proof of fair value. Permit +/-1 for explained intermediate industry/management qualitative judgments, preserving the software example's +1 industry score. Missing or inapplicable data is not automatically0: disclose incomplete scoring or an explicit pre-established alternative rubric. Mark the scoring system as heuristic rather than calibrated. Retain the original example arithmetic: software [3,2,-1,2,1,1,2] totals10; commodity [0,-1,1,-1,-1,-2,0] totals-4.

For competition and legislation, preserve the source's examples as investigation prompts but clarify that effects are company-specific, not automatic rewards for regulation or penalties for competition. Separate bills from laws, proposed rules from final effective rules, and allegations/pending litigation from final findings. Log jurisdiction, authority, IDs, status, effective dates, timing, financial mechanism and uncertainty. Avoid double-counting moat, industry, and regulatory effects. Add a directory linking Congress.gov, FederalRegister.gov, eCFR, Regulations.gov, FTC cases, DOJ Antitrust case filings, USPTO search, FDA, FCC, FERC, EPA dockets, FDIC BankFind, BLS, BEA and FRED, with the purpose of each. Distinguish portals and data publishers from regulators. Mention relevant state/non-U.S. authorities as needed without claiming the guide examines every regulator. For formal rule text, use official publication links; check historical versions where relevant.

Use these reference URLs, rechecking and replacing broken routes with verified official equivalents:
https://www.sec.gov/
https://www.sec.gov/edgar/search/
https://www.sec.gov/search-filings
https://www.sec.gov/search-filings/edgar-search-assistance/using-edgar-research-investments
https://www.sec.gov/files/form10-k.pdf
https://www.sec.gov/files/form10-q.pdf
https://www.sec.gov/files/form8-k.pdf
https://www.ecfr.gov/current/title-17/chapter-II/part-240/section-240.14a-101
https://www.investor.gov/introduction-investing/investing-basics/glossary/annual-report
https://www.investor.gov/introduction-investing/investing-basics/glossary/forms-3-4-and-5
https://www.sec.gov/about/divisions-offices/division-corporation-finance/international-business-rules-regulations-forms
https://www.sec.gov/search-filings/edgar-application-programming-interfaces
https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide
https://www.sec.gov/rules-regulations/staff-guidance/corporation-finance-interpretations/non-gaap-financial-measures
https://www.fidelity.com/learning-center/trading-investing/fundamental-analysis/company-valuation-ratios
https://www.nasdaq.com/market-activity/quotes/historical
https://www.sec.gov/rules-regulations
https://www.congress.gov/
https://www.federalregister.gov/
https://www.ecfr.gov/
https://www.regulations.gov/
https://www.ftc.gov/legal-library/browse/cases-proceedings
https://www.justice.gov/atr/antitrust-case-filings-alpha
https://www.uspto.gov/patents/search
https://www.fda.gov/
https://www.fda.gov/drugs/development-approval-process-drugs/drug-approvals-and-databases
https://www.fcc.gov/
https://www.ferc.gov/
https://www.epa.gov/dockets/access-epa-dockets
https://banks.data.fdic.gov/bankfind-suite/financialreporting/report
https://www.bls.gov/data/
https://www.bea.gov/data
https://fred.stlouisfed.org/

Finish with an evidence/output template. Verify arithmetic, rating boundaries, source references, Markdown tables and the hidden metadata. State that agency directory links are discovery aids; completed evaluations must cite exact company filings and agency records. Create one downloadable Markdown file and keep the user's original attachment unchanged. Add a final HTML comment, hidden in ordinary rendered Markdown but visible in source, containing version, creation and review dates, timezone, revision history, verbatim user request, this complete recreation prompt, and the full original framework below. Do not put private filesystem locations into the deliverable. The embedded original makes the recreation prompt self-contained; it does not require access to this chat or the original attachment.

FULL ORIGINAL FRAMEWORK TO USE AS THE SOURCE
# Corporate Investment Evaluation Framework (Using SEC 10-K and Annual Reports)

## Purpose

This framework evaluates any publicly traded company using SEC 10-K filings, annual reports, market statistics, valuation ratios, financial strength metrics, competitive positioning, and legislative/regulatory factors.

The output is a score from **-10 to +10**:

| Score Range | Action | Interpretation |
|------------|--------|----------------|
| +8 to +10 | Strong Buy | Exceptional fundamentals and favorable industry conditions |
| +4 to +7 | Buy | Attractive risk/reward profile |
| +1 to +3 | Weak Buy | Modestly favorable |
| 0 | Neutral | Fairly valued and balanced outlook |
| -1 to -3 | Weak Sell | Mild concerns |
| -4 to -7 | Sell | Significant risks or overvaluation |
| -8 to -10 | Strong Sell | Severe deterioration or major overvaluation |

---

# Step 1: Financial Quality Score (-3 to +3)

## Revenue Growth

| Metric | Score |
|----------|----------|
| >15% CAGR | +1 |
| 5-15% CAGR | +0.5 |
| 0-5% CAGR | 0 |
| Negative | -1 |

## Earnings Growth

| Metric | Score |
|----------|----------|
| Strong multi-year EPS growth | +1 |
| Stable EPS | 0 |
| Declining EPS | -1 |

## Cash Flow Quality

| Metric | Score |
|----------|----------|
| Consistent FCF growth | +1 |
| Stable FCF | 0 |
| Negative FCF trend | -1 |

---

# Step 2: Balance Sheet Strength (-2 to +2)

## Debt Analysis

| Metric | Score |
|----------|----------|
| Debt/Equity < 0.5 | +1 |
| Debt/Equity 0.5-1.5 | 0 |
| Debt/Equity > 1.5 | -1 |

## Liquidity

| Metric | Score |
|----------|----------|
| Current Ratio > 2 | +1 |
| Current Ratio 1-2 | 0 |
| Current Ratio < 1 | -1 |

---

# Step 3: Valuation (-2 to +2)

Compare to industry averages.

## P/E Ratio

| Condition | Score |
|----------|----------|
| Meaningfully below peers with similar growth | +1 |
| Near peer average | 0 |
| Significantly above peers | -1 |

## EV/EBITDA

| Condition | Score |
|----------|----------|
| Discount to peers | +1 |
| Fairly valued | 0 |
| Premium valuation | -1 |

---

# Step 4: Competitive Advantage (Moat) (-2 to +2)

## Market Position

| Characteristic | Score |
|----------|----------|
| Dominant market leader | +1 |
| Strong niche position | +0.5 |
| Commodity business | -0.5 |
| Weak competitive position | -1 |

## Moat Factors

Award up to +1 total for:

- Brand strength
- Network effects
- Switching costs
- Scale advantages
- Intellectual property
- Regulatory barriers

---

# Step 5: Legislative and Regulatory Analysis (-3 to +3)

## Monopoly Trend Assessment

### Positive Legislative Factors (+)

Examples:

- Increased regulation favoring large incumbents
- Licensing requirements
- Infrastructure barriers
- Government procurement preferences
- Industry consolidation approvals
- Patent protections

Scoring:

| Impact | Score |
|----------|----------|
| Strong advantage | +2 |
| Moderate advantage | +1 |
| Neutral | 0 |

### Competition Trend Assessment (-)

Examples:

- Deregulation
- Antitrust enforcement
- Lower barriers to entry
- Open standards mandates
- Import competition incentives
- Price controls

Scoring:

| Impact | Score |
|----------|----------|
| Severe disadvantage | -2 |
| Moderate disadvantage | -1 |
| Neutral | 0 |

---

# Step 6: Industry Structure (-2 to +2)

## Porter-Type Assessment

Evaluate:

1. Threat of New Entrants
2. Supplier Power
3. Buyer Power
4. Substitute Products
5. Industry Rivalry

| Outcome | Score |
|----------|----------|
| Favorable structure | +2 |
| Average structure | 0 |
| Highly competitive | -2 |

---

# Step 7: Management Quality (-2 to +2)

Evaluate:

- Capital allocation
- Share repurchases
- Insider ownership
- Acquisition discipline
- Transparency

| Outcome | Score |
|----------|----------|
| Exceptional | +2 |
| Average | 0 |
| Poor | -2 |

---

# Final Rating Calculation

Final Score =

Financial Quality
+ Balance Sheet
+ Valuation
+ Competitive Advantage
+ Legislative Factors
+ Industry Structure
+ Management Quality

Clamp result between -10 and +10.

---

# Example Interpretation

## Example A: Dominant Software Company

Financial Quality: +3

Balance Sheet: +2

Valuation: -1

Competitive Advantage: +2

Legislative Factors: +1

Industry Structure: +1

Management: +2

Total = +10 (Strong Buy)

Reasoning:

- Strong recurring revenue
- High margins
- Network effects
- Regulatory advantages
- Industry consolidation trend

---

## Example B: Commodity Producer

Financial Quality: 0

Balance Sheet: -1

Valuation: +1

Competitive Advantage: -1

Legislative Factors: -1

Industry Structure: -2

Management: 0

Total = -4 (Sell)

Reasoning:

- Weak moat
- Cyclical earnings
- Heavy competition
- Unfavorable regulatory environment

---

# Required Data Sources

## SEC Filings

- Form 10-K
- Form 10-Q
- Proxy Statement (DEF 14A)
- 8-K filings

## Company Documents

- Annual Reports
- Investor Presentations
- Earnings Transcripts

## Market Data

- Share Price
- Market Capitalization
- Enterprise Value
- P/E Ratio
- EV/EBITDA
- Free Cash Flow Yield
- Dividend Yield

## Regulatory Sources

- Federal legislation
- Agency rulemaking
- Antitrust actions
- Industry-specific regulations

---

# Decision Philosophy

The framework intentionally rewards:

- Durable competitive advantages
- Strong financial performance
- Rational valuation
- Beneficial regulatory positioning

The framework penalizes:

- Excessive debt
- Overvaluation
- Weak competitive moats
- Regulatory threats
- Industries trending toward greater competition and lower returns on capital

END DOCUMENT VERSION AND RECREATION METADATA
-->

## 
### 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

A man's first duty is to his own conscience and honor; the party and country come second to that, and never first. <br/>
**- Mark Twain** <br/>

##

An enemy will agree, but a friend will argue. <br/>
**- Russian Proverb** <br/>

##

It's dark becuase you're trying too hard.
Lightly child, lightly. Learn to do everything lightly.
Yes, feel lightly even though you're feeling deeply.
Just lightly let things happen and lightly cope with them. <br/>
**- Aldous Huxley** <br/>

##

No one can see you exactly as you are;
everyone understands you only as much as their own knowledge allows. <br/>
**- Saadi Shirazi** <br/>

##

Whenever you find yourself on the side of the majority,
it is time to pause and reflect. <br/>
**- Mark Twain** <br/>

##

If everything you offered was not enough,
offer your absense. <br/>
**- Mario Benedetti** <br/>

##

Strike the monster while it is still a monster.
Once you understand its pain, your hand will begin to weaken. <br/>
**- Friedrich Nietzsche** <br/>

##

**Assorted Perspectives** <br/>
[Rebel Capitalist](https://www.youtube.com/@RebelCapitalistChannel) <br/>








##