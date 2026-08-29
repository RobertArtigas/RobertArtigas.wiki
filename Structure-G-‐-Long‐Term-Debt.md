# The Long-Term Debt Structural Cycle

## Credit expansion, leverage, debt-service saturation, crisis, resolution, balance-sheet repair, statistical testing, and comparison with Dalio, Glubb, Samuel Benner, Robert Brenner, the Kondratiev K-Wave, and the World Order cycle

> **Scope:** This reference explains the long-term debt cycle as a recurring structural process in which credit expands, leverage and debt service increase, financing becomes fragile, a shock or policy change exposes the fragility, and debts are repaid, defaulted, restructured, transferred, inflated away, or supported until balance sheets recover. It provides phase definitions, examples, equations, measurable transition rules, historical cases, comparisons, references, and data sources.
>
> **Scientific status:** A long-term debt cycle is not a universally fixed-period law. Research strongly supports recurring credit booms, leveraged asset-price cycles, banking crises, sovereign-debt crises, and prolonged balance-sheet repair. Evidence for a regular 50–100-year clock is much weaker. The framework should therefore test mechanisms and regimes rather than assume a calendar.
>
> **Terminology note:** “LT Debt” means **long-term debt** in this document. The historical market-cycle writer was **Samuel Benner**. **Robert Brenner** is a separate economic historian.
>
> **Use warning:** This is an educational and research framework, not investment, lending, legal, or fiscal advice. High debt does not by itself establish insolvency, and no numerical threshold works in every monetary and institutional system.

---

## Contents

