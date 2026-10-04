
# Simple tax-loss harvesting: a practical guide

**Author:** OpenAI Codex (AI-assisted research and analysis)  
**Version:** 1.0.0  
**Research date:** October 4, 2026  
**Scope:** U.S. federal taxation of individual investors using ordinary stocks, ETFs, and mutual funds in taxable brokerage accounts. State taxes and special securities require separate treatment.  
**Examples:** Five original hypothetical examples, not investment recommendations or actual account results.

## 1. The technique in plain language

**Tax-loss harvesting means selling an investment below its adjusted cost basis to realize a capital loss, then using that loss under the tax rules.** The investor may buy a suitable replacement to maintain exposure, provided it does not create a wash sale. This can reduce tax on other investment gains, support rebalancing, or create a loss carryforward. [S1](https://www.irs.gov/publications/p550), [S2](https://www.irs.gov/taxtopics/tc409)

The steps are straightforward: identify a losing tax lot, check whether the loss is useful, check replacement purchases, sell the selected lot, and keep the records. Borrowing, short selling, or a hedge-fund-style overlay is unnecessary for this basic technique.

A loss already exists economically before the sale. Harvesting recognizes it for tax purposes; the deduction does not make an unsuccessful investment profitable. Also, a security can have profitable older lots and losing newer lots, so its overall account gain does not tell you whether a particular lot can be harvested.

**Adjusted basis** is the tax amount invested in the shares after relevant adjustments. **Realized** means a taxable disposal has occurred; a negative figure on an account screen is merely unrealized until then. **Tax lot** means a particular purchase group with its own basis and acquisition date.

For a basic cash sale:

`realized capital loss = adjusted basis of shares sold − net sale proceeds`

Costs and basis adjustments must be reflected correctly. The examples below omit transaction costs unless stated.

## 2. How the tax benefit works

Capital gains and losses generally fall into short-term and long-term categories. For ordinary purchased securities, holding more than one year generally gives long-term treatment; one year or less gives short-term treatment. Net the categories under the required rules, then combine opposite net results. You cannot simply elect whichever gain you would prefer to offset. [S2](https://www.irs.gov/taxtopics/tc409), [S3](https://www.irs.gov/instructions/i1040sd)

If total capital losses exceed total gains, an individual generally may deduct up to **$3,000** of the excess against other income annually, or **$1,500 if married filing separately**. Unused amounts generally carry forward while preserving their character. The $3,000 limit does not cap the amount of losses that can offset capital gains. [S2](https://www.irs.gov/taxtopics/tc409)

For example, a $20,000 usable loss can offset a $20,000 capital gain. If there are no gains, the same loss does not ordinarily create a $20,000 deduction against salary this year. Capital losses also do not automatically erase RSU compensation or a bonus; gains on investment shares are a separate category.

Practical value depends on actual taxable income, usable gains, future rates, and timing. An eligible gain already taxed at 0% may offer little immediate harvesting benefit. A loss harvested this year generally cannot be carried back by an ordinary individual investor to offset last year's gains. [S2](https://www.irs.gov/taxtopics/tc409), [S3](https://www.irs.gov/instructions/i1040sd)

The additional **3.8% net investment income tax** may affect the result for qualifying taxpayers; it does not apply to everyone. All five examples use expressly assumed rates and exclude NIIT and state taxes. [S10](https://www.irs.gov/individuals/net-investment-income-tax)

### Tax deferral versus permanent savings

When you replace an investment after selling it for less than its original purchase price, the replacement ordinarily starts with a lower purchase basis. If it later appreciates, selling it can produce a larger taxable gain. Harvesting may therefore move a tax payment into the future rather than eliminate it. This follows from the purchase-basis rule and the gain calculation. [S12](https://www.irs.gov/publications/p551), [S2](https://www.irs.gov/taxtopics/tc409)

That timing can still be valuable: tax dollars retained today can remain invested. A lower future tax rate can improve the result; a higher rate, trading costs, or a poor replacement can reduce it. Example 5 makes the deferral arithmetic explicit.

## 3. The wash-sale rule

For ordinary stock or security losses, acquiring the same or **substantially identical** security within **30 calendar days before or after the sale** can disallow the loss. The sale date sits inside a 61-day window. The restriction can also involve contracts or options to acquire the security. [S1](https://www.irs.gov/publications/p550)

Waiting after the sale does not fix a disqualifying purchase that already occurred before it. Do not interpret the rule as “wait 30 days and buy back”: the 30th day afterward is still inside the window.

For a sale on **October 5, 2026**, the look-back starts September 5 and the post-sale window ends November 4. The earliest date outside the post-sale window is **November 5**, assuming no other triggering transactions. These are calendar-day calculations, not trading-day counts.

### Automatic and outside purchases matter

Dividend reinvestment, recurring investments, and purchases at another broker can create wash sales. Spouse transactions and employee-share activity also need coordination. Broker reporting may miss activity outside the account, so a clean Form 1099-B is not proof that every loss is allowable. [S5](https://www.fidelity.com/learning-center/personal-finance/wash-sales-rules-tax)

In a typical taxable-account wash sale, the disallowed loss is added to replacement-share basis, postponing the benefit. If fewer shares are replaced, only the matched portion may be disallowed. Example 4 shows this. [S5](https://www.fidelity.com/learning-center/personal-finance/wash-sales-rules-tax)

There is an important IRA exception: an individual who causes an IRA or Roth IRA to acquire substantially identical shares within the restricted period can lose the deduction **without an increase in IRA basis**. This is more damaging than ordinary taxable-account deferral. [S4](https://www.irs.gov/irb/2008-03_IRB#RR-2008-5)

### Choosing a replacement

You can buy a suitable investment that is **not substantially identical** immediately; waiting 31 days is not mandatory when a compliant replacement is used. However, a different ticker, issuer, fee, or fund wrapper is not an automatic safe harbor. Fidelity notes that the IRS has not ruled definitively on whether different issuers' ETFs tracking the same index are substantially identical. [S7](https://www.fidelity.com/learning-center/investment-products/etf/tax-rules-for-losses-etfs)

Compare the replacement's index, portfolio, methodology, risk exposure, and purpose. Replacing one company with a diversified industry fund can preserve some sector exposure while changing company-specific risk. An ETF-to-ETF substitution requires a more careful analysis. These are design considerations, not blanket IRS approval of a fund pair. [S7](https://www.fidelity.com/learning-center/investment-products/etf/tax-rules-for-losses-etfs), [S8](https://www.fidelity.com/viewpoints/active-investor/tax-loss-harvesting-using-etfs)

If you cannot identify an acceptable replacement, holding cash until a permitted repurchase is an option—but it creates a risk of missing a market rebound. You also need not return to the original investment at all.

## 4. Plusses and minuses

| Potential plus | Corresponding minus |
| --- | --- |
| Reduces tax on usable capital gains. | The immediate benefit may be small if gains are absent or taxed at a low rate. |
| Excess losses can create a deduction and carryforward. | Much of a large loss may take years to use. |
| Can leave tax dollars available for investing. | Lower replacement basis can increase future taxable gains. |
| Fits naturally with diversification and rebalancing. | A replacement may differ materially from the desired exposure. |
| Can use selected losing lots without selling an entire holding. | Incorrect lot selection can realize gains instead. |
| Can be implemented without leverage or a paid managed account. | Spreads, commissions, fees, and administration can exceed the benefit. |
| Opportunities can occur throughout the year. | Frequent trades increase complexity and wash-sale risk. |

My assessment: the technique is most useful when the loss is valid, the investor can use it, and a good replacement keeps investment risk and costs acceptable. It is less attractive when it requires abandoning a sound portfolio, incurring substantial costs, or banking losses with little prospect of use.

## 5. Exact steps to implement the simple technique

The workflow below combines the cited rules with practical recordkeeping. It assumes a taxable account and ordinary securities; specialized products need a separate review.

### Step 1 — Check the account and taxpayer

Identify the account owner and confirm that the sale occurs in a taxable account. Selling inside an IRA does not create the same deductible personal capital loss. Coordinate outside accounts and relevant household purchases.

### Step 2 — Download your gains and tax lots

Obtain year-to-date realized gains and losses, prior-year carryforwards, and holdings with acquisition dates and adjusted basis. Include known fund distributions and planned taxable sales.

Create a simple worksheet with these columns:

`account | security | lot date | shares | adjusted basis | current value | estimated loss | short/long term | recent purchases | replacement plan`

### Step 3 — Identify the actual losing lots

Calculate the loss on each possible lot using expected net proceeds. Confirm missing or transferred basis before trading. Do not rely only on the holding's average purchase price or total profit/loss.

Use the broker's specific-share identification process where available and appropriate. Retain the lot selection and confirmation; default disposal methods may sell different shares. Mutual-fund average-basis elections can require separate handling. [S6](https://www.fidelity.com/webcontent/ap002390-mlo-content/19.09/help/learn_trading_specific_shares.shtml)

### Step 4 — Calculate the likely usable benefit

Run the required netting calculation using all gains, losses, and carryforwards. Estimate current tax with and without the proposed sale. If the loss is unlikely to be usable soon, discount its future benefit rather than multiplying every loss by today's highest tax rate.

Also estimate replacement expenses and future basis consequences. Do not sell an otherwise suitable investment for a tiny deduction that costs more to obtain.

### Step 5 — Inspect the prior 30 days

Check purchases, dividend reinvestments, automated contributions, and relevant household or employee-share transactions. If matching shares were purchased, determine whether a partial wash sale would arise before treating the whole loss as deductible.

### Step 6 — Control the following 30 days

Pause purchases of the original or substantially identical security where you control them. Turn off its dividend reinvestment if needed; redirect money to cash or an approved alternative. Coordinate with other managers. Purchases outside your control may require changing the plan.

### Step 7 — Select the investment destination

Choose one of three routes:

1. Purchase a reviewed, non-substantially-identical replacement.
2. Hold cash while accepting market exposure changes.
3. Use the sale to fund an intended allocation change.

Compare risk, expenses, spreads, and tax treatment. Avoid assuming that another fund following the exact same index is a guaranteed solution.

### Step 8 — Sell the intended shares

Enter the share quantity and specific lots, inspect the order, and execute using reasonable price controls. Confirm actual proceeds and the shares sold. An unfilled order does not harvest a loss.

For ordinary exchange-traded securities, use the relevant trade date when tracking tax-year timing; do not confuse it with settlement. Allow time for execution and broker procedures rather than leaving the transaction to the last moment of the year. [S1](https://www.irs.gov/publications/p550)

### Step 9 — Execute the replacement plan

Place the approved replacement purchase when appropriate for your account's cash and trading rules. If waiting to repurchase the original, calendar the first date outside the restricted period and check the account again before trading. A return to the original is optional.

### Step 10 — Keep monitoring through the window

Watch for unexpected reinvestment or outside purchases. A December sale can be affected by a January acquisition; the wash-sale check continues across year-end. If the replacement itself falls and you consider harvesting again, reassess both directions of the window before switching back.

### Step 11 — Record the result

Save trade confirmations, lot records, wash-sale checks, replacement details, and any basis adjustments. Log the deductible loss separately from a disallowed portion. Restore recurring investments only when consistent with the plan.

### Step 12 — Reconcile and report

Compare Form 1099-B with your own ledger and outside activity. Use Form 8949 and Schedule D as applicable. The Form 8949 instructions provide code **W** and a positive adjustment for a disallowed wash-sale loss. Track carryforwards using the appropriate worksheet and updated filing instructions. [S11](https://www.irs.gov/instructions/i8949), [S3](https://www.irs.gov/instructions/i1040sd)

Review the technique during ordinary portfolio reviews or meaningful declines. Year-round monitoring can reveal opportunities that disappear before December; daily trading is unnecessary for a simple personal plan. [S9](https://www.fidelity.com/viewpoints/personal-finance/tax-loss-harvesting)

## 6. Five worked examples

These examples assume a U.S. individual, adequate taxable income where needed, correct basis, no transaction costs, and no wash sale except where explicitly stated. Rates are assumed to remain within the relevant bands; state tax and NIIT are excluded. They are calculations, not predictions of market returns.

### Example 1 — Offset a short-term gain

You have **$12,000 of short-term capital gains**. A recently purchased stock lot cost $20,000 and is now worth $15,000. Sell it and use a compliant replacement or exit that exposure.

- Harvested short-term loss: **$5,000**.
- Remaining net short-term gain: `$12,000 − $5,000 = $7,000`.
- At an assumed 24% marginal rate, tax reduction: `$5,000 × 24% = $1,200`.

The $5,000 investment loss is not refunded. You reduce its after-tax burden or defer some tax, depending on future investment outcomes. [S2](https://www.irs.gov/taxtopics/tc409)

### Example 2 — Follow the netting order with mixed holding periods

Before harvesting, you have $2,000 short-term gains and $8,000 long-term gains. Harvest $5,000 short-term losses and $1,000 long-term losses.

| Calculation | Result |
| --- | ---: |
| Short-term net: $2,000 − $5,000 | −$3,000 |
| Long-term net: $8,000 − $1,000 | +$7,000 |
| Combine opposite nets | $4,000 net long-term gain |

Assume 24% on short-term gains and 15% on long-term gains:

- Tax before harvesting: `$2,000 × 24% + $8,000 × 15% = $1,680`.
- Tax afterward: `$4,000 × 15% = $600`.
- **Current tax reduction: $1,080.**

This shows why all $6,000 of harvested losses cannot simply be valued at the 24% rate. [S3](https://www.irs.gov/instructions/i1040sd)

### Example 3 — No gains this year: deduction plus carryforward

Harvest a valid **$10,000 short-term loss**, with no other capital transactions. Assume you are not married filing separately and have sufficient taxable income.

- Current deduction against other income: **$3,000**.
- At an assumed 24% marginal rate, current tax reduction: **$720**.
- Short-term carryforward: **$7,000**, under the simplified facts.

Next year, assume $9,000 long-term gains, no other capital transactions, and the entire carryforward is available. The remaining net gain is **$2,000**. At an assumed 15%, tax is $300 instead of $1,350: another **$1,050 reduction**.

The combined $1,770 occurs across two years. It is not an immediate benefit worth $10,000 times 24%. Actual carryforward calculations depend on taxable income and the worksheet. [S2](https://www.irs.gov/taxtopics/tc409), [S3](https://www.irs.gov/instructions/i1040sd)

### Example 4 — A partial wash sale changes the deduction

Buy 100 shares of a hypothetical stock at $100 each. Sell all 100 at $80: a $2,000 loss. Ten days later, purchase 20 replacement shares of the same stock at $80 in the same taxable account. Assume no other matching purchases.

- Loss per sold share: **$20**.
- Disallowed loss on 20 matched shares: `20 × $20 = $400`.
- Currently allowable loss on the other 80 shares: **$1,600**.
- Replacement purchase cost: **$1,600**.
- Adjusted replacement basis: `$1,600 + $400 = $2,000`, or $100 per share.

The $400 is generally deferred through replacement basis rather than deductible now. If the matching purchase were instead caused in an IRA or Roth IRA, the ruling disallows that matched loss without increasing IRA basis. [S5](https://www.fidelity.com/learning-center/personal-finance/wash-sales-rules-tax), [S4](https://www.irs.gov/irb/2008-03_IRB#RR-2008-5)

### Example 5 — Tax savings today, extra tax after a recovery

An investment originally cost $10,000 and is worth $8,000. Harvest a $2,000 loss and invest the $8,000 in a compliant replacement. Assume the loss offsets long-term gains at 15%, both choices later grow to $12,000, the replacement is eligible for long-term treatment, and you sell five years later.

| Item | No harvesting | Harvesting |
| --- | ---: | ---: |
| Current tax reduction from loss | $0 | $300 |
| Basis before the future sale | $10,000 | $8,000 |
| Value at future sale | $12,000 | $12,000 |
| Future taxable gain | $2,000 | $4,000 |
| Future tax at 15% | $300 | $600 |

The $300 saved today corresponds to **$300 extra tax in five years**. At a 5% discount rate, that extra future payment has a present value of approximately **$235.06**. The timing benefit is approximately **$64.94**, before costs or differences in performance.

If total incremental costs today are $100 and we ignore any tax deduction or basis benefit from those costs, this simplified present-value benefit becomes **−$35.06**. A change in tax rates or investment outcomes would change the result. This is an original arithmetic illustration of deferral, not a forecast of harvesting returns. [S9](https://www.fidelity.com/viewpoints/personal-finance/tax-loss-harvesting)

## 7. Common errors and when to skip the trade

- Treating an account-screen loss as deductible without selling.
- Selling the wrong lot or relying on an unverified basis.
- Ignoring purchases before the sale, a spouse's trades, or reinvested dividends.
- Buying a different ticker that is nevertheless substantially identical.
- Assuming that a retirement-account repurchase preserves the deduction.
- Valuing every dollar of loss at the highest possible tax rate.
- Buying back solely because the waiting period ended, without considering the investment.
- Treating deferred tax as permanently eliminated.

Skip or redesign the trade when the expected usable benefit is smaller than its costs, the replacement creates unwanted risk, or the loss cannot be validated. A harvested loss is a tax-management result; the quality of the portfolio still determines investment performance.

## 8. Sources and reading guide

Sources below were consulted on October 4, 2026. IRS Publication 550 and the individual filing instructions available during this research are the **2025 editions**; the 2026 filing instructions should be checked when preparing a 2026 return. Provider materials explain practical procedures and uncertainties; official IRS guidance controls tax treatment.

| ID | Source | Relevance |
| --- | --- | --- |
| S1 | IRS: [Publication 550 (2025)](https://www.irs.gov/publications/p550) | Investment losses, wash-sale window, holding periods, and trade-date treatment. |
| S2 | IRS: [Topic 409—Capital gains and losses](https://www.irs.gov/taxtopics/tc409) | Capital gains, annual loss deduction, and carryforwards. |
| S3 | IRS: [Schedule D instructions (2025)](https://www.irs.gov/instructions/i1040sd) | Netting, tax calculations, and carryforward worksheets. |
| S4 | IRS: [Revenue Ruling 2008-5, Internal Revenue Bulletin 2008-3](https://www.irs.gov/irb/2008-03_IRB#RR-2008-5) | IRA and Roth IRA replacement-purchase treatment. |
| S5 | Fidelity: [Wash-Sale Rules—Avoid this tax pitfall](https://www.fidelity.com/learning-center/personal-finance/wash-sales-rules-tax) | Partial matching, outside transactions, and automatic reinvestment. |
| S6 | Fidelity: [Trading Specific Shares](https://www.fidelity.com/webcontent/ap002390-mlo-content/19.09/help/learn_trading_specific_shares.shtml) | Selecting tax lots and retaining transaction information. |
| S7 | Fidelity: [Tax Rules for ETF Losses](https://www.fidelity.com/learning-center/investment-products/etf/tax-rules-for-losses-etfs) | Substantially-identical uncertainty for ETFs and substitution considerations. |
| S8 | Fidelity: [Tax-loss harvesting using ETFs](https://www.fidelity.com/viewpoints/active-investor/tax-loss-harvesting-using-etfs) | Maintaining exposure with suitable replacement investments. |
| S9 | Fidelity: [What is tax-loss harvesting and how does it work?](https://www.fidelity.com/viewpoints/personal-finance/tax-loss-harvesting) | Basic strategy, future basis consequences, and year-round review. |
| S10 | IRS: [Net Investment Income Tax](https://www.irs.gov/individuals/net-investment-income-tax) | Conditional 3.8% additional tax. |
| S11 | IRS: [Form 8949 instructions (2025)](https://www.irs.gov/instructions/i8949) | Sale reporting and wash-sale adjustments. |
| S12 | IRS: [Publication 551 (December 2025)—Basis of Assets](https://www.irs.gov/publications/p551) | Purchase basis and subsequent basis adjustments. |

<!--
DOCUMENT_METADATA
document_id: simple-tax-loss-harvesting
title: Simple tax-loss harvesting: a practical guide
author: OpenAI Codex (AI-assisted research and analysis)
version: 1.0.0
created: 2026-10-04
last_updated: 2026-10-04
research_as_of: 2026-10-04
version_history:
  - version: 1.0.0
    date: 2026-10-04
    changes: Initial researched guide; U.S. individual tax rules; plusses and minuses; 12 implementation steps; five original worked examples; wash-sale and ETF-substitution considerations; deferral and cost calculations; linked source register.
metadata_visibility: HTML comment hidden in ordinary Markdown rendering; visible in source, not confidential or encrypted.
prompt_history:
  - version: 1.0.0
    date: 2026-10-04
    note: This query is the original prompt for the simple tax-loss harvesting document. Both requested prompt fields are retained verbatim.
original_prompt_verbatim:
Create an MD document that you can download on the simple tax-loss harvesting technique. Research and provide links to all sources. Explain the strategy in detail. Provide the plusses and minuses on the strategy. Provide the exact steps to implement the strategy. Give 5 examples of the strategy. Version this document and provide a hidden section with the versioning and the prompt for this query and the original prompt provided.
current_query_prompt_verbatim:
Create an MD document that you can download on the simple tax-loss harvesting technique. Research and provide links to all sources. Explain the strategy in detail. Provide the plusses and minuses on the strategy. Provide the exact steps to implement the strategy. Give 5 examples of the strategy. Version this document and provide a hidden section with the versioning and the prompt for this query and the original prompt provided.
END_DOCUMENT_METADATA
-->


##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
