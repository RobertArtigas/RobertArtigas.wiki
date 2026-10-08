# Alexander Green’s microcap strategy: rules, investment ideas, returns, and cycles

**Author:** OpenAI Codex (AI-assisted research and analysis)  
**Version:** 1.0.0  
**Research date:** October 3, 2026  
**Scope:** Publicly accessible evidence; no access to the current subscriber portfolio. Historical recommendations are not automatically current buy recommendations. This is investment research, not a personalized allocation plan.

## 1. What the strategy actually tries to do

Alexander Green is the Oxford Club’s chief investment strategist. His **Oxford Microcap Trader** service seeks overlooked businesses whose operating growth could lead to much larger valuations or acquisition. The official service description combines growth and value; its “10X” language describes upside potential, not a demonstrated probability or promised return. [Official service description](https://oxfordclub.com/publications/oxford-microcap-trader/)

My interpretation is that the approach combines **business growth, valuation, insider conviction, and price confirmation**, followed by active exits. It tries to buy before widespread investor recognition and participate as expectations improve. It is more involved than buying every small company or holding a cheap stock indefinitely.

Three distinctions matter:

- **Microcap is a size category, not a quality label.** The SEC describes a typical upper boundary of roughly $250–300 million. Good and bad businesses can both be microcaps. Small size does not eliminate penny-stock, disclosure, or liquidity risks. [SEC microcap guide](https://www.sec.gov/about/reports-publications/investorpubsmicrocapstock)
- **Green’s investment universe has changed.** A 2021 Oxford article used a ceiling below $1 billion—already broader than conventional microcaps. A later campaign, discussed below, reportedly broadened it further. [Oxford’s 2021 explanation](https://oxfordclub.com/2021/06/the-smart-way-to-invest-in-todays-fastest-growing-stocks/)
- **A business becoming ten times larger and a stock returning 10X are different outcomes.** New shares, debt, changing valuation multiples, and distributions affect the shareholder’s result. A 10X ending value equals a 900% gain; a 1,000% gain equals 11X ending value.

## 2. The documented rules—and how they evolved

### A. Green’s direct public tutorial from 2020

His June 2020 tutorial describes:

1. A useful, innovative product with demonstrated customer demand.
2. At least three consecutive fiscal quarters of sales growth.
3. A share price below book value per share.
4. A buying trigger: the original explanation used a volume surge, but an editorial update explicitly substituted large insider buying.
5. Buying on business prospects and selling through price discipline.
6. Raising laddered stops as shares advance.
7. After a gain of at least 100%, selling half to recover the original investment and allowing the balance to continue participating.

These are historical published rules, not proof that every later recommendation meets the same screen. [Green’s original tutorial](https://oxfordclub.com/2020/06/accelerated-wealth-the-secret-world-of-microcaps/)

### B. A later four-metric campaign, reported in November 2024

Stock Gumshoe reproduced campaign criteria as: three quarters of sales growth; improved earnings per share over the preceding year; a 14-day relative strength index above 40; and recent insider activity. It also reported a target capitalization below $3 billion. This is **secondary reporting of an advertisement**, not independently verified current subscriber instructions. The insider criterion’s reported wording is less precise than a requirement for genuine cash purchases. [November 14, 2024 campaign analysis](https://www.stockgumshoe.com/reviews/oxford-microcap-trader/answers-alexander-greens-three-secret-microcaps-most-likely-to-10x-next-teased-in-microcap-millionaire-academy-ads/comment-page-1/)

Do not combine every historical criterion into one supposedly permanent formula. Below-book valuation appears in the direct 2020 tutorial; the later reported screen adds earnings improvement and a momentum threshold. The public evidence does not establish an unchanged, fully reproducible 2026 algorithm.

### C. The official handbook clarifies trading and exits

The Oxford membership handbook says Microcap Trader sends at least weekly communications, can recommend options when available, liquid, and reasonably priced, and determines holding periods by price action—sometimes days or weeks. Its laddered stops depend on **individual stock volatility**, rather than a fixed percentage. Exit alerts can cover both stock and associated options. [Official handbook, printed page 41 / PDF page 44](https://s3.amazonaws.com/assets.oxfordclub.com/books/OXC-Membership-Handbook.pdf)

This distinction prevents a common mistake: importing the Communiqué’s familiar 25% trailing stop into every microcap trade. The service’s short trading horizon also differs from a seven-year winner highlighted in an advertisement.

## 3. A complete practical workflow

The following is **my implementation and due-diligence framework**, built around the published concepts. Additional safeguards and calculations are analytical suggestions, not claims about undisclosed proprietary rules.

### Step 1 — Identify which version you are implementing

Write down the capitalization ceiling, financial definitions, signal date, entry rule, and exit rule. Decide whether the goal is a short trade or a longer business investment. Avoid changing the rules after seeing which stocks succeeded.

### Step 2 — Build a verifiable company universe

Start with current reporting companies and identify their exchange, share classes, fully diluted share count, and market capitalization. Calculate market value from price multiplied by shares outstanding. A $2 stock can be more expensive as a business than a $50 stock.

Record trading volume in dollars, bid–ask spread, and how much of daily turnover your intended order represents. Being able to buy a position does not mean you can exit it at the quoted price.

### Step 3 — Read the actual filings

Use the latest annual and quarterly reports, including footnotes. Identify what the company sells, who buys it, competitors, customer concentration, debt maturities, warrants, convertible securities, and any going-concern qualification.

Reject a thesis that depends only on a promotional description of the addressable market. Explain why customers will choose this business and what observable evidence would disprove that claim.

### Step 4 — Verify three quarters of growth

Calculate both year-over-year and sequential revenue growth. The public wording “three quarters of sales growth” does not fully specify the comparison basis; year-over-year comparisons help address seasonality.

Separate organic expansion from acquisitions, currency changes, price increases, and unusually weak comparison periods. Ask whether receivables and inventory are rising faster than revenue. Growing accounting sales without cash collection can be a warning.

### Step 5 — Test earnings improvement and financial survival

Compare GAAP diluted EPS with adjusted EPS and reconcile exclusions. A loss narrowing from $1.00 to $0.30 per share is improvement, but the company remains unprofitable. Percentage-growth language around negative or near-zero earnings can be misleading.

Calculate operating cash flow, capital spending, and free cash flow. For a cash-burning company, approximate runway as available cash divided by recurring quarterly cash burn, then assess restrictions on that cash and financing obligations. This is a rough estimate, not a forecast.

### Step 6 — Establish valuation independently

If following the original screen, calculate book value attributable to common shareholders per share. Also inspect tangible book value: goodwill and other intangible assets may offer limited protection in distress.

Compare enterprise value with realistic sales, operating earnings, and cash flow. Below-book stocks can remain cheap because their assets are deteriorating. Asset-light winners may never trade below book, so the original rule can exclude strong growth businesses.

### Step 7 — Inspect insider transactions, not just headlines

Read Form 4 transaction codes and footnotes. Code **P** identifies a purchase on an exchange or from another person; grants and option exercises are different transactions. Establish whether the reported activity represents discretionary purchases with personal capital. [SEC insider-transaction bulletin](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-69)

Assess purchase size relative to compensation and existing holdings, whether several executives participate, and whether shares were bought in an offering. Insider buying supports a thesis; it does not guarantee a correct forecast.

### Step 8 — Seek price confirmation without chasing

For the later reported screen, test the specified momentum condition using a consistent data series. An RSI just above 40 is a modest condition, not proof of a durable uptrend or a statistically validated edge.

Distinguish durable interest from a one-day promotional surge. Set an entry valuation or price limit before an announcement draws a crowd. If the stock has already moved sharply, recalculate the upside rather than treating the old recommendation price as available.

### Step 9 — Size the position around loss and liquidity

A useful calculation is:

`position value = intended dollar loss / assumed percentage decline to exit`

For example, a hypothetical $250 loss budget and 25% assumed decline imply a $1,000 position. The 25% here is an illustration, **not Microcap Trader’s universal rule**. A gap, trading suspension, or total failure can produce a larger loss. Limit the aggregate exposure to correlated, financing-dependent companies.

### Step 10 — Execute with realistic costs

Account for spreads, slippage, subscription fees, and taxes. A limit order sets an acceptable price but may remain unfilled. A stop-market order can execute far below its trigger; a stop-limit order can fail to execute altogether. [FINRA on stop orders](https://www.finra.org/investors/insights/stop-orders-factors-consider-during-volatile-markets)

Treat options as a separate risk decision: expiration, time decay, and wider spreads can turn a correct business thesis into a losing trade. Stock return examples do not establish option returns.

### Step 11 — Manage gains and adverse developments

Specify how stops rise, whether the trigger uses an intraday price or a closing price, and when execution occurs. Follow the actual alert’s instructions rather than assuming all services use the same mechanics.

Illustration of taking half off: 100 shares bought at $10 cost $1,000. At $20, selling 50 returns $1,000 before tax and costs, while 50 shares remain worth $1,000. The remaining shares still expose $1,000 of current wealth to loss; calling them “house money” does not make them risk-free. Taking half off also reduces participation in subsequent gains.

### Step 12 — Review results and change the thesis when evidence changes

Track revenue, profitability, cash runway, dilution, insider activity, entry valuation, and exit discipline. Log all decisions—including unsuccessful trades and unfilled orders. Compare the whole portfolio with an appropriate small/microcap benchmark and a broad index, including periods spent in cash.

## 4. What are his next investment choices?

**His unreleased next trade cannot be established from public research.** I did not obtain a current, complete Microcap Trader portfolio or subscriber alerts. The strongest available evidence separates dated, explicitly named recommendations from older teaser identifications.

### Directly named ideas in public 2026 Oxford material

| Company / ticker | Dated evidence | What it establishes |
| --- | --- | --- |
| Bristol Myers Squibb — BMY | January 2026 Communiqué annual forecast | Explicit new buy recommendation centered on value, earnings prospects, and income; a broader newsletter idea. |
| Welltower — WELL | Same January issue | Favorable discussion of an existing holding originally added in July; not a newly identified microcap. |
| Clear Secure — YOU | Same January issue | Favorable discussion of its biometric identity business; not proof of a fresh Microcap Trader entry. |
| Karman Holdings — KRMN | April 2026 Communiqué | Explicit buy recommendation based on defense demand, weapons systems, and technical capabilities; broader newsletter. |
| Tweedy, Browne Insider + Value ETF — COPY | Same April issue | Favorable review of an existing ETF investment. |
| Corning — GLW | Same April issue | Continued favorable outlook; an existing broader portfolio idea. |

Sources: [January 2026 issue](https://oxfordclub.com/newsletter/position-your-portfolio-now-for-the-big-reversal-in-2026/) and [April 2026 issue](https://s3.amazonaws.com/media-cdn.oxfordclub.com/wp-content/uploads/2026/03/16170228/04-Apr26Comm-WEB.pdf). These are dated public examples found in this research, not a claim that they are his latest recommendations as of October.

### Older microcap campaign clues

Stock Gumshoe identified **Warby Parker (WRBY), STAAR Surgical (STAA), and Sabre (SABR)** in a November 2024 campaign, plus **Fortuna Mining (FSM)** as a bonus gold idea. Those identifications are historical and secondary; they do not establish current buy instructions or open positions. [Campaign analysis](https://www.stockgumshoe.com/reviews/oxford-microcap-trader/answers-alexander-greens-three-secret-microcaps-most-likely-to-10x-next-teased-in-microcap-millionaire-academy-ads/comment-page-1/)

A December 2025 public comment by Stock Gumshoe’s editor identified **Globalstar (GSAT)** as Green’s “Project Orion” subject. Treat that attribution as secondary. [Public identification](https://www.stockgumshoe.com/2025/12/microblog-alex-greens-project-orion-with-appl-touted-by-ian-king/comment-page-1/?amp=&noamp=mobile)

The Globalstar thesis subsequently changed materially: Amazon announced an acquisition agreement on April 14, 2026, with a 2027 expected closing. Consideration involves an election between $90 cash and 0.3210 Amazon shares, subject to a value cap, cash proration, operational adjustments, and closing conditions. Consequently, the relevant analysis includes deal completion and Amazon-share exposure, rather than assuming unlimited standalone upside. [Amazon’s transaction announcement](https://press.aboutamazon.com/2026/4/amazon-to-acquire-globalstar-and-expand-amazon-leo-satellite-network)

**Inference about his research direction:** public material suggests interest in undervalued companies with catalysts, operating growth, insider conviction, and sector demand. It does not support predicting his next ticker. A recycled promotion’s deadline is not reliable evidence of a new recommendation.

## 5. Return examples: what is demonstrated and what is advertised

### Publisher-selected winners

| Example | Published statement | How to interpret it |
| --- | --- | --- |
| Tandem Diabetes Care — TNDM | Oxford advertises more than 1,700% in a year after Green discussed it. | Selected historical winner; recommendation and execution dates are not sufficiently specified to independently reproduce subscriber returns. |
| Celsius Holdings — CELH | Oxford advertises approximately 3,000% over seven years after Green identified it. | Roughly 31X ending value if the stated percentage is a gain. It does not establish the trading service’s realized result. |
| Paysign — PAYS | A 2021 Oxford article describes approximately 3,000% growth in market capitalization from 2017 to 2019. | Market-cap growth is not automatically the same as per-share return. |

Sources: [Oxford’s 2025 campaign](https://oxfordclub.com/the-single-best-way-to-succeed-in-2025-alex/) and [2021 strategy article](https://oxfordclub.com/2021/06/the-smart-way-to-invest-in-todays-fastest-growing-stocks/).

### Independently checkable stock outcomes

Tandem’s 2025 annual report supplies a total-return series indexed to $100 at December 31, 2020. The calendar-year calculations below use consecutive year-end index values; they are **stock holding returns, not Green’s trade returns**.

| Period | Starting index | Ending index | Calculated total return |
| --- | ---: | ---: | ---: |
| 2021 | 100.00 | 157.32 | +57.32% |
| 2022 | 157.32 | 46.98 | −70.14% |
| 2023 | 46.98 | 30.92 | −34.18% |
| 2024 | 30.92 | 37.65 | +21.77% |
| 2025 | 37.65 | 22.97 | −38.99% |
| End-2020 to end-2025 | 100.00 | 22.97 | −77.03% |

Over those five years, the report’s Nasdaq Composite series rose from 100 to 180.33: +80.33%. This illustrates substantial company-specific risk even when a broad growth index advances. [Tandem 2025 annual report, Item 5](https://www.sec.gov/Archives/edgar/data/1438133/000143813326000010/tndm-20251231.htm)

Tandem’s 2018 filing records a first-quarter intraday low of $2.14 and a third-quarter high of $52.55—an approximately **2,356% low-to-later-high range**. This is deliberately labeled an extremum comparison, not an achievable calendar-year return. The same filing reports sales rising from $107.6 million in 2017 to $183.9 million in 2018, while the company remained loss-making. A business turnaround can produce enormous repricing before profitability. [Tandem 2018 annual report, Items 5 and 7](https://www.sec.gov/Archives/edgar/data/1438133/000156459019004469/tndm-10k_20181231.htm)

For a failure case, Stock Gumshoe associated **Amyris (former ticker AMRS)** with an older Green teaser. That attribution is secondary. The issuer’s own May 2024 filing establishes that the old common shares were canceled and holders received no property: an old shareholder holding through cancellation lost the entire remaining equity investment. This does **not** establish the loss realized by subscribers who may have exited earlier. [Historical teaser discussion](https://www.stockgumshoe.com/reviews/oxford-microcap-trader/answers-alexander-greens-three-secret-microcaps-most-likely-to-10x-next-teased-in-microcap-millionaire-academy-ads/comment-page-1/) · [Amyris cancellation filing](https://www.sec.gov/Archives/edgar/data/1365916/000119312524132953/d804267d8k.htm)

### What would prove strategy performance?

A 2025 Oxford promotion claims a 25-year backtest gaining 3,679%, versus 590% for the S&P 500. If interpreted as cumulative gains over exactly 25 years, these correspond to approximately 15.64% and 8.03% annualized. Those are calculations of the advertised figures, **not independently validated returns**. [Publisher campaign](https://oxfordclub.com/the-single-best-way-to-succeed-in-2025-alex/)

To evaluate the claim, obtain the full rule set, dated signals, every trade and loss, treatment of delistings, historical data available at each signal date, position sizes, cash exposure, dividends, trading costs, subscription costs, and benchmark methodology. Check out-of-sample performance and maximum drawdown. An arithmetic average of trade gains cannot substitute for compounded portfolio performance.

## 6. Which cycles offer the strongest opportunity?

**Analytical conclusion:** the most favorable combination is improving business results, inexpensive starting valuations, easier financing, and broadening investor participation. The following is a mechanism-based assessment, not a measured ranking of Green’s returns by economic regime. No complete trade database was available to perform that test.

| Cycle or phase | Likely effect on this approach | What to verify |
| --- | --- | --- |
| Early recovery after a recession or liquidity shock | Potentially strong: depressed expectations can reverse as financing and orders recover. | Cash survival, credit availability, and genuine revenue improvement. |
| Rate cuts with continued economic growth | Potentially favorable: financing pressure eases without an earnings collapse. | Long-term borrowing rates and credit spreads, not only the policy rate. |
| Emergency cuts during recession | Initially dangerous: cheaper policy money can coexist with falling sales and defaults. | Stabilizing demand and access to capital before extrapolating a recovery. |
| Product adoption and distribution expansion | Often the most important company cycle: higher sales, margin leverage, and recognition can coincide. | Repeat demand, competitive advantage, and growth per diluted share. |
| Late speculative bull market | Large upside possible, but valuation and crowding increase reversal risk. | Entry multiple, promotional activity, and a feasible exit. |
| Inflation and monetary tightening | Usually difficult for cash-burning, debt-dependent businesses. | Funding maturities, pricing power, and dilution requirements. |
| Commodity upswing | Can favor small producers if selling prices outrun costs; not automatically favorable to all microcaps. | Production, costs, country risk, and balance-sheet resilience. |
| Acquisition cycle | A buyer can crystallize value; afterward the position may become a merger-risk trade. | Deal terms, approvals, financing, and probability of completion. |

### Historical examples and limits

- **2009 recovery:** the NBER dates the economic trough to June 2009. It supplies a useful recovery setting for testing small-company strategies, but this report does not establish a Green trade record for that period. Economic troughs are determined retrospectively and differ from stock-market lows. [NBER chronology](https://www.nber.org/research/data/us-business-cycle-expansions-and-contractions)
- **Tandem in 2018:** the documented repricing alongside rapid sales growth illustrates a company turnaround during an expansion. It supports the importance of company execution; it does not show that a rate-cut cycle was necessary.
- **2020–2021 easing and recovery:** the Fed moved its target to 0–0.25% in March 2020, while the NBER dates the recession trough to April. The subsequent setting illustrates how liquidity recovery and product adoption can reinforce each other. Tandem’s +57.32% in 2021 is a verified individual example, not evidence that every microcap benefited. [Fed implementation note](https://www.federalreserve.gov/newsevents/pressreleases/monetary20200315a1.htm) · [NBER dates](https://www.nber.org/research/business-cycle-dating)
- **2022 tightening:** the Fed’s target reached 4.25–4.50% in December 2022. Tandem’s −70.14% year illustrates the danger of assuming yesterday’s winner will keep compounding. Coincidence with tightening does not establish that interest rates caused the entire loss. [December 2022 Fed statement](https://www.federalreserve.gov/newsevents/pressreleases/monetary20221214a.htm)
- **Globalstar’s 2026 deal:** acquisition terms supply a concrete catalyst, while changing the type of risk the shareholder owns.

Research on the size factor finds that controlling for business quality materially improves evidence for a size premium. That supports examining quality rather than buying smallness alone, but it does not validate Green’s particular screen, discretionary choices, or subscriber execution. [Asness and coauthors, “Size Matters, If You Control Your Junk”](https://www.aqr.com/Insights/Research/Working-Paper/Size-Matters-If-You-Control-Your-Junk)

### Relationship to long supercycles

The previously discussed 25–26-year market-cycle hypothesis is not a verified timing rule for this service. A long equity expansion can contain recession, tightening, dilution, and bankruptcy episodes. Benner-style dates, Kondratiev waves, and world-order or long-debt frameworks do not determine whether one issuer can finance its next year. Use any long-cycle thesis as context; test company fundamentals and exits independently.

## 7. Bullish, bumpy, and bearish scenarios

### Bullish: operating growth and recognition arrive together

Revenue growth persists, margins improve, insiders make meaningful purchases, and financing remains available. Price confirmation develops before excessive valuation. The investor participates through raised stops and selective profit-taking.

The best outcomes can come from a company moving from uncertain survival to credible scale. Tandem’s 2018 range illustrates the magnitude possible. It does not establish the odds of finding another such winner.

### Bumpy: the business improves but the stock repeatedly reverses

Sales rise, but profitability remains distant; credit stays expensive; small-company participation is uneven. Momentum signals reverse and stops trigger before a later recovery. Re-entry costs, spreads, and taxes reduce results.

This environment exposes the trade-off between a tight exit that reduces losses and a wider exit that tolerates volatility. The strategy needs executable rules and honest accounting for whipsaws.

### Bearish: growth cannot overcome financing stress

Orders slow, receivables build, cash dwindles, and refinancing requires punitive terms or new shares. An apparently cheap stock becomes cheaper. A gap or suspension bypasses the intended exit.

Amyris demonstrates that the operating company’s assets and products can survive restructuring while its old common equity is canceled. A strong story and an insider signal cannot eliminate capital-structure risk.

## 8. Pros and cons

| Strength | Corresponding limitation |
| --- | --- |
| Searches beyond crowded large-company ideas. | Sparse coverage makes verification harder; informational gaps can be harmful. |
| Requires evidence of business activity and growth. | Sales can grow while cash flow deteriorates or dilution offsets the benefit. |
| Combines valuation with a catalyst. | Low book multiples can indicate impaired assets; a low share price is not cheap valuation. |
| Uses insider behavior as corroboration. | Awards and exercises can be misread as purchases; insiders can be wrong. |
| Adds price discipline and raises exits as gains develop. | Signals can whipsaw; gaps and illiquidity weaken stop protection. |
| Partial profit-taking can reduce exposure after a major gain. | It also lowers subsequent participation and can create taxes. |
| Small businesses have room to grow or attract buyers. | Failure rates and financing dependence can overwhelm a few spectacular successes. |
| A research service may save screening time. | Fees create a return hurdle, and public promotions do not disclose a complete performance distribution. |

The SEC warns specifically about limited information, volatility, thin trading, and manipulation in microcaps. That is a category-level warning, not an allegation that this newsletter or the companies listed here engaged in misconduct. [SEC microcap risk bulletin](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/investor-2)

Subscription economics also matter. Hypothetically, a $2,000 annual research bill costs 20% of a $10,000 trading account, 4% of $50,000, or 2% of $100,000 before any trades. These are illustrative fees, not a verified current offer. A service must overcome that cost to add value for the individual investor.

## 9. Assessment

Green’s publicly described approach is understandable: look for overlooked growth, seek a favorable valuation and confirming signals, then manage price risk actively. Its strongest application requires credible cash generation or financing, careful entry prices, and liquidity-aware execution.

The evidence supports examining that process. It does **not** establish that the complete strategy reliably produces 10X returns, performs well in every cycle, or that publicly teased names remain current buys. Before relying on the service, obtain a complete live record and the actual dated trade instructions. The most useful lesson is the combination of business verification and exit discipline; the least reliable evidence is a selection of exceptional historical winners.

<!--
DOCUMENT_METADATA
title: Alexander Green’s microcap strategy: rules, investment ideas, returns, and cycles
document_id: alexander-green-microcap-strategy
author: OpenAI Codex (AI-assisted research and analysis)
version: 1.0.0
created: 2026-10-03
last_updated: 2026-10-03
research_as_of: 2026-10-03
version_history:
  - version: 1.0.0
    date: 2026-10-03
    changes: Initial public-source research; historical and later reported screens distinguished; official volatility-based exits documented; dated investment ideas, independently calculated stock outcomes, cycle analysis, pros and cons, and evidence limitations included.
metadata_visibility: HTML comment; hidden in ordinary rendered Markdown, visible in source. Not confidential or encrypted.
original_prompt_verbatim:
Research Alexander Green Microcap investment strategy. Provide all the steps of the strategy understand and explain his strategy. See what his next investment choices are. Investigate and show the pros and cons on his strategy and give examples of the stocks returns and what particular cycles these choice make the most return. Create an MD file that can be downloaded. Create a hidden section that tracks the version and original prompt of this query.

|    |
| :- |
END_DOCUMENT_METADATA
-->





##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

The game of life is a game of boomerangs. <br/>
Our thoughts, deeds, and words return to us sooner or later with outstanding accuracy. <br/>
**- Florence Scovel Shinn** <br/>


##