1. [Executive summary](#executive-summary)
2. [What is the long-term debt cycle?](#what-is-the-long-term-debt-cycle)
3. [Theoretical foundations](#theoretical-foundations)
4. [Debt types and why they resolve differently](#debt-types-and-why-they-resolve-differently)
5. [Three useful phase models](#three-useful-phase-models)
6. [Phase 1: Reset, repair, and low leverage](#phase-1-reset-repair-and-low-leverage)
7. [Phase 2: Productive credit expansion](#phase-2-productive-credit-expansion)
8. [Phase 3: Broad leveraged expansion](#phase-3-broad-leveraged-expansion)
9. [Phase 4: Speculative saturation and debt-service pressure](#phase-4-speculative-saturation-and-debt-service-pressure)
10. [Phase 5: Trigger, rollover stress, and peak](#phase-5-trigger-rollover-stress-and-peak)
11. [Phase 6: Contraction, deleveraging, and debt deflation](#phase-6-contraction-deleveraging-and-debt-deflation)
12. [Phase 7: Resolution, transfer, and reflation](#phase-7-resolution-transfer-and-reflation)
13. [Phase 8: Balance-sheet recovery and institutional reset](#phase-8-balance-sheet-recovery-and-institutional-reset)
14. [Historical cycle 1: United States, 1920s through postwar normalization](#historical-cycle-1-united-states-1920s-through-postwar-normalization)
15. [Historical cycle 2: Latin American external-debt cycle](#historical-cycle-2-latin-american-external-debt-cycle)
16. [Historical cycle 3: Japan's property-credit cycle and balance-sheet recession](#historical-cycle-3-japans-property-credit-cycle-and-balance-sheet-recession)
17. [Historical cycle 4: Global Financial Crisis and private-to-public transfer](#historical-cycle-4-global-financial-crisis-and-private-to-public-transfer)
18. [Historical cycle 5: Euro-area sovereign-bank feedback](#historical-cycle-5-euro-area-sovereign-bank-feedback)
19. [Transition map and resolution pathways](#transition-map-and-resolution-pathways)
20. [Statistical implementation framework](#statistical-implementation-framework)
21. [Worked statistical examples](#worked-statistical-examples)
22. [Comparison with Dalio, Glubb, Samuel Benner, Robert Brenner, the K-Wave, and World Order](#comparison-with-dalio-glubb-samuel-benner-robert-brenner-the-k-wave-and-world-order)
23. [Unified nested-cycle framework](#unified-nested-cycle-framework)
24. [Criticisms, limitations, and falsification](#criticisms-limitations-and-falsification)
25. [References and data sources](#references-and-data-sources)

---

## Executive summary

Debt allows spending and investment to occur before the corresponding income is earned. For one unit, debt is a liability; for another, it is an asset. Credit can increase productive capacity, smooth consumption, finance housing, stabilize emergencies, or fund public infrastructure. It becomes structurally fragile when future cash flows, refinancing, collateral values, or government revenue cannot reliably support promised payments.

The long-term debt cycle is best understood as an interaction among:

- the **stock of debt**;
- the **flow of new credit**;
- borrower **income and cash flow**;
- **interest rates**, maturities, and refinancing needs;
- collateral and other **asset prices**;
- the currency in which debt is denominated;
- bank and shadow-bank leverage;
- government fiscal and monetary capacity;
- creditor confidence; and
- the distribution of losses among debtors, creditors, taxpayers, savers, and money holders.

This document uses eight structural phases:

1. **Reset, repair, and low leverage**
2. **Productive credit expansion**
3. **Broad leveraged expansion**
4. **Speculative saturation and debt-service pressure**
5. **Trigger, rollover stress, and peak**
6. **Contraction, deleveraging, and debt deflation**
7. **Resolution, transfer, and reflation**
8. **Balance-sheet recovery and institutional reset**

The phase sequence is conditional, not mechanical. A country may skip a severe crisis if regulation tightens early, incomes catch up, inflation reduces fixed nominal burdens, equity replaces debt, or restructuring is orderly. Conversely, debt can move from households and firms to banks, then to government or a central bank without disappearing from the consolidated system.

Three distinctions are essential:

1. **Debt stock is not debt service.** A large stock with long maturity and low fixed rates can be easier to carry than a smaller floating-rate or short-maturity stock.
2. **Domestic-currency debt is not foreign-currency debt.** A currency issuer has different tools than a borrower that must obtain foreign currency.
3. **Gross debt is not net worth.** Assets, collateral quality, tax capacity, maturity, and distribution matter—although assets may be illiquid or lose value during crisis.

The most reliable warning signals in the empirical literature combine rapid credit growth with property prices, debt-service ratios, underwriting deterioration, maturity or currency mismatches, and falling lender risk premiums. Schularick and Taylor find that credit growth predicts financial crises in long historical samples. Drehmann, Borio, and Tsatsaronis characterize the financial cycle through joint medium-term movements in credit and property prices. Jordà, Schularick, and Taylor show that credit-financed asset bubbles—especially housing bubbles—are more dangerous than unleveraged price booms.

A responsible statistical framework should not declare a crisis from one debt-to-GDP level. It should estimate phase probabilities from several independent indicator families, require persistent multi-quarter or multi-year confirmation, distinguish private, public, and external balance sheets, and compare results with simple non-cyclical models.

---

## What is the long-term debt cycle?

## Debt, credit, and money are related but different

- **Credit** is purchasing power granted in exchange for a promise of future payment.
- **Debt** is the outstanding contractual liability created by prior borrowing.
- **Money** is a generally accepted settlement asset; bank deposits are also liabilities of banks and money-like assets of depositors.
- **Leverage** is exposure financed with debt relative to equity, assets, income, or cash flow.

New lending adds purchasing power when the loan is made. Repayment removes the liability and the corresponding creditor asset; default writes down both, unless another institution absorbs the loss.

## Long-term does not mean every debt has a long maturity

“Long-term debt cycle” refers to the duration of the aggregate buildup and resolution, not the maturity of an individual bond or loan. Short-term borrowing can accumulate for decades through repeated refinancing and become the most fragile portion of a long cycle.

## The long-term cycle versus the business cycle

| Feature | Ordinary business/short credit cycle | Long-term debt or financial cycle |
|---|---|---|
| Typical horizon | Several years | Often one to several decades; no fixed length |
| Main movement | Inventories, spending, employment, policy rates | Leverage, collateral, property prices, financial structure, debt service |
| Normal policy response | Rate cuts, automatic stabilizers, temporary fiscal support | May require recapitalization, restructuring, monetization, repression, default, or long repair |
| Recovery | Often relatively quick | Frequently slower after banking and balance-sheet crises |
| Core constraint | Current demand and inflation | Solvency, collateral, rollover, confidence, institutional loss allocation |

BIS research generally describes the financial cycle as longer than the traditional business cycle, often using medium-term joint movements of credit and property prices. That is empirically more specific than a century-long debt clock.

## The cycle is a balance-sheet process

The same debt ratio can mean different things at different phases. Early in expansion, borrowing may finance assets and cash flows that grow faster than debt service. Late in expansion, refinancing and asset appreciation may be needed merely to keep the structure functioning. The relevant question is not only “How much is owed?” but:

```text
Who owes what, to whom, in which currency, at what rate,
with what maturity and collateral, supported by which cash flow,
and who absorbs the loss if the promise cannot be honored?
```

---

## Theoretical foundations

## Ray Dalio: short-term cycles nested inside a long-term debt cycle

Dalio's public framework distinguishes a short-term debt cycle—roughly associated with the business cycle—from a long-term process in which successive policy easings and credit expansions raise debt and lower interest rates until conventional easing becomes constrained. His *Principles for Navigating Big Debt Crises* distinguishes archetypal **deflationary** and **inflationary** debt crises and discusses four broad levers:

- austerity or spending restraint;
- debt defaults and restructurings;
- transfers of wealth and income; and
- money creation or monetization.

The useful insight is that the mix and sequencing of resolution tools determine whether deleveraging is disorderly or comparatively balanced. Dalio's stage dating is a practitioner framework, not a universally accepted econometric law.

## Irving Fisher: debt-deflation feedback

Fisher's 1933 debt-deflation theory explains how over-indebtedness and falling prices can reinforce one another. Forced selling lowers asset prices; falling prices raise the real burden of nominal debt; net worth and profits weaken; bankruptcies, output contraction, and pessimism deepen the decline. Individually rational repayment can therefore worsen aggregate debt burdens if income and prices fall faster than nominal debt.

## Hyman Minsky: stability can change financing behavior

Minsky's financial-instability hypothesis distinguishes:

- **Hedge finance:** expected cash flow covers interest and principal.
- **Speculative finance:** cash flow covers interest but refinancing is needed for principal.
- **Ponzi finance:** cash flow does not cover interest; continued borrowing or asset appreciation is required.

Prolonged stability can encourage movement from hedge toward speculative and Ponzi positions as margins of safety shrink. These are cash-flow definitions, not moral labels.

## Charles Kindleberger: displacement, boom, euphoria, distress, revulsion

Kindleberger's history of financial crises emphasizes a displacement that opens new profit opportunities, credit expansion, speculative enthusiasm, distress, and panic or revulsion. It helps explain behavioral and institutional amplification around the leverage process.

## Claudio Borio and BIS financial-cycle research

Borio and colleagues emphasize self-reinforcing interactions among perceptions of risk and value, risk-taking, financing constraints, credit, and property prices. Their work distinguishes the medium-term financial cycle from the shorter business cycle and supports use of credit-to-GDP gaps, property-price gaps, and debt-service ratios as early-warning indicators—with important measurement limitations.

## Schularick, Taylor, and Jordà: macrofinancial history

Long-run cross-country research finds that rapid credit growth is a meaningful predictor of financial crises and that highly leveraged recessions tend to be more severe. Mortgage lending became a large component of modern bank balance sheets, making property-credit interactions especially important.

## Reinhart and Rogoff: varieties and recurrence of financial crises

Historical work by Carmen Reinhart and Kenneth Rogoff documents sovereign default, banking crises, inflation, currency crashes, and debt overhangs across long periods. The broad recurrence is valuable; individual numerical thresholds should not be treated as universal causal laws.

## Reinhart and Sbrancia: financial repression

Reinhart and Sbrancia show how negative real interest rates, regulated financial systems, capital controls, and captive demand for government securities contributed to postwar public-debt reduction in several advanced economies. This is a transfer from creditors and savers to debtors, not costless debt disappearance.

## Richard Koo: balance-sheet recession

Koo's balance-sheet-recession framework emphasizes that after an asset-price collapse, private firms may prioritize debt repayment even at very low interest rates. Monetary easing can become less effective when willing borrowers focus on repairing net worth, placing more of the demand burden on fiscal policy.

## Sovereign debt sustainability

The IMF's debt-sustainability frameworks decompose public-debt changes into the primary balance, real interest-growth differential, exchange-rate effects, and stock-flow adjustments. Sustainability is probabilistic and institution-specific; it depends on the debt path, gross financing needs, maturity, currency, investor base, contingent liabilities, fiscal credibility, and shock exposure.

---

## Debt types and why they resolve differently

## Household debt

Common forms include mortgages, auto loans, credit cards, student loans, and consumer credit. Key constraints are income, employment, interest resets, housing values, loan-to-value ratios, and bankruptcy law.

## Nonfinancial corporate debt

Corporate debt can finance productive investment, acquisitions, share repurchases, inventories, or losses. Important variables include interest coverage, leverage, free cash flow, maturity walls, covenant quality, profitability, and currency mismatch.

## Financial-sector debt and leverage

Banks and shadow banks borrow short and lend or invest longer. Fragility arises from liquidity mismatch, opacity, correlated collateral, wholesale funding, derivatives exposures, and thin equity. Bank debt can become public debt if the state guarantees deposits, recapitalizes institutions, or absorbs impaired assets.

## Sovereign local-currency debt

A government borrowing in a currency issued by its own central bank has more nominal payment capacity than a foreign-currency borrower, but it still faces inflation, exchange-rate, political, legal, and confidence constraints. Monetization changes the form and distribution of the burden; it does not create real resources.

## Sovereign foreign-currency debt

The borrower must earn, borrow, or obtain foreign currency. Depreciation can sharply raise the local-currency debt burden. Reserves, exports, current-account capacity, maturity, and creditor structure become central.

## External private debt

Banks and corporations may borrow abroad, often in foreign currency. Private external losses can migrate to the sovereign if guarantees, bank rescue, or exchange-rate defense are used.

## Contingent and hidden liabilities

Pensions, guarantees, public-private partnerships, local-government vehicles, state enterprises, derivatives, arrears, and off-balance-sheet commitments may emerge during stress. Official gross-debt series can understate or misclassify them.

## Debt map

| Borrower | Primary repayment source | Main late-cycle risk | Typical resolution tools |
|---|---|---|---|
| Household | Wages and income | Unemployment, rate reset, negative equity | Modification, foreclosure, bankruptcy, transfer support |
| Corporation | Operating cash flow | Profit decline, rollover wall, FX mismatch | Equity raise, asset sale, restructuring, insolvency |
| Bank/shadow bank | Asset cash flows and funding | Run, collateral haircut, insolvency | Liquidity, resolution, recapitalization, guarantee |
| Local-currency sovereign | Taxes, issuance, monetary system | Inflation, term premium, fiscal dominance | Primary adjustment, growth, repression, monetization, restructuring |
| Foreign-currency sovereign | Exports, reserves, foreign finance | Sudden stop and depreciation | External support, restructuring, controls, export adjustment |

---

## Three useful phase models

## 1. Simple two-phase model

- **Leveraging:** debt and credit grow faster than income; collateral and spending often rise.
- **Deleveraging:** debt burdens fall or are transferred through repayment, default, inflation, restructuring, growth, or policy intervention.

This is clear but too coarse for transition analysis.

## 2. Minsky's financing postures

| Posture | Cash-flow definition | Structural interpretation |
|---|---|---|
| Hedge | Income covers interest and principal | Early/healthy expansion |
| Speculative | Income covers interest, but principal must be refinanced | Mature expansion and rollover dependence |
| Ponzi | Income does not cover interest; new financing or asset gains are required | Late-cycle fragility |

These postures can coexist. The phase question concerns their prevalence and network importance.

## 3. Eight-stage integrated structural model

| Integrated phase | Main balance-sheet condition | Dominant behavior |
|---|---|---|
| 1. Reset/low leverage | Debt service low; lenders cautious | Repair and rebuilding |
| 2. Productive expansion | Credit and income grow together | Investment and prudent risk taking |
| 3. Broad leverage | Credit and collateral outpace income | Balance-sheet expansion |
| 4. Saturation | Debt service rises; underwriting weakens | Refinancing and speculation |
| 5. Trigger/peak | Funding cost or availability changes | Rollover stress and forced repricing |
| 6. Contraction | Credit shrinks; defaults and asset sales rise | Deleveraging and debt deflation |
| 7. Resolution | Losses allocated or socialized | Restructuring, support, inflation, transfer |
| 8. Recovery/reset | Net worth and cash flow recover | Recapitalization and institutional reform |

---

## Phase 1: Reset, repair, and low leverage

### Definition

Debt burdens, asset valuations, and financial structures have been reduced, written down, inflated, restructured, or supported enough that cash flows again exceed mandatory payments. Borrowers and lenders remain cautious because losses are recent.

### Typical conditions

- low private credit growth;
- conservative underwriting and high risk premiums;
- high liquidity preference;
- stronger bank capital or extensive public guarantees;
- impaired but improving borrower net worth;
- weak loan demand despite low policy rates; and
- new regulation or institutional reform.

### Statistical signature

- private debt-to-income stabilizes or falls;
- debt-service ratio below or moving toward its historical mean;
- nonperforming loans peak and decline;
- bank capital ratios rise after loss recognition;
- charge-offs and bankruptcies normalize;
- credit standards remain tight but stop tightening;
- house-price-to-income and price-to-rent ratios normalize; and
- real credit growth turns from negative toward zero.

### Example: United States after the early 1930s crisis

Bank failures, defaults, deflation, institutional reform, recapitalization, and later wartime/postwar nominal growth transformed private and public balance sheets. The transition was neither immediate nor painless; the economy experienced repeated policy and demand shifts.

### Example: Nordic banking-crisis repair in the early 1990s

Loss recognition, bank intervention, recapitalization, and restructuring helped create conditions for recovery. The cases differ by country but illustrate that transparent loss allocation can shorten uncertainty.

### Transition to Phase 2

Require improving cash flow, falling defaults, normalized bank funding, and renewed credit used primarily for income-producing activity—not simply a temporary asset rebound.

---

## Phase 2: Productive credit expansion

### Definition

Credit expands alongside income, investment, employment, and productive capacity. Debt service remains manageable, underwriting retains margins of safety, and borrowers can generally repay from operating cash flow.

### Constructive functions of credit

- business capital expenditure;
- housing supply supported by household income;
- infrastructure and education;
- working capital and inventory finance;
- innovation and firm formation; and
- countercyclical public investment with credible financing.

### Statistical signature

- real credit growth positive but not persistently far above real GDP growth;
- debt-service ratio stable;
- capital formation and productivity improving;
- interest coverage strong;
- loan-to-value and debt-to-income distributions conservative;
- bank capital and provisions adequate;
- defaults and risk premiums declining from stressed levels; and
- credit allocation oriented more toward productive investment than asset turnover.

### Example: postwar reconstruction lending

Credit and public finance supported rebuilding, housing, industrial capacity, and infrastructure in many economies. Controls and institutional structures differed, so the example should not be generalized as an unqualified golden age.

### Transition to Phase 3

Broad leverage begins when credit and collateral values persistently outgrow income and productive investment, or when refinancing and wealth effects become increasingly important drivers of spending.

---

## Phase 3: Broad leveraged expansion

### Definition

Rising collateral, low realized defaults, easing standards, and optimistic expectations reinforce lending. Credit expands beyond productive investment into property, acquisitions, consumption, and financial transactions. Debt service may still appear affordable because interest rates are low and maturities are extended.

### Mechanism

```text
Higher asset prices
    → stronger measured collateral and net worth
    → easier credit and lower perceived risk
    → more buying power
    → higher asset prices
```

### Statistical signature

- credit-to-GDP gap turns positive and broadens;
- credit grows faster than nominal income for several years;
- property prices outpace rents and household income;
- mortgage or real-estate lending share rises;
- lender spreads and volatility decline;
- underwriting standards ease;
- leverage increases in households, firms, or financial intermediaries;
- current-account deficits or foreign borrowing may widen; and
- maturity and liquidity transformation expand.

### Example: Japan in the second half of the 1980s

Rapid credit growth, land and equity appreciation, collateral-based lending, and optimistic expectations reinforced one another before asset prices peaked.

### Example: United States mortgage-credit expansion before 2007

Housing credit, securitization, rising property values, and weaker underwriting expanded household and financial-sector leverage. Aggregate consumer-price inflation did not reveal the buildup.

### Transition to Phase 4

Saturation begins when servicing capacity stops improving even though leverage and asset prices continue rising, or when marginal borrowers increasingly depend on refinancing, low introductory rates, asset sales, or further appreciation.

---

## Phase 4: Speculative saturation and debt-service pressure

### Definition

The debt structure shifts from cash-flow-supported borrowing toward refinancing-dependent and asset-price-dependent positions. New credit produces less real growth, while debt service, refinancing needs, and contingent liabilities increase.

### Minsky interpretation

The distribution of financing postures moves from hedge toward speculative and Ponzi. A structure that appears stable at current rates and prices becomes vulnerable to a modest change in income, rates, haircuts, or exchange rates.

### Statistical signature

- debt-service ratio rises above its historical distribution;
- interest coverage falls and “zombie” refinancing increases;
- short-term debt and maturity walls increase;
- floating-rate or foreign-currency exposure grows;
- house-price-to-income, land-price, or commercial-property valuations become extreme;
- covenant quality deteriorates;
- credit growth remains high while productivity and investment efficiency weaken;
- bank loan-loss provisions appear unusually low relative to risk;
- fiscal interest/revenue and gross financing needs rise; and
- external debt service consumes a growing share of exports or reserves.

### Example: Latin America before the early-1980s external-debt crisis

External borrowing expanded in the 1970s. Higher global interest rates, dollar appreciation, weaker commodity conditions, and rollover pressure exposed foreign-currency and maturity vulnerabilities.

### Example: United States subprime and structured-credit saturation

Later-vintage mortgage quality weakened, refinancing assumptions became more important, and complex securities distributed but did not eliminate underlying credit risk.

### Transition to Phase 5

A peak is confirmed when financing terms change materially: spreads widen, credit standards tighten, collateral prices stop rising, the exchange rate depreciates, deposits or wholesale funding leave, or policy rates pass through to debt service.

---

## Phase 5: Trigger, rollover stress, and peak

### Definition

A shock exposes the gap between promised payments and available cash flow or refinancing. The trigger can be small relative to the accumulated vulnerability. It changes expectations and turns the positive collateral-credit loop into a negative one.

### Possible triggers

- central-bank tightening or higher global interest rates;
- property-price reversal;
- bank, fund, or sovereign default;
- margin or collateral calls;
- exchange-rate depreciation;
- commodity-price shock;
- recession or employment loss;
- political loss of fiscal credibility;
- withdrawal of foreign funding; and
- disclosure of fraud, hidden leverage, or contingent liabilities.

### Statistical signature

- funding and credit spreads jump;
- yield curve or interbank measures show stress;
- lending standards tighten sharply;
- loan origination and securitization fall;
- deposit outflows or central-bank liquidity use rises;
- property transaction volume drops before prices fully adjust;
- rollover ratio and failed auctions deteriorate;
- exchange-rate volatility and reserve losses rise; and
- default probabilities and nonperforming-loan inflows increase.

### Flow matters before stock falls

At the peak, the debt stock may still rise because borrowers capitalize interest, draw credit lines, or the government absorbs losses. The first clear break is often in **new credit flow**, market liquidity, or debt-service capacity—not the debt-to-GDP stock.

### Transition to Phase 6

Contraction begins when stress becomes self-reinforcing: forced sales reduce collateral, loss recognition reduces lender capital, credit availability contracts, and income falls.

---

## Phase 6: Contraction, deleveraging, and debt deflation

### Definition

Borrowers repay, default, cut spending, or sell assets while creditors restrict lending and recognize losses. Aggregate demand and income weaken. If nominal income and prices fall faster than debt is extinguished, the real debt burden rises—Fisher's debt-deflation mechanism.

### Feedback loop

```text
Defaults and forced sales
    → lower collateral values
    → lender losses and tighter credit
    → lower spending, employment, and income
    → higher debt burden relative to cash flow
    → more defaults and forced sales
```

### Statistical signature

- real credit growth negative;
- nonperforming loans, bankruptcies, and charge-offs rise;
- property and leveraged asset prices fall;
- unemployment rises and nominal income slows;
- bank capital erodes before recapitalization;
- money multipliers or credit velocity weaken;
- private saving rises as borrowers repair balance sheets;
- fiscal deficits and public debt rise through automatic stabilizers and rescue costs; and
- inflation falls, unless the crisis is external/inflationary.

### Deflationary and inflationary variants

**Deflationary crisis:** common when debt is domestic-currency, asset prices collapse, and policy credibility remains. Defaults and demand contraction dominate.

**Inflationary or currency crisis:** common when debt is foreign-currency, fiscal dominance is severe, or confidence in the currency collapses. Depreciation raises import prices and foreign-currency debt burdens while real incomes fall.

### Example: Great Depression debt deflation

Falling prices and income increased real debt burdens, while bank failures and forced deleveraging amplified contraction.

### Example: Asian Financial Crisis

Foreign-currency and maturity mismatches meant depreciation increased local-currency liabilities, contributing to firm and bank distress.

### Transition to Phase 7

Resolution begins when authorities and private actors stop postponing loss allocation and implement a credible combination of liquidity, recapitalization, restructuring, fiscal adjustment, monetary support, or external assistance.

---

## Phase 7: Resolution, transfer, and reflation

### Definition

The system allocates losses and changes the real or nominal burden of debt. Resolution can be rapid and explicit or gradual and opaque. It may reduce private debt while increasing public liabilities.

### Main resolution channels

1. **Repayment and austerity:** spending below income frees cash for debt service.
2. **Default and restructuring:** principal, interest, maturity, or currency terms change.
3. **Equity conversion and recapitalization:** debt is replaced by loss-absorbing capital.
4. **Fiscal transfer:** government supports borrowers, guarantees liabilities, or recapitalizes banks.
5. **Monetization and liquidity:** central bank creates settlement balances or purchases assets.
6. **Inflation and currency depreciation:** reduce real fixed local-currency claims but may worsen indexed or foreign-currency debt.
7. **Financial repression:** regulation and negative real rates transfer resources from savers to debtors.
8. **Growth and productivity:** income grows faster than debt, the least destructive route but not immediately controllable.
9. **Asset sales or privatization:** proceeds reduce debt, potentially at depressed prices.
10. **External assistance:** official lending, grants, swap lines, or multilateral programs bridge financing.

### Statistical signature

- central-bank balance sheet and emergency liquidity rise;
- fiscal guarantees or public debt jump;
- debt restructurings, maturity extensions, or haircuts occur;
- bank recapitalization and resolution costs are recognized;
- real policy rates may turn negative;
- inflation rises from depressed levels or the exchange rate resets;
- private credit contraction slows; and
- spreads peak and begin falling after credible intervention.

### Liability transfer matrix

| Initial problem | Transfer mechanism | New balance-sheet location |
|---|---|---|
| Household mortgage loss | Bank write-down or guarantee | Bank equity, insurer, or government |
| Bank funding run | Central-bank liquidity | Central-bank claim and bank liability |
| Bank insolvency | Recapitalization | Taxpayer/public debt or new private equity |
| Sovereign refinancing stress | Official program | Multilateral/bilateral creditor exposure |
| Nominal government debt | Inflation/repression | Lower real creditor wealth and purchasing power |

### Critical distinction

Liquidity support can solve a temporary cash shortage but cannot by itself restore an insolvent borrower. Repeated liquidity without loss recognition may preserve unproductive debt and delay recovery.

### Transition to Phase 8

Recovery requires more than rising asset prices. Debt service must become supportable, impaired assets must be recognized or worked out, bank capital must be credible, and productive investment must resume.

---

## Phase 8: Balance-sheet recovery and institutional reset

### Definition

Cash flow, net worth, bank capital, and confidence recover enough that the system can finance productive activity without extraordinary support. New rules and institutions attempt to prevent repetition, although they may also create incentives for the next form of risk.

### Statistical signature

- nonperforming-loan ratio and insolvencies decline;
- credit contraction ends;
- debt-service ratios normalize;
- bank capital and profitability recover without hidden forbearance;
- investment and employment improve;
- emergency facilities wind down or become less important;
- government primary balance and interest/revenue stabilize; and
- productivity and real income growth reduce debt ratios.

### Institutional changes

- stronger capital and liquidity standards;
- resolution regimes and deposit insurance reform;
- mortgage and consumer-protection standards;
- macroprudential tools;
- fiscal rules or debt-management changes;
- capital-flow management; and
- improved debt transparency.

### Example: United States after the Global Financial Crisis

Bank recapitalization, guarantees, monetary support, mortgage adjustment, private deleveraging, and regulatory changes gradually repaired balance sheets. Public and central-bank balance sheets expanded as private-sector stress receded, illustrating transfer rather than simple elimination.

### Return to Phase 1 or 2

If lending remains impaired, the system stays in repair. If cash-flow-supported credit, investment, and productivity resume, a new expansion begins.

---

## Historical cycle 1: United States, 1920s through postwar normalization

### Expansion

The 1920s contained rapid credit growth, securities leverage, property booms in some regions, consumer installment finance, and a highly uneven banking structure. Productive innovation and financial speculation coexisted.

### Peak and contraction

Asset-market reversal, banking panics, monetary contraction, falling prices, defaults, and unemployment produced a severe debt-deflation dynamic. Nominal debt did not fall as quickly as prices and income, raising real burdens.

### Resolution

Bank holidays and restructuring, deposit insurance, securities regulation, monetary regime change, fiscal programs, bankruptcy and foreclosure processes, wartime mobilization, inflation, and later financial repression all affected the balance-sheet reset.

### Recovery

Postwar growth and controlled financial conditions reduced public debt ratios while private balance sheets entered the era comparatively less leveraged.

### Data to examine

- bank credit and failures;
- broker loans and securities prices;
- mortgage and farm debt;
- CPI/GDP deflators and nominal income;
- private and public debt-to-GDP;
- real interest rates; and
- postwar primary balances and nominal growth.

### Lesson

Private deleveraging can coincide with rising public debt, and debt reduction can occur through a combination of write-downs, inflation, repression, and growth rather than repayment alone.

---

## Historical cycle 2: Latin American external-debt cycle

### Expansion

International bank lending and recycling of commodity-export revenues supported extensive sovereign and public-sector borrowing during the 1970s. Floating rates, dollar denomination, and rollover dependence created vulnerabilities.

### Trigger

Higher global interest rates, recession in advanced economies, dollar strength, weaker exports, and changing bank risk tolerance increased debt service and reduced refinancing access.

### Contraction

Mexico's 1982 announcement of payment difficulty became a major marker of the regional crisis. Adjustment programs, reduced capital inflows, inflation, recession, and fiscal strain contributed to a “lost decade” in many countries, though national experiences differed.

### Resolution

Reschedulings initially extended the process. The Brady Plan later converted bank loans into tradable bonds with varying forms of collateral and debt relief, helping recognize losses and restore market access.

### Statistical indicators

- external debt/exports;
- interest payments/exports;
- short-term external debt/reserves;
- variable-rate debt share;
- commodity terms of trade;
- real United States interest rate;
- sovereign spread and bank exposure; and
- exchange-rate depreciation.

### Lesson

Foreign-currency and maturity structure can matter more than a headline gross-debt ratio. Global monetary conditions transmit directly into local debt service.

---

## Historical cycle 3: Japan's property-credit cycle and balance-sheet recession

### Expansion

Financial liberalization, low funding costs, optimistic expectations, and collateral-based lending contributed to rapid property and equity appreciation during the 1980s.

### Peak

Monetary tightening and changing expectations were followed by equity and land-price declines. Because collateral values had supported credit, falling prices damaged borrower and bank balance sheets.

### Long repair

Nonperforming loans, delayed loss recognition, weak demand, corporate debt repayment, and deflationary pressure contributed to a prolonged adjustment. Policy rates fell and public borrowing rose as private demand remained weak.

### Resolution and transfer

Bank recapitalization, guarantees, asset management, monetary easing, fiscal support, and gradual corporate deleveraging shifted and spread the adjustment across time and sectors.

### Statistical indicators

- land and equity prices;
- bank credit/GDP;
- corporate debt and interest coverage;
- nonperforming loans;
- private investment and saving;
- public debt and central-bank assets; and
- inflation expectations and nominal GDP.

### Lesson

Very low interest rates do not ensure renewed borrowing when private borrowers prioritize balance-sheet repair. Private debt can fall while sovereign debt rises.

---

## Historical cycle 4: Global Financial Crisis and private-to-public transfer

### Expansion

Housing credit, securitization, wholesale funding, derivatives, and global demand for highly rated assets expanded leverage and maturity transformation. Risk premiums narrowed while underwriting weakened.

### Peak and crisis

Housing turnover and prices weakened, mortgage delinquencies rose, structured-credit valuations fell, and funding markets tightened. The failure or rescue of major institutions exposed interconnected leverage.

### Deleveraging

Households reduced debt, banks restricted credit, unemployment rose, and property values fell. Governments and central banks provided liquidity, guarantees, capital, fiscal support, and asset purchases.

### Resolution and recovery

Loss recognition, bank recapitalization, borrower adjustment, regulatory reform, and prolonged monetary accommodation stabilized the system. Public debt and central-bank balance sheets increased as parts of private leverage were absorbed or offset.

### Statistical indicators

- mortgage credit and household debt/income;
- house-price/rent and house-price/income;
- securitization issuance and repo funding;
- bank tangible equity and liquidity;
- mortgage delinquency and foreclosure;
- interbank and credit spreads;
- lending standards; and
- public guarantees and central-bank assets.

### Lesson

Securitization redistributed exposure but did not eliminate system risk. Credit-financed housing booms can be more damaging than unleveraged asset-price increases.

---

## Historical cycle 5: Euro-area sovereign-bank feedback

### Pre-crisis convergence

Common-currency membership compressed sovereign spreads and facilitated cross-border capital flows. Credit and property booms were concentrated in some member states, while fiscal and banking structures varied.

### Trigger and feedback loop

After the Global Financial Crisis, recession, bank support, and fiscal concerns raised sovereign risk. Banks held domestic sovereign debt, while sovereigns backstopped banks, creating a two-way feedback between bank and sovereign balance sheets.

### Resolution tools

Official lending programs, fiscal adjustment, debt restructuring in Greece, central-bank liquidity and asset-purchase commitments, bank recapitalization, and steps toward banking union reduced acute stress.

### Statistical indicators

- sovereign spreads and credit-default swaps;
- bank exposure to domestic sovereigns;
- central-bank funding dependence;
- nonperforming loans;
- current-account and unit-labor-cost gaps;
- gross financing needs;
- deposit flows; and
- TARGET balances, interpreted carefully.

### Lesson

Members of a monetary union issue debt in a currency they do not individually control in the same way as a sovereign national issuer. Institutional architecture changes debt-resolution capacity.

---

## Transition map and resolution pathways

```text
Low leverage and repaired balance sheets
        ↓
Productive credit supports investment and income
        ↓
Stability lowers perceived risk and collateral rises
        ↓
Credit outpaces income; leverage broadens
        ↓
Refinancing, maturity, currency, and cash-flow risk accumulate
        ↓
Rate, price, funding, currency, or income trigger
        ↓
Forced sales, defaults, credit contraction, and income loss
        ↓
Losses are allocated through repayment, default, restructuring,
recapitalization, fiscal transfer, monetization, inflation,
financial repression, external support, or growth
        ↓
Balance-sheet and institutional repair
        ↓
New productive expansion—or prolonged stagnation if losses remain unresolved
```

## Resolution decision tree

```text
Is the borrower illiquid but solvent?
    ├─ Yes → temporary liquidity, maturity extension, bridge finance
    └─ No/uncertain
         ↓
Can future primary income cover a restructured claim?
    ├─ Yes → haircut, term extension, rate reduction, equity conversion
    └─ No
         ↓
Can losses be absorbed without systemic collapse?
    ├─ Yes → insolvency, creditor bail-in, asset sale
    └─ No
         ↓
Public recapitalization, guarantee, or external assistance
         ↓
For local-currency sovereign debt: possible inflation/repression/monetization
For foreign-currency debt: reserves, export adjustment, controls, or restructuring
```

## Debt does not vanish; claims change

Every resolution changes someone else's asset or income. A haircut reduces creditor wealth. Inflation reduces real purchasing power. Taxes fund public rescues. Recapitalization dilutes owners. Austerity reduces debtor spending. Growth improves the denominator with the smallest direct loss but may require time and investment.

---

## Statistical implementation framework

## 1. Define the unit of analysis

Use linked panels:

| Panel | Unit | Purpose |
|---|---|---|
| Sector-quarter | Household, corporate, financial, government × quarter | Cash flow, debt service, transfer analysis |
| Country-quarter/year | Country × time | Phase classification and policy regime |
| Creditor-borrower dyad | Country/institution pair × time | External funding and contagion |
| Global system | Quarter/year | Global liquidity, dollar funding, synchronized leverage |

Quarterly data are useful near peaks; annual historical data allow long-run comparison. Do not splice frequencies without documenting the method.

## 2. Build a complete sector balance-sheet map

At minimum record:

- households;
- nonfinancial corporations;
- banks;
- nonbank financial institutions;
- central government;
- state and local government;
- central bank; and
- rest of world.

For each sector, collect debt assets and liabilities by instrument, creditor, currency, interest type, maturity, and collateral. Consolidate intra-governmental and intra-financial positions when appropriate, but preserve unconsolidated data for contagion analysis.

## 3. Core debt ratios

### Debt to income or GDP

\[
Leverage_{s,t}=\frac{Debt_{s,t}}{Income_{s,t}}
\]

GDP is an economy-wide flow; sector disposable income or operating surplus is often more appropriate for sector debt.

### Credit growth gap

\[
ExcessCreditGrowth_t=\Delta \ln(Credit_t)-\Delta \ln(NominalGDP_t)
\]

Persistent positive values indicate leverage growth, not necessarily unsustainability.

### Credit-to-GDP gap

\[
CreditGap_t=\left(\frac{Credit}{GDP}\right)_t-Trend_t\left(\frac{Credit}{GDP}\right)
\]

The BIS publishes a version using a one-sided Hodrick-Prescott trend. Endpoint revisions and structural changes can materially alter the gap, so compare it with growth rates, expanding trends, and country-specific indicators.

## 4. Debt-service and cash-flow measures

### Private debt-service ratio

The BIS approximates aggregate installment payments with an annuity structure. A simplified form is:

\[
DSR_t=\frac{i_t D_t}{\left[1-(1+i_t)^{-s_t}\right]Y_t}
\]

where \(D\) is debt, \(Y\) is income, \(i\) is the average interest rate on the existing stock, and \(s\) is average remaining maturity in periods. BIS cautions that cross-country DSR levels are less comparable than changes through time.

### Corporate interest coverage

\[
ICR_{firm,t}=\frac{EBIT_{firm,t}}{InterestExpense_{firm,t}}
\]

Report the share of debt owed by firms below coverage thresholds, not merely the median firm.

### Household debt burden

Use required principal and interest payments divided by disposable income, with distributions by income, loan type, and rate reset.

### Sovereign interest burden

\[
InterestRevenue_t=\frac{GovernmentInterestExpense_t}{GovernmentRevenue_t}
\]

This can reveal pressure better than interest/GDP where tax capacity is low.

## 5. Sovereign debt dynamics

A standard approximate debt-ratio equation is:

\[
d_t-d_{t-1}\approx \left(\frac{r_t-g_t}{1+g_t}\right)d_{t-1}-pb_t+sfa_t
\]

where:

- \(d\) is public debt/GDP;
- \(r\) is the effective real interest rate;
- \(g\) is real GDP growth;
- \(pb\) is the primary balance/GDP, with surplus positive; and
- \(sfa\) is the stock-flow adjustment, including valuation changes, asset transactions, bank rescue, arrears, and recognition of hidden liabilities.

For foreign-currency debt, add an exchange-rate valuation term. Use the effective rate on the debt stock, not only the current policy rate.

### Debt-stabilizing primary balance

Ignoring stock-flow adjustments:

\[
pb_t^*\approx \left(\frac{r_t-g_t}{1+g_t}\right)d_{t-1}
\]

Stress-test rather than forecast a single path. Growth, interest rates, exchange rates, and primary balances are correlated during crisis.

## 6. External and currency-risk measures

Calculate:

\[
ReserveCoverage_t=\frac{OfficialReserves_t}{ShortTermExternalDebt_t}
\]

\[
ExternalDebtService_t=\frac{PrincipalDue_t+InterestDue_t}{Exports_t+PrimaryIncomeReceipts_t}
\]

Also track:

- foreign-currency debt share;
- unhedged FX debt;
- current-account balance;
- net international investment position;
- external bank claims;
- maturity profile;
- reserve adequacy; and
- commodity-export concentration.

The simple reserves/short-term-debt ratio is a warning indicator, not a universal safe threshold.

## 7. Asset-price and collateral indicators

- real residential and commercial property prices;
- price-to-income and price-to-rent ratios;
- land prices;
- capitalization rates and vacancy;
- equity prices relative to earnings and cash flow;
- margin debt and securities-backed lending;
- loan-to-value distributions; and
- collateral haircuts.

Credit-financed asset appreciation deserves more weight than unleveraged appreciation.

## 8. Credit-quality and financial-structure indicators

- lending standards and approval rates;
- vintage delinquency curves;
- nonperforming loans and forbearance;
- loan-loss provisions;
- covenant quality;
- bank tangible common equity;
- liquidity coverage and stable funding;
- wholesale and foreign funding shares;
- securitization and repo volumes;
- off-balance-sheet exposures; and
- network concentration of creditors.

## 9. Construct transparent composite indices

Standardize each indicator in a rolling or expanding historical distribution. Orient signs so higher means more of the named condition.

### Leverage Expansion Index

\[
LEI_t=0.25CreditGap+0.20ExcessCreditGrowth+0.20PropertyGap+0.15LeverageBreadth+0.10FundingGrowth+0.10CurrentAccountRisk
\]

### Debt-Service Stress Index

\[
DSSI_t=0.25PrivateDSRGap+0.20InterestCoverageStress+0.20SovereignInterestRevenue+0.15RolloverNeed+0.10FXMismatch+0.10RiskPremiumChange
\]

### Financial Fragility Index

\[
FFI_t=0.20ShortFunding+0.20BankLeverage+0.20UnderwritingDeterioration+0.15CollateralDependence+0.15Concentration+0.10Opacity
\]

### Resolution and Repair Index

\[
RRI_t=0.20LossRecognition+0.20Recapitalization+0.15Restructuring+0.15NPLDecline+0.15DSRNormalization+0.15ProductiveCreditRecovery
\]

Weights are illustrative. Publish equal-weight, principal-component, and theory-weighted results. Do not hide the components inside a single score.

## 10. Define phase scores

\[
Reset_t=0.30LowDSR+0.25LowCreditGrowth+0.20CapitalRepair+0.15ConservativeStandards+0.10LowValuation
\]

\[
ProductiveExpansion_t=0.25CreditIncomeAlignment+0.25InvestmentGrowth+0.20StrongCoverage+0.15StableDSR+0.15Productivity
\]

\[
BroadLeverage_t=0.25CreditGap+0.25PropertyGap+0.20LeverageBreadth+0.15EasyStandards+0.15RiskCompression
\]

\[
Saturation_t=0.25DSRStress+0.20CoverageWeakness+0.20RefinancingDependence+0.20UnderwritingDeterioration+0.15LowCreditProductivity
\]

\[
Peak_t=0.25FundingStress+0.20SpreadJump+0.20CreditTightening+0.20CollateralTurn+0.15DefaultAcceleration
\]

\[
Contraction_t=0.25CreditContraction+0.20AssetDecline+0.20Defaults+0.20IncomeLoss+0.15BankStress
\]

\[
Resolution_t=0.25RestructuringSupport+0.20LossAllocation+0.20MonetaryFiscalResponse+0.20SpreadStabilization+0.15Transfer
\]

\[
Recovery_t=0.25NPLDecline+0.20CapitalRecovery+0.20DSRNormalization+0.20InvestmentRecovery+0.15EmergencyExit
\]

Estimate a probability for each phase and permit **mixed/uncertain** classifications.

## 11. Explicit transition rules

A phase change should satisfy:

1. **Persistence:** quarterly indicators confirm for four or more quarters; annual structural indicators confirm for two or more years, except an identifiable crisis event.
2. **Breadth:** at least three independent families—credit, debt service, asset prices, funding, or defaults—agree.
3. **Mechanism:** expected lead-lag ordering is present.
4. **Sector mapping:** identify where debt and losses moved.
5. **Robustness:** phase survives alternative trends, weights, and vintage data.
6. **Policy/event confirmation:** a documented tightening, funding break, restructuring, recapitalization, or institutional change supports the shift.

### Transition matrix

| From → To | Quantitative confirmation | Event or balance-sheet confirmation |
|---|---|---|
| Reset → Productive expansion | Real credit and investment positive; DSR stable; defaults falling | Normal lending resumes |
| Productive → Broad leverage | Credit persistently exceeds income; property/valuation gap and leverage breadth rise | Standards ease or collateral lending expands |
| Broad leverage → Saturation | DSR and refinancing needs rise; coverage falls; credit productivity weakens | More speculative/Ponzi structures |
| Saturation → Peak | Spreads and standards tighten; collateral turns; funding flow drops | Failed rollover, bank/fund stress, or policy shock |
| Peak → Contraction | Negative credit flow; defaults and forced sales rise; income falls | Systemic intervention or insolvency wave |
| Contraction → Resolution | Loss recognition/support rises; spreads stop worsening | Restructuring, recapitalization, guarantee, or program |
| Resolution → Recovery | NPLs and DSR decline; capital and investment recover | Emergency support can be reduced |
| Recovery → Reset/new expansion | Cash-flow credit replaces crisis support | Reformed system originates sound new loans |

## 12. Use regime and hazard models

### Hidden Markov model

Treat the eight phases as latent states with observed credit, property, DSR, funding, default, and repair indicators. Permit backward transitions and an uncertain state.

### Crisis hazard model

Estimate:

\[
Pr(Crisis_{t+h}=1)=f(CreditGap_t,DSRGap_t,PropertyGap_t,FXMismatch_t,BankCapital_t,GlobalRates_t)
\]

Use horizons such as one to three years. Evaluate area under the ROC curve, precision-recall, false-alarm cost, and calibration.

### Local projections

Estimate how output, unemployment, credit, inflation, and public debt respond after leveraged versus unleveraged recessions or property-price reversals.

### Survival and competing-risk models

For sovereign debt, model competing outcomes:

- orderly adjustment;
- restructuring/default;
- inflationary liquidation;
- official assistance; and
- prolonged financial repression.

## 13. Detect structural breaks without inventing cycles

Use Bai-Perron breaks, Bayesian change points, or penalized segmentation on credit/GDP, DSR, property prices, and effective interest rates. A break shows a regime change; it does not prove periodicity.

Avoid relying solely on band-pass or Hodrick-Prescott filters. They are sensitive to endpoints and trend choices. Report raw levels, growth rates, ratios, one-sided real-time gaps, and revised two-sided gaps.

## 14. Build real-time data vintages

Historical phase models often use revised GDP, reclassified debt, and crisis dates known only later. A fair early-warning backtest should use data available at the forecast date. Record publication lags, revisions, and missing observations.

## 15. Stress-test the system

At minimum include:

- interest rates +200, +400, and +600 basis points;
- real GDP or income decline;
- property-price decline;
- exchange-rate depreciation for FX debt;
- deposit or wholesale-funding outflow;
- commodity export-price shock;
- contingent-liability realization; and
- correlated shocks.

Recalculate DSR, interest coverage, bank capital, government interest/revenue, gross financing needs, reserves, and defaults under each scenario.

## 16. Track credit productivity

An illustrative measure is:

\[
CreditProductivity_t=\frac{\Delta NominalGDP_t}{\Delta Credit_t}
\]

Interpret carefully: causality is not established, the ratio becomes unstable when credit change is near zero, and public emergencies can legitimately reduce near-term output per unit of debt. Use rolling averages and sectoral investment outcomes.

## 17. Backtesting protocol

1. Choose countries and periods without selecting only famous crises.
2. Fix phase definitions and thresholds on a training set.
3. Use expanding-window estimation.
4. Leave one crisis and one non-crisis boom out in turn.
5. Compare with benchmarks: debt/GDP alone, credit growth alone, yield curve, and no-change persistence.
6. Penalize both missed crises and false alarms.
7. Publish all reclassifications and ambiguous cases.

## 18. Dashboard specification

| Panel | Key measures | Main question |
|---|---|---|
| Debt map | Debt by sector, creditor, currency, maturity | Where is the liability? |
| Cash flow | DSR, interest coverage, interest/revenue | Can it be serviced? |
| Credit flow | Real growth, credit gap, lending standards | Is leverage accelerating or contracting? |
| Collateral | Property gaps, LTV, transaction volumes | Is lending dependent on rising assets? |
| Funding | Deposits, wholesale share, rollover calendar, spreads | Can debt be refinanced? |
| External | FX share, reserves, debt service/exports | Is there currency/sudden-stop risk? |
| Loss absorption | Bank capital, provisions, fiscal space | Who can absorb losses? |
| Resolution | Restructuring, guarantees, central-bank assets | Where did the debt move? |
| Phase probability | Eight phases plus uncertainty | Which regime is most consistent with data? |

---

## Worked statistical examples

## Example 1: Private housing-credit early warning

### Inputs

- household credit/GDP and real credit growth;
- mortgage share of bank lending;
- house-price/income and price/rent;
- household DSR;
- lending standards and high-LTV share;
- bank capital and wholesale funding; and
- unemployment and rate-reset exposure.

### Classification logic

1. If credit and property gaps rise but DSR is stable and standards remain sound, classify **broad leveraged expansion**, not crisis.
2. If DSR and high-LTV lending rise while coverage deteriorates, increase **saturation** probability.
3. If transaction volume and new lending fall, spreads widen, and standards tighten, increase **peak** probability even before debt stock falls.
4. If delinquencies, foreclosures, and negative credit growth follow, classify **contraction**.

## Example 2: Local-currency sovereign debt

### Inputs

- debt/GDP and debt-stabilizing primary balance;
- effective interest rate and maturity;
- interest/revenue and gross financing needs;
- holder composition and foreign share;
- inflation and currency expectations;
- central-bank holdings;
- potential growth and tax capacity; and
- contingent liabilities.

### Interpretation

High debt with long maturity, domestic holders, a credible currency, and \(r<g\) differs from high debt with short maturity, weak revenue, rising term premium, and fiscal dominance. The transition signal is rising **service and refinancing pressure**, not a universal debt ratio.

## Example 3: Foreign-currency sovereign or corporate stress

### Inputs

- short-term external debt/reserves;
- total external debt service/exports;
- FX debt share and hedge coverage;
- current account and commodity terms of trade;
- global policy rate and dollar index;
- sovereign/corporate spread; and
- cross-border bank flows.

### Classification logic

A depreciation plus funding outflow can move the system from saturation to peak rapidly because the local-currency liability rises immediately. Treat reserve loss and shortened maturity as high-frequency alerts.

## Example 4: Liability-transfer audit

After a crisis intervention:

1. Measure the fall in private debt and impaired assets.
2. Measure new government guarantees, recapitalization, and public debt.
3. Measure central-bank lending and asset purchases.
4. Consolidate government and central bank, then show unconsolidated exposures.
5. Identify losses borne by shareholders, creditors, taxpayers, and money holders.
6. Recalculate system-wide debt service and duration.

This prevents a false declaration of deleveraging when liabilities were merely moved.

---

## Comparison with Dalio, Glubb, Samuel Benner, Robert Brenner, the K-Wave, and World Order

## High-level comparison

| Framework | Main unit | Core mechanism | Typical horizon | Best debt-cycle linkage | Primary limitation |
|---|---|---|---|---|---|
| LT Debt structural cycle | Sector and national balance sheets | Credit, collateral, cash flow, refinancing, loss allocation | Years to decades | Direct model | No universal timing or threshold |
| Ray Dalio | Economy, state, and monetary order | Repeated debt expansion, declining policy room, deleveraging mix | Multi-decade | Closest conceptual match | Practitioner scoring and broad historical templates |
| John Bagot Glubb | Empire and social cohesion | Expansion, affluence, institutional/cultural change | Generations | Debt can fund late-stage commitments and distribution | Concepts difficult to operationalize |
| Samuel Benner | Commodity/business prices | Recurring price and panic intervals | Short/medium market cycles | Panics can trigger debt peaks | Weak causal foundation and overfitting risk |
| Robert Brenner | Advanced capitalist production | Competition, overcapacity, profitability pressure | Decades | Low profitability encourages debt/financial expansion | Not a debt-cycle stage theory |
| Kondratiev K-Wave | Techno-economic system | Innovation, investment, diffusion, maturity | Proposed 40–60 years | Infrastructure credit and financial frenzy interact | Periodicity disputed |
| World Order | International system | Power transition, legitimacy, institutional lag, contest | Many decades | Sovereign debt and reserve-currency confidence affect leadership | Few historical cases and multidimensional power |

## Comparison with Ray Dalio

### Similarities

- Credit permits spending above current income.
- Many short debt cycles can accumulate into a larger balance-sheet constraint.
- Falling rates and policy support can extend leveraging.
- At the limit, deleveraging uses some mix of austerity, restructuring/default, transfers, and money creation.
- Deflationary and inflationary debt crises require different analysis.

### Differences

- The present framework distinguishes BIS medium-term financial cycles from a longer, less testable century-scale debt cycle.
- It defines phase transitions from observable sector cash flow, debt service, funding, and loss allocation.
- It separates domestic-currency sovereign debt, foreign-currency debt, private credit, and financial-sector leverage.
- It requires vintage-data backtests and comparison with non-cyclical models.

### Mapping

| Dalio-style movement | Integrated phase |
|---|---|
| Low debt and rising productivity | Reset/productive expansion |
| Debt and spending rise faster than income | Broad leveraged expansion |
| Interest rates approach constraints and risk premiums compress | Saturation |
| Debt service cannot be eased conventionally | Peak/contraction |
| Austerity, restructuring, transfers, and money creation | Resolution |
| Nominal income and balance sheets recover | Repair/new cycle |

## Comparison with John Bagot Glubb

Glubb focuses on empire, affluence, civic cohesion, faction, and institutional change. Debt can connect the domestic and imperial stories when:

- commitments expand faster than revenue;
- borrowing substitutes for political agreement on taxes;
- credit sustains consumption or asset wealth after productive momentum slows;
- distribution of crisis losses intensifies faction; and
- inflation, default, or taxation weakens legitimacy.

Glubb's qualitative “ages” do not supply valid debt thresholds. Use measurable variables such as interest/revenue, investment, productivity, polarization, trust, and strategic commitments.

## Comparison with Samuel Benner

Benner inferred recurring intervals from nineteenth-century commodity prices, business conditions, and panics. Commodity-price shocks and financial panics can trigger rollover stress, but a calendar recurrence does not reveal balance-sheet vulnerability.

The LT Debt model improves on a price calendar by requiring:

- identifiable leverage;
- cash-flow or currency mismatch;
- funding dependence;
- collateral sensitivity; and
- a documented loss-allocation pathway.

## Comparison with Robert Brenner

Brenner's long-downturn analysis emphasizes international overcapacity, overproduction, competition, and pressure on manufacturing profitability. Connections include:

- weak profitability can increase reliance on borrowing or asset appreciation;
- excess capacity reduces returns on debt-funded investment;
- debt can postpone exit and preserve low-productivity firms;
- financial expansion can coexist with productive weakness; and
- crisis resolution may fail if unprofitable capacity and bad debt remain.

The difference is causal focus: Brenner centers competition and profitability; the LT Debt cycle centers contractual payments, balance sheets, collateral, and refinancing.

## Comparison with the Kondratiev K-Wave

### Interaction

Early in a technological revolution, debt can finance infrastructure and productive capacity. During installation or frenzy, financial claims and asset prices may outgrow cash flows. A crash can force consolidation; deployment can then spread the technology through viable firms.

### Non-identity

Debt booms occur without a technological revolution, and technologies diffuse without systemic debt crises. The timing of K-Waves is disputed, while medium-term credit-property cycles have stronger empirical measurement.

### Joint test

Classify loans by destination—productive technology/infrastructure, existing property, financial acquisition, consumption, or government current spending—and test which categories predict productivity versus crisis.

## Comparison with the World Order structural cycle

Debt affects world order through:

- fiscal capacity to sustain military and institutional commitments;
- reserve-currency confidence and safe-asset supply;
- external creditor-debtor relations;
- crisis-driven legitimacy loss;
- sanctions, capital controls, and payment fragmentation;
- sovereign default and alliance dependence; and
- transfers of productive and financial leadership.

World-order change is not reducible to debt. A highly indebted leading state may retain technology, alliances, currency networks, and tax capacity, while a low-debt challenger may lack institutional reach.

---

## Unified nested-cycle framework

| Layer | Main horizon | Dominant variables | Role |
|---|---:|---|---|
| Business/market cycle | Quarters to years | Spending, inventories, employment, policy rates | Creates repeated easing and tightening inside larger leverage trends |
| Financial/debt cycle | Years to decades | Credit, property, DSR, funding, defaults | Builds and resolves balance-sheet fragility |
| Profitability structure | Decades | Profit rates, overcapacity, investment, wages | Determines whether borrowing creates viable productive cash flow |
| K-Wave/technology | Several decades | Innovation, infrastructure, diffusion, productivity | Changes uses of credit and productive opportunity |
| Domestic social cycle | Generations | Cohesion, inequality, fiscal capacity, institutions | Determines political ability to allocate losses |
| World-order cycle | Many decades | Relative power, currency, alliances, institutions | Determines cross-border funding, crisis support, and monetary hierarchy |

## Integrated diagnostic sequence

```text
1. Identify the technological and profitability regime.
2. Map credit by sector and use.
3. Measure whether income and cash flow are keeping pace.
4. Measure collateral, underwriting, maturity, and currency mismatch.
5. Test lender and sovereign loss-absorption capacity.
6. Identify the likely trigger and transmission network.
7. Model alternative resolution mixes and who bears each loss.
8. Connect domestic resolution to reserve currency and world-order effects.
```

## Cross-cycle transition logic

- A K-Wave **installation frenzy** plus a rising debt-service gap increases the chance of a leveraged technology or infrastructure bust.
- Robert Brenner-style **profitability pressure** plus easy credit can preserve capacity and increase refinancing dependence.
- Glubb/Dalio-style **domestic polarization** can prevent timely loss allocation, making resolution slower or more inflationary.
- A World Order **deconcentration** phase can reduce external willingness to finance the incumbent or increase currency diversification.
- Conversely, credible institutions, productive innovation, and strong alliances can expand debt capacity and allow gradual adjustment.

---

## Criticisms, limitations, and falsification

## 1. No fixed duration

Financial structures, regulation, demographics, monetary regimes, and global capital flows change. A medium-term financial cycle cannot simply be extrapolated into a universal 75-year debt clock.

## 2. High debt is not automatically excessive

Debt can rise with deeper financial systems, higher-quality collateral, longer life expectancy, larger public capital, or safer institutions. The composition and cash-flow support matter.

## 3. Ratios can move because the denominator falls

Debt/GDP often jumps during recession even without new borrowing. Decompose stock changes, GDP changes, valuation, and transfers.

## 4. Gross versus net positions

Gross debt reveals contractual and rollover exposure; net debt recognizes assets. Both can mislead if assets are illiquid, mispriced, or held by different sectors than liabilities.

## 5. Endogeneity

Credit raises asset prices; asset prices raise credit. Monetary policy responds to both and affects both. Fiscal debt rises because of crises and can also cause stress. Simple correlations cannot establish direction.

## 6. Financial innovation and shadow liabilities

Guarantees, derivatives, repo, private credit, securitization, and off-balance-sheet vehicles may not appear in traditional debt data until stress.

## 7. Policy changes the observed cycle

Deposit insurance, lender-of-last-resort facilities, capital rules, macroprudential policy, and fiscal transfers can suppress panic but also shift risk or encourage future leverage.

## 8. Cross-country thresholds differ

Reserve-currency issuers, emerging markets, monetary-union members, commodity exporters, and financially repressed systems have different constraints. Country fixed effects and institutional interactions are necessary.

## 9. Data revisions and filters

Credit gaps are sensitive to trends and endpoints. GDP is revised. Bad debts can be hidden through forbearance. Use real-time vintages, multiple gaps, and direct cash-flow measures.

## 10. Crisis prediction is a rare-event problem

A model can have high accuracy by predicting “no crisis” every year. Report precision, recall, false alarms, calibration, and policy loss—not accuracy alone.

## Falsification criteria

The integrated framework would be weakened if:

1. credit-property and debt-service indicators do not improve crisis prediction beyond standard macro benchmarks;
2. saturation variables fail to precede peaks in out-of-sample vintage data;
3. leveraged recessions are not more severe after controlling for relevant conditions;
4. sector liability transfers do not explain changes in public and private debt after crises;
5. phase classifications disappear under reasonable trend and weighting choices;
6. cash-flow-supported and refinancing-dependent borrowing have indistinguishable outcomes; or
7. the eight-stage model cannot outperform a simple structural-break or two-state model.

## Responsible conclusion

Use the long-term debt cycle to organize balance-sheet evidence, not to predict a date. The strongest empirical claims concern rapid credit growth, credit-financed property booms, debt-service pressure, maturity and currency mismatch, banking-system loss absorption, and post-crisis repair.

---

## References and data sources

## Foundational and theoretical works

1. Dalio, Ray. *Principles for Navigating Big Debt Crises*. Bridgewater/Simon & Schuster, 2018/2022 edition. [Official publisher page](https://www.simonandschuster.com/books/Principles-for-Navigating-Big-Debt-Crises/Ray-Dalio/Principles/9781668009291); [official Principles resource](https://www.principles.com/cwo/).
2. Fisher, Irving. “The Debt-Deflation Theory of Great Depressions.” *Econometrica* 1, no. 4 (1933): 337–357. [JSTOR record](https://www.jstor.org/stable/1907327). DOI: 10.2307/1907327.
3. Minsky, Hyman P. “The Financial Instability Hypothesis.” Jerome Levy Economics Institute Working Paper No. 74, 1992. [Paper](https://papers.ssrn.com/sol3/Delivery.cfm/99041607.pdf?abstractid=161024&mirid=1&type=2). DOI: 10.2139/ssrn.161024.
4. Minsky, Hyman P. *Stabilizing an Unstable Economy*. New Haven: Yale University Press, 1986.
5. Kindleberger, Charles P., and Robert Z. Aliber. *Manias, Panics, and Crashes: A History of Financial Crises*. 7th ed. London: Palgrave Macmillan, 2015.
6. Koo, Richard C. *The Holy Grail of Macroeconomics: Lessons from Japan's Great Recession*. Singapore: Wiley, 2008.
7. Reinhart, Carmen M., and Kenneth S. Rogoff. *This Time Is Different: Eight Centuries of Financial Folly*. Princeton: Princeton University Press, 2009. [Publisher page](https://press.princeton.edu/books/paperback/9780691152646/this-time-is-different).
8. Reinhart, Carmen M., and M. Belen Sbrancia. “The Liquidation of Government Debt.” NBER Working Paper 16893, 2011; *Economic Policy* 30, no. 82 (2015): 291–333. [NBER paper](https://www.nber.org/papers/w16893); [published-work summary](https://www.hks.harvard.edu/publications/liquidation-government-debt).

## Empirical credit and financial-cycle research

9. Schularick, Moritz, and Alan M. Taylor. “Credit Booms Gone Bust: Monetary Policy, Leverage Cycles, and Financial Crises, 1870–2008.” *American Economic Review* 102, no. 2 (2012): 1029–1061. [NBER version](https://www.nber.org/papers/w15512). DOI: 10.3386/w15512.
10. Drehmann, Mathias, Claudio Borio, and Kostas Tsatsaronis. “Characterising the Financial Cycle: Don't Lose Sight of the Medium Term!” BIS Working Paper 380, 2012. [BIS page and PDF](https://www.bis.org/publ/work380.htm).
11. Borio, Claudio. “The Financial Cycle and Macroeconomics: What Have We Learnt?” *Journal of Banking & Finance* 45 (2014): 182–198. [BIS working version](https://www.bis.org/publ/work395.htm).
12. Jordà, Òscar, Moritz Schularick, and Alan M. Taylor. “Leveraged Bubbles.” *Journal of Monetary Economics* 76 (2015): S1–S20. [NBER version](https://www.nber.org/papers/w21486). DOI: 10.3386/w21486.
13. Jordà, Òscar, Moritz Schularick, and Alan M. Taylor. “Macrofinancial History and the New Business Cycle Facts.” *NBER Macroeconomics Annual* 31 (2017). [NBER version](https://www.nber.org/papers/w22743). DOI: 10.3386/w22743.
14. Jordà, Òscar, Björn Richter, Moritz Schularick, and Alan M. Taylor. “Bank Capital Redux: Solvency, Liquidity, and Crisis.” *Review of Economic Studies* 88, no. 1 (2021): 260–286.
15. Drehmann, Mathias, and Mikael Juselius. “Evaluating Early Warning Indicators of Banking Crises: Satisfying Policy Requirements.” *International Journal of Forecasting* 30, no. 3 (2014): 759–780.
16. Aldasoro, Iñaki, Claudio Borio, and Mathias Drehmann. “Early Warning Indicators of Banking Crises: Expanding the Family.” *BIS Quarterly Review*, March 2018. [Article](https://www.bis.org/publ/qtrpdf/r_qt1803e.htm).

## Sovereign, external, banking-crisis, and policy frameworks

17. International Monetary Fund. *Staff Guidance Note on the Sovereign Risk and Debt Sustainability Framework for Market Access Countries*. 2022. [Guidance](https://www.imf.org/-/media/files/publications/pp/2022/english/ppea2022039.pdf).
18. International Monetary Fund. *External Debt Statistics: Guide for Compilers and Users*. 2013. [Guide](https://www.imf.org/en/publications/manuals-guides/issues/2016/12/30/external-debt-statistics-guide-for-compilers-and-users-15621).
19. Laeven, Luc, and Fabián Valencia. “Systemic Banking Crises Revisited.” IMF Working Paper 18/206, 2018. [Paper and database description](https://www.elibrary.imf.org/view/journals/001/2018/206/article-A001-en.xml).
20. Laeven, Luc, and Fabián Valencia. “Systemic Banking Crises Database: 1970–2025.” IMF Working Paper 26/94, 2026. [Updated paper](https://www.elibrary.imf.org/view/journals/001/2026/094/article-A001-en.xml).
21. Claessens, Stijn, M. Ayhan Kose, and Marco E. Terrones. “Financial Cycles: What? How? When?” IMF Working Paper 11/76, 2011.
22. Basel Committee on Banking Supervision. *Guidance for National Authorities Operating the Countercyclical Capital Buffer*. Bank for International Settlements, 2010.

## Comparative frameworks requested

23. Dalio, Ray. *Principles for Dealing with the Changing World Order*. New York: Avid Reader Press, 2021. [Official publisher page](https://www.simonandschuster.net/books/Principles-for-Dealing-with-the-Changing-World-Order/Ray-Dalio/Principles/9781982160272).
24. Glubb, John Bagot. *The Fate of Empires and Search for Survival*. Edinburgh: William Blackwood & Sons, 1978. [Bibliographic record](https://bibbase.org/network/publication/glubb-thefateofempiresandsearchforsurvival-1978).
25. Benner, Samuel. *Benner's Prophecies of Future Ups and Downs in Prices*. Cincinnati: the author, 1875/1876. [Library of Congress scan](https://www.loc.gov/resource/gdcmassbookdig.bennersprophecie01benn/?st=gallery).
26. Brenner, Robert. *The Economics of Global Turbulence: The Advanced Capitalist Economies from Long Boom to Long Downturn, 1945–2005*. London: Verso, 2006. [Publisher page](https://www.versobooks.com/products/1974-the-economics-of-global-turbulence).
27. Kondratiev, Nikolai D. “The Long Waves in Economic Life.” *Review of Economics and Statistics* 17, no. 6 (1935): 105–115. [JSTOR](https://www.jstor.org/stable/1928486). DOI: 10.2307/1928486.
28. Modelski, George. *Long Cycles in World Politics*. London: Macmillan, 1987. [Springer record](https://link.springer.com/book/10.1007/978-1-349-09151-5).
29. Gilpin, Robert. *War and Change in World Politics*. Cambridge: Cambridge University Press, 1981. [Publisher record](https://www.cambridge.org/core/books/war-and-change-in-world-politics/19C0805B6002FF450A9F4B8B4887DF17).

## Primary statistical data

30. Bank for International Settlements. **Total Credit to the Non-Financial Sector**, **Credit-to-GDP Gaps**, and **Debt Service Ratios**. [Credit statistics overview](https://www.bis.org/statistics/dataportal/credit.htm); [bulk downloads](https://data.bis.org/bulkdownload).
31. Bank for International Settlements. **Debt Service Ratios** methodology and data. [Data overview](https://data.bis.org/topics/DSR); [documentation](https://www.bis.org/statistics/dsr/dsr_doc.pdf).
32. International Monetary Fund. **Global Debt Database**, covering public and private nonfinancial debt for an unbalanced panel of 190 countries from 1950. [Dataset](https://data.imf.org/en/Datasets/FAD_GDD); [methodology](https://www.imf.org/en/Publications/WP/Issues/2018/05/14/Global-Debt-Database-Methodology-and-Sources-45838).
33. International Monetary Fund. **World Economic Outlook**, **Government Finance Statistics**, **International Financial Statistics**, and **Balance of Payments/International Investment Position**. [IMF Data](https://www.imf.org/en/Data).
34. World Bank. **International Debt Statistics**, public and publicly guaranteed external debt and related indicators for reporting low- and middle-income countries. [IDS portal](https://www.worldbank.org/en/programs/debt-statistics/ids).
35. World Bank and IMF. **Quarterly External Debt Statistics**, by sector, maturity, instrument, and currency. [QEDS portal](https://www.worldbank.org/en/programs/debt-statistics/qeds).
36. Jordà-Schularick-Taylor. **Macrohistory Database**, long-run macrofinancial series for advanced economies. [Database](https://www.macrohistory.net/database/).
37. Federal Reserve Bank of St. Louis. **FRED**, including United States credit, income, rates, delinquencies, bank, housing, fiscal, and price series. [FRED](https://fred.stlouisfed.org/).
38. Federal Reserve Board. **Financial Accounts of the United States, Z.1** and **Senior Loan Officer Opinion Survey**. [Z.1](https://www.federalreserve.gov/releases/z1/); [SLOOS](https://www.federalreserve.gov/data/sloos.htm).
39. European Central Bank. **Euro Area Accounts**, **MFI balance sheets**, **bank lending survey**, securities, rates, and supervisory banking data. [ECB Data Portal](https://data.ecb.europa.eu/).
40. OECD. Household, corporate, government, housing, and national-accounts data. [OECD Data Explorer](https://data-explorer.oecd.org/).
41. World Bank. **World Development Indicators**, including GDP, inflation, domestic credit, trade, fiscal, and external variables. [WDI](https://databank.worldbank.org/source/world-development-indicators).
42. International Monetary Fund. **Financial Soundness Indicators**, including regulatory capital, asset quality, earnings, liquidity, and real-estate exposures. [FSI dataset](https://data.imf.org/en/Datasets/IMF.STA:FSI).
43. Bank for International Settlements. Residential and commercial property prices, international banking, debt securities, and global liquidity. [BIS Data Portal](https://data.bis.org/).
44. U.S. Bureau of Economic Analysis. National Income and Product Accounts and Integrated Macroeconomic Accounts. [BEA Data](https://www.bea.gov/data).

## Reproducibility checklist

Record for every analysis:

- debt definition: loans, securities, trade credit, deposits, pension liabilities, or guarantees;
- sector consolidation and intersector claims;
- gross versus net and market versus face value;
- local versus foreign currency;
- fixed versus floating rates;
- original and remaining maturity;
- nominal, real, or GDP-normalized units;
- data vintage and publication lag;
- missing-data and interpolation rules;
- crisis-date source;
- trend/filter specification;
- phase thresholds and weights;
- code, random seed, and model version; and
- sensitivity results, including negative findings.

---

## Final synthesis

The strongest version of the long-term debt cycle is a conditional balance-sheet model:

```text
Credit is sustainable when it creates or is supported by cash flow.
Stability can encourage leverage and weaker margins of safety.
Rising collateral can conceal growing dependence on refinancing.
Debt service, maturity, currency, and funding structure determine fragility.
A trigger matters because the structure is already vulnerable.
Contraction can raise real debt burdens when income and prices fall.
Resolution reallocates losses; it does not make them costless.
Recovery requires recognized losses, viable cash flow, credible capital,
and renewed productive investment.
```

Use the framework to estimate which balance-sheet regime best fits the evidence and how a transition could occur. Do not use it as a date-based prophecy. The central practical discipline is to follow debt **stocks, flows, service, currency, maturity, collateral, creditors, and transfers together**.



##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

It is sometimes an appropriate response to reality to go insane. <br/>
**- Philip K. Dick** <br/>


##