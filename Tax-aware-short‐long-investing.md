# Cliff Asness and AQR: tax-aware long-short investing

**Author:** OpenAI Codex (AI-assisted research and analysis)  
**Version:** 1.0.0  
**Research date:** October 4, 2026  
**Jurisdiction:** U.S. federal taxation of taxable investors, principally individuals. State taxes, entity structures, and individual circumstances require separate analysis.  
**Examples:** Five original, hypothetical worked examples; none represents an actual AQR account or promised result.

## 1. What Asness advocates

The objective is **higher after-tax wealth**, combining systematic investing with decisions about when to realize gains and losses. It is not simply an instruction to buy losing stocks for deductions.

Cliff Asness explains his support for evaluating investments after tax in his January 2021 essay, *Now There’s Nothing Certain But Death*. He highlights research separating passive market exposure from active long-short exposures, so active trading need not repeatedly realize gains on the entire market component. [S1](https://www.aqr.com/Insights/Perspectives/Now-Theres-Nothing-Certain-But-Death)

“Asness’s strategy” is useful shorthand, but the detailed research is collaborative. Key papers are authored by AQR researchers and academic coauthors including Nathan Sosner, Joseph Liberman, Stanley Krasner, Clemens Sialm, and others. It would be inaccurate to describe the whole framework as a formula solely invented by Asness. [S2](https://www.aqr.com/insights/research/working-paper/the-tax-benefits-of-separating-alpha-from-beta), [S3](https://www.aqr.com/insights/research/journal-article/beyond-direct-indexing-dynamic-direct-long-short-investing)

AQR currently describes **Flex** as a diversified equity portfolio using long and short positions with tax-aware implementation. AQR also offers tax-aware alternatives. Those are different mandates and wrappers; this report does not assume that all AQR products have identical tax mechanics. [S4](https://www.aqr.com/learning-center/tax-aware-investing)

The strongest candidate is a taxable investor with usable capital gains, sufficient capital and liquidity, a long horizon, and tolerance for active risk. A tax-exempt or retirement account does not receive the same personal capital-loss benefit. High tax rates alone do not make the strategy worthwhile.

## 2. How the portfolio works

### Long and short exposures

A long position gains when its price rises. A short position ordinarily involves borrowing shares, selling them, then buying shares to return to the lender. Rising prices hurt the short seller. The short seller also faces borrowing costs, dividend-replacement payments, and potentially unbounded losses on an individual short. [S10](https://www.sec.gov/investor/pubs/regsho.htm?os=os)

The notation **130/30** describes long positions worth 130% of account net asset value and short positions worth 30%, measured at a point in time. Gross exposure is their sum; net exposure is their difference.

| Illustrative configuration | Long exposure | Short exposure | Gross exposure | Net exposure |
| --- | ---: | ---: | ---: | ---: |
| Long-only | 100% | 0% | 100% | 100% |
| 130/30 | 130% | 30% | 160% | 100% |
| 150/50 | 150% | 50% | 200% | 100% |
| 200/100 | 200% | 100% | 300% | 100% |
| 100/100 market-neutral design | 100% | 100% | 200% | 0% |

These are arithmetic illustrations, not a list of current Flex tiers. Dollar net exposure is not the same as market beta: securities have different sensitivities. A 100% net portfolio can still have significant market exposure, factor risk, and tracking error. A zero-net portfolio is not risk-free.

One way to understand a 130/30 portfolio is a 100% equity core plus a 30% long / 30% short active extension. The active extension expresses relative preferences: own more attractive securities and short less attractive ones. Actual collateral, financing, and trading arrangements are more complex than treating short proceeds as freely available cash. [S2](https://www.aqr.com/insights/research/working-paper/the-tax-benefits-of-separating-alpha-from-beta), [S3](https://www.aqr.com/insights/research/journal-article/beyond-direct-indexing-dynamic-direct-long-short-investing)

### The investment engine

The manager ranks securities using systematic investment views, such as valuation, momentum, and quality, and then constructs a diversified portfolio under risk constraints. Tax awareness changes which trades and tax lots are attractive, rather than replacing the investment thesis. [S5](https://www.aqr.com/Insights/Research/Tax-Aware-Investing/Looking-Under-the-Hood-of-Long-Short-Tax-Aware-Strategies)

In my conceptual formulation, the optimizer balances:

`expected investment return − risk penalty − trading/financing costs − expected tax cost`

This is an explanatory objective, not AQR’s disclosed production code. The tax term depends on cost basis, holding period, available gains and carryforwards, expected future tax rates, and when positions might be liquidated. A loss with no near-term use may be much less valuable than one offsetting a current gain.

### The tax engine

The portfolio can realize losses on individual positions while remaining economically profitable overall. In a rising market, short positions can lose while long positions gain; in a falling market, long positions can supply losses. These losses are real position-level economic losses, potentially offset by gains elsewhere—not fictional deductions. [S3](https://www.aqr.com/insights/research/journal-article/beyond-direct-indexing-dynamic-direct-long-short-investing)

Crucially, AQR’s research comparing tax-aware and tax-agnostic long-short factor portfolios finds that much of the incremental tax benefit comes from **deferring short-term gains on long positions**, rather than simply selling more losers. Thus, harvesting losses is only part of the explanation. [S5](https://www.aqr.com/Insights/Research/Tax-Aware-Investing/Looking-Under-the-Hood-of-Long-Short-Tax-Aware-Strategies)

There are three distinct benefits to evaluate:

1. **Timing:** retaining money that would otherwise be paid as tax allows it to remain invested.
2. **Tax character:** avoiding some short-term gains and later realizing eligible long-term gains can reduce the applicable tax rate.
3. **Portfolio flexibility:** realized losses may offset gains elsewhere, including a planned diversification sale, subject to the taxpayer’s actual netting rules.

None guarantees higher wealth. Costs, poor stock selection, unused losses, changing tax rates, or premature liquidation can consume the benefit.

## 3. Tax rules that determine whether it works

The latest IRS Publication 550 available in this research is the 2025 edition. Current IRS topic pages supplement it. The rules below are a summary; implementation requires applying them to the exact securities, taxpayer, and account structure.

| Issue | Practical consequence | Source |
| --- | --- | --- |
| Capital-loss netting | Short- and long-term categories are netted under prescribed rules. Capital losses can offset capital gains; excess individual net losses generally have a $3,000 annual deduction against other income, or $1,500 for married filing separately, with carryforwards. | S8 |
| Compensation versus gains | Capital losses do not generally offset unlimited salary, bonuses, or RSU compensation. Gains after shares are acquired are a separate matter. | S8 |
| Wash sales | Losses can be disallowed when substantially identical securities are acquired within 30 days before or after a sale. Household accounts and IRA purchases can matter. Short-sale losses have special rules. | S7 |
| Constructive sales and straddles | Certain offsetting transactions can accelerate gains or defer losses. Shorting the same appreciated holding is not a simple tax-free diversification solution. | S7 |
| Short-sale character | Do not assume every short-related loss is automatically short-term; holding-period and related-position rules require review. | S7 |
| Investment interest | Deductibility is limited by applicable net investment income and related rules. An assumed tax deduction should not disguise expensive financing. | S12 |
| Net investment income tax | The additional 3.8% tax can apply depending on income and other conditions. It is not imposed uniformly on every investor or income item. | S9 |

The examples use assumed rates of **40.8% for relevant short-term capital gains** and **23.8% for relevant long-term gains**, representing 37% or 20% plus an applicable 3.8% NIIT. These are illustrative marginal rates, not the reader’s computed tax rates. State taxes and deductions are excluded.

Losses must reach the same relevant taxpayer and be available in the appropriate tax year. Selling an appreciated asset last year does not ordinarily become offsettable merely because a new individual capital loss is harvested this year. Plan the timing before relying on a projected loss budget. [S8](https://www.irs.gov/taxtopics/tc409)

### Account wrapper matters

An individually managed taxable account can realize gains and losses belonging directly to its owner. A partnership’s allocations, reporting, and ownership rules differ. A conventional mutual fund generally retains its own capital losses rather than distributing them as an individual capital-loss deduction to shareholders; owning a “tax-aware” fund therefore does not automatically reproduce account-level harvesting. The SEC’s investor explanation describes distributions of fund capital gains net of capital losses. [S13](https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-funds-etfs/mutual-funds)

Confirm whether an offered mandate is an SMA, investor-specific vehicle, partnership, or fund, and whether reporting uses Form 1099 or Schedule K-1. Do not infer eligibility, minimums, liquidity, or fees from another product’s terms. I did not verify a universal public minimum or fee schedule for Flex.

## 4. The plusses and minuses

| Potential plus | Corresponding minus |
| --- | --- |
| More opportunities to realize losses than a mature long-only portfolio. | Additional gross exposure and active risk are required; losses are not guaranteed. |
| Opportunities on both sides can be less dependent on market direction. | The account can still decline materially, even if useful losses arise. |
| Gain deferral keeps tax dollars invested longer. | Deferred gains can reappear as a substantial liquidation tax bill. |
| Long-term rather than short-term realization may improve tax character. | Waiting changes investment exposure and can allow prices to deteriorate. |
| Losses can support diversification of appreciated holdings. | Transition may take time; concentrated collateral and financing remain risky. |
| Systematic diversification can reduce dependence on one idea. | Value, momentum, quality, and other factor exposures can underperform together. |
| An institutional manager can negotiate financing and operate sophisticated controls. | Fees, borrow costs, spreads, advisor costs, and tax administration increase the hurdle. |
| The approach can manage risk and taxes jointly. | Proprietary optimization is difficult to reproduce with a few retail trades. |

AQR’s May 2025 response to criticisms acknowledges that long-short portfolios have higher implementation costs and need a credible pre-tax return case. It illustrates how interest on short collateral can partly offset long financing costs under institutional arrangements. That is a financing model, not a guaranteed retail borrowing rate. [S6](https://www.aqr.com/-/media/AQR/Documents/Insights/Tax-Matters/AQR-Tax-Matters-Experience-Matters-Addressing-Five-Common-Criticisms-of-Tax-Aware-Long-Short-Strategies.pdf?sc_lang=en)

The paper also argues that experienced, diversified implementations can manage margin and short-borrow risks effectively. My assessment is more conditional: diversification helps, but negotiated margin terms, collateral concentration, correlated losses, recalls, and changing broker requirements still deserve explicit stress testing. Brokers can force liquidation, and a tax objective cannot prevent that. [S6](https://www.aqr.com/-/media/AQR/Documents/Insights/Tax-Matters/AQR-Tax-Matters-Experience-Matters-Addressing-Five-Common-Criticisms-of-Tax-Aware-Long-Short-Strategies.pdf?sc_lang=en), [S11](https://www.finra.org/investors/insights/margin-calls)

## 5. Exact implementation steps

These are **concrete operational steps for a generic tax-aware long-short program**, not a claim to replicate AQR’s proprietary stock-ranking or optimization system. Current holdings, model weights, and execution parameters were not publicly disclosed. A professionally managed implementation still requires the investor to complete the planning decisions below.

### Step 1 — Establish the objective and comparator

Specify the benchmark, horizon, cash requirements, maximum acceptable loss, and whether the goal is market exposure, diversification, or alternative returns. Compare against a low-cost ETF and, where relevant, ordinary direct indexing.

**Output:** a one-page mandate defining success in after-tax dollars, not just harvested-loss percentages.

### Step 2 — Build the taxpayer and gains inventory

With the tax preparer, list current realized gains by character, expected gains this year, carryforwards, marginal rates, NIIT exposure, state treatment, and restrictions. Separate gains from compensation and identify the legal owner of each account.

**Output:** an annual capital-gain budget showing when and by whom losses could be used.

### Step 3 — Import complete lot-level holdings

Collect ticker/CUSIP, quantity, acquisition date, adjusted basis, unrealized gain, restrictions, and planned outside transactions. Include dividend reinvestment, employee-share purchases, spouse activity, and relevant retirement-account transactions for wash-sale coordination.

**Output:** a reconciled tax-lot ledger and restricted-security list.

### Step 4 — Select the wrapper and obtain actual terms

Request the manager’s account structure, eligibility, minimum, liquidity, reporting method, full fees, custody arrangement, and financing agreement. Ask for live performance alongside simulations and tax assumptions. A generic brochure is insufficient to establish personal economics.

**Output:** the offering/account documents and an itemized cost sheet.

### Step 5 — Set exposure and risk limits

Choose long/short targets based on investment risk and financing capacity—not the largest advertised loss target. Set market beta, gross exposure, tracking-error limits, sector and security limits, concentration restrictions, and margin liquidity reserves.

**Output:** numeric risk limits approved before trading. A 130/30 example is a design choice, not a default recommendation.

### Step 6 — Test financing under adverse conditions

Calculate costs using actual long financing, short rebates, borrow fees, dividends owed, and idle-cash terms. Model larger spreads, lower rebates, recalls, and reduced collateral eligibility. Confirm whether quoted fees apply to NAV or gross assets.

**Output:** base and stressed financing cash flows plus a margin-response plan.

### Step 7 — Define the investment model

For an independently built strategy, specify liquid eligible securities and documented valuation, quality, and momentum signals; use only data available at the decision date. Define how these signals generate expected returns and risk estimates. Exclude securities whose borrow or liquidity costs overwhelm the thesis.

**Output:** a repeatable investment rule set. These instructions provide a framework, not evidence that a newly designed model has an edge.

### Step 8 — Run tax and exposure checks before generating trades

Evaluate wash sales, short-sale character, constructive sales, straddles, and restricted positions. Separate pending tax analysis from approved trades. Different securities are not automatically safe substitutes solely because their ticker symbols differ.

**Output:** an approved security and tax-lot universe.

### Step 9 — Optimize trades jointly

For each candidate trade, calculate expected investment benefit, tracking-error impact, transaction and financing costs, realized gain/loss, holding period, and estimated tax consequence. Weight immediate usable losses differently from uncertain future carryforwards. Retain a profitable position when the estimated investment benefit of selling is smaller than its tax cost, unless risk limits require an exit.

**Output:** a lot-specific trade list and before/after exposure report.

### Step 10 — Transition existing assets deliberately

Determine which assets can transfer in kind without a sale and which need liquidation. Preserve accurate basis records. For concentrated low-basis holdings, schedule sales against **realized usable losses**, rather than promising that projected losses will arrive.

**Output:** a dated transition plan, including a fallback if loss generation disappoints.

### Step 11 — Execute and reconcile

Obtain short locates through the broker, trade with price and liquidity controls, retain confirmations, and reconcile positions, basis, realized tax character, and financing charges. A submitted order is not a completed loss realization.

**Output:** a reconciled daily account ledger.

### Step 12 — Monitor continuously and review periodically

Monitor margin, short availability, recalls, concentration, and outside trades daily. Review investment signals and tax budgets on a documented schedule; event-driven risk may require faster action. Sell for risk control when necessary rather than allowing tax deferral to trap an unwanted exposure.

**Output:** a dashboard separating pre-tax return, costs, realized losses, usable tax benefit, unrealized gains, and estimated exit taxes.

### Step 13 — Complete year-end reporting

Reconcile broker reports and any K-1 with the tax-lot ledger, including outside-account adjustments. Prepare the relevant capital-gain forms and loss-carryforward schedules; verify any investment-interest deduction separately. Continue checking January transactions that can affect December losses.

**Output:** a tax-preparer-reviewed realization and carryforward schedule.

### Step 14 — Review the exit before committing capital

Price at least three routes: full liquidation, staged reduction to a lower-extension portfolio, and continued management with planned withdrawals. Estimate tax, cost, risk, and transferability for each. Compare terminal spendable wealth after tax with the original comparator.

**Output:** a funded, realistic exit plan—not an assumption that deferral lasts forever.

## 6. Five worked examples

All examples are simplified illustrations developed for this report. Prices and tax rates are assumed; financing and other costs are excluded unless specified. Losses are assumed valid, usable, and not disallowed. References establish the mechanisms; the calculations are original.

### Example 1 — A rising market produces short-side losses

Start with $1 million NAV, $1.3 million long, and $300,000 short. Assume every held stock rises 10% over a short period.

| Component | Economic result |
| --- | ---: |
| Long side | +$130,000 |
| Short side | −$30,000 |
| Total before costs | +$100,000 |

Cover the losing shorts, keep the appreciated longs, and restore exposure using suitable non-identical positions after tax review. Assume the $30,000 realized loss is short-term and offsets a $30,000 portion of unrelated short-term capital gains taxed at 40.8%.

**Current tax reduction:** `$30,000 × 40.8% = $12,240`.

The account earned money before costs while realizing losses. However, it still holds $130,000 of unrealized long gains. The benefit may be partly deferred tax, and factor selection in this toy example generated no return beyond the assumed market move. [S3](https://www.aqr.com/insights/research/journal-article/beyond-direct-indexing-dynamic-direct-long-short-investing), [S7](https://www.irs.gov/publications/p550), [S8](https://www.irs.gov/taxtopics/tc409)

### Example 2 — A falling market supplies losses but destroys wealth

Use the same starting portfolio, but every stock falls 10%. Assume positions were recently established and are all closed with the stated short-term treatment.

| Component | Realized result |
| --- | ---: |
| Long side | −$130,000 |
| Short side | +$30,000 |
| Net | −$100,000 |

If another investment produced $100,000 of short-term gains, netting can reduce its assumed tax by **$40,800**. Yet the economic loss remains $100,000: the net cost is **$59,200 after the assumed tax reduction**, before implementation costs.

This shows why a large harvested-loss number is not evidence of successful investing. Without sufficient usable gains, much of the loss may instead become a carryforward. [S8](https://www.irs.gov/taxtopics/tc409)

### Example 3 — Deferring a winner changes tax character

A long position has a $100,000 unrealized gain after eight months. Immediate sale would create an assumed $40,800 tax bill. The manager retains it until an eligible long-term holding period and then sells; assume the gain remains exactly $100,000.

- Immediate short-term realization: **$40,800** tax.
- Later eligible long-term realization: **$23,800** tax.
- Nominal difference: **$17,000**, plus the time value of postponement.

The gain itself is not made tax-free. A price decline, change in rates, or required risk reduction can change the result. The decision requires weighing expected investment outcomes against taxes, rather than holding every winner mechanically. This illustrates the gain-deferral mechanism emphasized by AQR. [S5](https://www.aqr.com/Insights/Research/Tax-Aware-Investing/Looking-Under-the-Hood-of-Long-Short-Tax-Aware-Strategies), [S8](https://www.irs.gov/taxtopics/tc409), [S9](https://www.irs.gov/individuals/net-investment-income-tax)

### Example 4 — Gradually diversifying a low-basis holding

An investor owns a $1 million position with $200,000 adjusted basis. Sell a proportional $250,000 slice, with $50,000 basis, realizing a **$200,000 long-term gain**. Assume the tax-aware portfolio has already realized **$200,000 of usable net capital losses** in the same tax year for the same taxpayer, with no other netting complications.

- Gain from diversification: **$200,000**.
- Available loss offset: **$200,000**.
- Assumed current tax avoided on that gain: `$200,000 × 23.8% = $47,600`.
- Remaining original holding: **$750,000 value and $150,000 basis**, assuming unchanged prices.

Reinvest the sale proceeds into diversified exposure. The original concentration is reduced, but the overlay’s unrealized gains and any collateral exposure remain relevant. If realized losses were only $80,000, a $120,000 net gain would remain under these simplified assumptions.

This is an illustration of coordinating two portfolios, not a prediction that a $1 million account can generate $200,000 of losses on schedule. [S3](https://www.aqr.com/insights/research/journal-article/beyond-direct-indexing-dynamic-direct-long-short-investing), [S8](https://www.irs.gov/taxtopics/tc409)

### Example 5 — Costs and the exit bill consume the tax benefit

Consider incremental results versus a comparator over five years. Assume identical pre-tax investment performance before incremental costs, no subsequent loss generation, and these cash flows:

- End of year 1: a $100,000 usable loss reduces tax by **$40,800**.
- End of each year 1–5: incremental fees and implementation costs total **$15,000**, with no assumed deduction.
- End of year 5: liquidation realizes an incremental $100,000 long-term gain, producing **$23,800** tax.
- Discount rate: **5%**; all amounts are assumed cash flows, without changes to other account taxes.

| Incremental cash flow | Present value |
| --- | ---: |
| Year-1 tax reduction | +$38,857 |
| Five annual cost payments | −$64,942 |
| Year-5 liquidation tax | −$18,648 |
| **Net incremental value** | **−$44,733** |

The tax timing and character alone have approximately $20,209 positive present value, but the assumed continuing costs overwhelm it. New usable losses or genuine pre-tax outperformance could improve the outcome; worse investment performance could reduce it further. This is a sensitivity example, not a forecast of AQR costs. [S3](https://www.aqr.com/insights/research/journal-article/beyond-direct-indexing-dynamic-direct-long-short-investing), [S6](https://www.aqr.com/-/media/AQR/Documents/Insights/Tax-Matters/AQR-Tax-Matters-Experience-Matters-Addressing-Five-Common-Criticisms-of-Tax-Aware-Long-Short-Strategies.pdf?sc_lang=en)

## 7. Research evidence and its limits

In historical simulations, AQR’s 2023 *Beyond Direct Indexing* research finds that ordinary direct-indexing losses tend to diminish as a portfolio ages, while certain higher-extension long-short designs can produce larger cumulative net losses. It also finds that fully liquidating the extensions realizes much of the previously deferred gain. These are simulated outcomes conditional on leverage, active risk, model performance, and assumptions—not guaranteed live-account benefits. [S3](https://www.aqr.com/insights/research/journal-article/beyond-direct-indexing-dynamic-direct-long-short-investing)

The September 2026 *Not Locked Up* discussion presents research suggesting that meaningful withdrawals can sometimes occur without fully liquidating the strategy or forfeiting all tax efficiency. This qualifies the simplistic claim that the investor can never obtain cash. It does not establish that every withdrawal, or a complete exit, can occur tax-free. [S14](https://www.aqr.com/Insights/Research/Tax-Aware-Investing/Not-Locked-Up-Accessing-Liquidity-in-Tax-Aware-Portfolios)

Asness’s perspective and AQR’s research are primary evidence for what the firm advocates, but AQR also markets these strategies. Evaluate their assumptions and obtain account-specific, net-of-all-cost performance. Do not treat backtests, forecast “tax alpha,” or an unrealized pre-liquidation advantage as independently audited terminal wealth.

An appropriate evaluation should show:

- Performance before tax after all investment costs.
- The tax effect actually usable by the investor, including outside gains.
- The remaining unrealized gain and estimated liquidation tax.
- Margin requirements and stressed liquidity.
- Results under zero or negative active outperformance.
- A comparable ETF or direct-indexing result under the same horizon and tax assumptions.

### Estate planning is a separate assumption

Some deferral arguments assume appreciated securities are retained until death. Inherited property generally receives a basis tied to date-of-death fair market value, subject to exceptions. That can change the fate of unrealized gains, but account structure, estate inclusion, liabilities, and applicable law require review. Do not count permanent tax elimination as an automatic long-short return. [S15](https://www.irs.gov/faqs/interest-dividends-other-types-of-income/gifts-inheritances/gifts-inheritances)

## 8. Assessment

The approach has a coherent economic rationale: keep market exposure, apply diversified active views, and manage tax realizations at the same time. It can be useful when an investor has substantial usable capital gains, favorable financing, a credible manager, and time to handle transitions and exits.

Its central weakness is that it combines several difficult tasks—active investment returns, leverage, short borrowing, and tax management. Tax savings cannot reliably rescue poor investing or excessive costs. The decision should rest on expected **after-tax, after-cost, spendable wealth**, with both unfavorable investment scenarios and liquidation included.

## 9. Sources and reading guide

All linked sources below were consulted for this report on October 4, 2026. Dates identify the source publication where available. References are primary research, manager disclosures, or official tax/regulatory guidance. Repeated in-text IDs refer to the same source, not separate evidence.

| ID | Source | What it supports |
| --- | --- | --- |
| S1 | Cliff Asness, January 15, 2021: [Now There’s Nothing Certain But Death](https://www.aqr.com/Insights/Perspectives/Now-Theres-Nothing-Certain-But-Death) | Asness’s own argument for after-tax investing. |
| S2 | Liberman, Sialm, Sosner, Wang, January 15, 2020: [The Tax Benefits of Separating Alpha from Beta](https://www.aqr.com/insights/research/working-paper/the-tax-benefits-of-separating-alpha-from-beta) | Separating active trading from market exposure. |
| S3 | Liberman, Krasner, Sosner, Freitas, August 31, 2023: [Beyond Direct Indexing: Dynamic Direct Long-Short Investing](https://www.aqr.com/insights/research/journal-article/beyond-direct-indexing-dynamic-direct-long-short-investing) | Extensions, simulated harvesting capacity, de-risking, and liquidation. |
| S4 | AQR: [Tax-Aware Investing learning center](https://www.aqr.com/learning-center/tax-aware-investing) | Current description of Flex and alternatives; some page figures dated June 30, 2026. |
| S5 | AQR, October 27, 2023: [Looking Under the Hood of Long/Short Tax-Aware Strategies](https://www.aqr.com/Insights/Research/Tax-Aware-Investing/Looking-Under-the-Hood-of-Long-Short-Tax-Aware-Strategies) | Gain deferral versus loss harvesting. |
| S6 | AQR, May 2025: [Experience Matters: Addressing Five Common Criticisms](https://www.aqr.com/-/media/AQR/Documents/Insights/Tax-Matters/AQR-Tax-Matters-Experience-Matters-Addressing-Five-Common-Criticisms-of-Tax-Aware-Long-Short-Strategies.pdf?sc_lang=en) | Financing, margin, shorting, and the need for investment returns. |
| S7 | IRS: [Publication 550 (2025)](https://www.irs.gov/publications/p550) | Wash sales, short-sale taxation, constructive sales, and straddles. |
| S8 | IRS: [Topic 409—Capital gains and losses](https://www.irs.gov/taxtopics/tc409) | Holding periods, netting, deductions, and carryforwards. |
| S9 | IRS: [Net Investment Income Tax](https://www.irs.gov/individuals/net-investment-income-tax) | Conditional 3.8% tax. |
| S10 | SEC: [Key Points About Regulation SHO](https://www.sec.gov/investor/pubs/regsho.htm?os=os) | Short-sale mechanics and risks. |
| S11 | FINRA: [Know What Triggers a Margin Call](https://www.finra.org/investors/insights/margin-calls) | Broker requirements and forced-liquidation risks. |
| S12 | IRS: [About Form 4952](https://www.irs.gov/forms-pubs/about-form-4952) | Investment-interest deduction limits. |
| S13 | SEC Investor.gov: [Mutual Funds](https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-funds-etfs/mutual-funds) | Fund distributions of gains net of capital losses. |
| S14 | AQR, September 8, 2026: [Not Locked Up: Accessing Liquidity in Tax-Aware Portfolios](https://www.aqr.com/Insights/Research/Tax-Aware-Investing/Not-Locked-Up-Accessing-Liquidity-in-Tax-Aware-Portfolios) | Withdrawal research and limits of liquidation claims. |
| S15 | IRS: [Gifts & inheritances FAQ](https://www.irs.gov/faqs/interest-dividends-other-types-of-income/gifts-inheritances/gifts-inheritances) | General inherited-basis framework. |

<!--
DOCUMENT_METADATA
document_id: cliff-asness-tax-aware-long-short
title: Cliff Asness and AQR: tax-aware long-short investing
author: OpenAI Codex (AI-assisted research and analysis)
version: 1.0.0
created: 2026-10-04
last_updated: 2026-10-04
research_as_of: 2026-10-04
version_history:
  - version: 1.0.0
    date: 2026-10-04
    changes: Initial sourced report; Asness attribution and collaborative AQR research; portfolio and tax mechanics; plusses and minuses; 14 operational steps; five hypothetical numerical examples; wrapper, financing, liquidation, and evidence limitations; linked source register.
metadata_visibility: HTML comment hidden in normal Markdown rendering; visible in the source file, not confidential or encrypted.
prompt_history:
  - version: 1.0.0
    date: 2026-10-04
    note: The current query is also the original prompt for this document; no earlier Asness-specific prompt was supplied in this conversation.
original_prompt_verbatim:
Create an MD document that you can download on Cliff Asness tax-aware long-short investment. Research and provide links to all sources. Explain the strategy in detail. Provide the plusses and minuses on the strategy. Provide the exact steps to implement the strategy. Give 5 examples of the strategy. Version this document and provide a hidden section with the versioning and the prompt for this query and the original prompt provided.
current_query_prompt_verbatim:
Create an MD document that you can download on Cliff Asness tax-aware long-short investment. Research and provide links to all sources. Explain the strategy in detail. Provide the plusses and minuses on the strategy. Provide the exact steps to implement the strategy. Give 5 examples of the strategy. Version this document and provide a hidden section with the versioning and the prompt for this query and the original prompt provided.
END_DOCUMENT_METADATA
-->



##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
