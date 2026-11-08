# Six Valuation Methods: A Unified Guide for One Ticker and the Broader Market

**Research date:** November 7, 2026 · **Version:** 1.0  
**Market scope:** U.S. equities. The S&P 500 represents large U.S. listed companies; the Q benchmark covers U.S. domestic nonfinancial corporations. All dollar examples are fictional unless identified as historical data.

## 1. Purpose: what the six methods explain together

The purpose of valuation is to judge whether the price of a business is reasonable relative to its earning power, sales, assets, future cash generation, and distributions to owners. For one ticker, these methods help answer a combined question:

> What expectations am I paying for, what assumptions would justify that price, and how much room is there for disappointment?

P/E, P/S, and P/B describe the price attached to reported fundamentals. A discounted cash flow model estimates value from expected future cash generation. A dividend discount model values the cash expected to reach shareholders as dividends. Tobin’s Q compares market valuation with the cost of replacing assets. Model choice depends on the business and the information available. [Definition and model-selection reference: CFA Institute, *Equity Valuation: Concepts and Basic Tools*](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/equity-valuation-concepts-basic-tools).

### Reading the combined result

| Finding across the methods | What it may explain | What to investigate next |
|:---|:---|:---|
| High P/E and P/S, but a defensible DCF close to price | Investors expect substantial growth or strong margins | Whether growth survives competition, reinvestment needs, and higher discount rates |
| Low P/S but high P/E | Sales produce relatively little profit | Margins, debt costs, and whether profitability can improve |
| Low P/E and low P/B, with weak cash flow | Apparent cheapness may reflect business deterioration | Earnings quality, asset impairments, and refinancing needs |
| High P/B and Q, with strong cash generation | Accounting or replacement assets may omit economically valuable capabilities | Brands, software, research, customer relationships, and durability of returns |
| Price below conservative DCF and DDM estimates, with reasonable peer multiples | Several perspectives support possible undervaluation | Whether the forecasts share the same optimistic mistake |

These are analytical interpretations, not automatic trading signals. Agreement is more persuasive when the assumptions are sound and the methods suit the company. It is not six independent votes: all price multiples share the same price, and DDM is a form of DCF. Do not average raw ratios with dollar-valued model outputs.

**Valuation and market direction are separate measurements.** “Expensive” describes price relative to fundamentals; “bull market” describes a rising market. An expensive market can keep rising, and a falling market can remain expensive. Section 6 explains how to check the trend separately.

## 2. Prepare a consistent set of inputs

Use a dated price, the latest available annual and quarterly filings, and a clearly stated forecast date. Keep currency, share class, accounting basis, and reporting periods consistent. **TTM** means trailing twelve months. Separate reported earnings from adjusted earnings, and realized results from forecasts. A balance sheet is a snapshot; revenue, earnings, and cash flow cover a period. [Financial-statement and accounting definitions: SEC](https://www.sec.gov/about/reports-publications/beginners-guide-financial-statements).

For a real ticker, record:

- Closing share price and date; shares outstanding; diluted EPS and the period covered.
- TTM revenue, common shareholders’ equity, total liabilities, debt, and cash.
- Forecast operating results, taxes, capital spending, working capital, and financing assumptions.
- Expected dividends, required returns, long-run growth, and a defensible asset replacement estimate when available.

### One fictional company used throughout

“EXMP” is a teaching label, not an identified security. All amounts below refer to the same hypothetical company. Per-share values use a simplified, constant 100 million shares; actual diluted EPS uses weighted-average diluted shares, which may differ from period-end shares.

| Input | Assumed value |
|:---|---:|
| Current share price | $20.00 |
| Shares outstanding and assumed diluted share count | 100 million |
| Equity market capitalization | $2,000 million |
| TTM net income available to common shareholders | $100 million |
| TTM diluted EPS | $1.00 |
| TTM revenue / revenue per share | $1,000 million / $10.00 |
| Accounting total assets / total liabilities | $1,000 million / $500 million |
| Common book equity / book value per share | $500 million / $5.00 |
| Interest-bearing debt, included in total liabilities | $200 million |
| Excess cash, included in total assets | $50 million |
| Estimated replacement cost of total assets | $2,000 million |
| Next-year dividend per share | $0.80 |

Accounting asset values and replacement costs are different concepts; they need not match.

## 3. Definitions, formulas, examples, and limitations

### 3.1 Price-to-Earnings ratio: the price of profits

**Purpose and definition:** P/E shows how many dollars of share price investors pay for one dollar of annual earnings per share. Trailing P/E uses past earnings; forward P/E uses forecast earnings. [Definition: Fidelity, *P/E Ratio*](https://www.fidelity.com/learning-center/trading-investing/technical-analysis/technical-indicator-guide/pe-ratio).

```text
Trailing P/E = Current share price / TTM diluted EPS
Forward P/E  = Current share price / Forecast next-12-month diluted EPS
```

**EXMP:** $20 / $1 = **20.0×**. The earnings yield, its reciprocal, is $1 / $20 = **5.0%**. This is an accounting earnings yield, not a promised cash return.

If a suitable peer comparison supported 18× earnings, the indicated price would be 18 × $1 = **$18**. The 18× multiple is an illustrative assumption, not an established fair-value threshold.

**Best use:** Profitable companies with reasonably representative earnings. Compare growth, leverage, accounting quality, and the company’s own history as well as peers.

**Main limitation:** Earnings near zero make P/E unstable; losses make the usual positive-multiple interpretation unusable. A recession can raise P/E because earnings fall faster than prices. A cyclical business can look cheapest near peak profits. Trailing P/E, forward P/E, and ten-year inflation-adjusted CAPE are different measures; their benchmarks are not interchangeable. [Reported P/E formula: SEC](https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide); [CAPE definition: Multpl](https://www.multpl.com/shiller-pe/faq).

### 3.2 Price-to-Sales ratio: the price of revenue

**Purpose and definition:** P/S measures the equity market value assigned to each dollar of annual sales. It can remain calculable when earnings are negative. [Definition: Fidelity, *Company Valuation Ratios*](https://www.fidelity.com/learning-center/trading-investing/fundamental-analysis/company-valuation-ratios).

```text
P/S = Equity market capitalization / TTM revenue
    = Share price / TTM revenue per share
```

**EXMP:** $2,000 million / $1,000 million = **2.0×**. Using an illustrative comparable multiple of 1.8× would indicate equity value of $1,800 million, or **$18 per share**.

**Best use:** Comparing businesses with similar revenue models, margins, and capital needs, including companies whose profits are temporarily depressed.

**Main limitation:** Revenue does not tell you what remains for owners. Two companies with the same sales can have very different costs, debt, and reinvestment needs. P/S can also obscure leverage differences; enterprise-value-to-sales may provide a useful additional comparison.

For consistent aggregate inputs, this algebra connects P/S and P/E:

```text
P/S = P/E × Net profit margin
EXMP: 20 × ($100m / $1,000m) = 20 × 10% = 2.0×
```

That relationship explains why a higher-margin company may deserve a higher P/S. It does not establish the correct multiple.

### 3.3 Price-to-Book ratio: the price of accounting equity

**Purpose and definition:** P/B compares the market value of common equity with its accounting book value. Book value is distinct from replacement cost and liquidation proceeds. [P/B definition: Morningstar, *Valuation Ratios*](https://admainnew.morningstar.com/webhelp/glossary_definitions/quicktakes/STKStockValuation.htm).

```text
Common book equity = Equity attributable to common shareholders
                   = Assets − Liabilities, in the simple all-common-equity case
Book value per share = Common book equity / Common shares outstanding
P/B = Share price / Book value per share
    = Equity market capitalization / Common book equity
```

Remove preferred equity and noncontrolling interests where necessary to isolate common equity. [Balance-sheet definitions: SEC](https://www.sec.gov/about/reports-publications/beginners-guide-financial-statements).

**EXMP:** Book equity = $1,000m − $500m = $500m; book value per share = $500m / 100m = $5. P/B = $20 / $5 = **4.0×**. An illustrative comparable P/B of 3× implies **$15 per share**.

**Best use:** Businesses where recorded assets and liabilities are economically informative, often including financial institutions. Asset quality and sustainable returns on equity still matter.

**Main limitation:** Buybacks, write-downs, goodwill, and the accounting treatment of internally developed assets can distort comparisons. Negative common equity makes conventional P/B comparisons unhelpful. A P/B below 1× may reflect real losses in asset value; a high P/B is not proof of overvaluation.

### 3.4 Discounted Cash Flow: the present value of future cash generation

**Purpose and definition:** DCF estimates intrinsic value by discounting expected future cash flows for their timing and risk. Cash flows to the firm, before debt payments, are discounted at the weighted-average cost of capital, or **WACC**; equity cash flows use the cost of equity. [Definition and discount-rate matching: Aswath Damodaran, NYU Stern](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/lectures/val.html).

Here the model uses **free cash flow to the firm (FCFF)**:

```text
FCFF = EBIT × (1 − Tax rate)
       + Depreciation and amortization
       − Capital expenditures − Increase in operating working capital

Operating enterprise value = Σ[t=1 to N] FCFF_t / (1 + WACC)^t
                             + Terminal value_N / (1 + WACC)^N

Terminal value_N = FCFF_(N+1) / (WACC − g)
FCFF_(N+1) = FCFF_N × (1 + g)

Common equity value = Operating enterprise value + Excess cash
                      − Debt − Other senior/noncommon claims
Value per share = Common equity value / Diluted shares
```

**EBIT** means earnings before interest and taxes. **g** is sustainable perpetual cash-flow growth. This simplified bridge assumes no other nonoperating assets or claims. Use consistent treatment of leases and other financing claims. The perpetual-growth formula requires WACC > g. [FCFF definitions and equity bridge: CFA Institute, *Free Cash Flow Valuation*](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/free-cash-flow-valuation); [terminal-value method: Damodaran](https://pages.stern.nyu.edu/adamodar/New_Home_Page/littlebook/terminalvalue.htm).

**EXMP assumptions:** Year-end FCFF of $100m, $110m, and $120m; WACC 10%; perpetual growth after year 3 of 3%; debt $200m; excess cash $50m; 100m diluted shares; no other claims.

| Component | Calculation | Value |
|:---|:---|---:|
| Year 1 present value | $100m / 1.10 | $90.91m |
| Year 2 present value | $110m / 1.10² | $90.91m |
| Year 3 present value | $120m / 1.10³ | $90.16m |
| Explicit three-year cash-flow value | Sum of the three rows | **$271.98m** |
| Terminal value at end of year 3 | $120m × 1.03 / (0.10 − 0.03) | $1,765.71m |
| Present value of terminal value | $1,765.71m / 1.10³ | $1,326.61m |
| Operating enterprise value | $271.98m + $1,326.61m | **$1,598.58m** |
| Common equity value | $1,598.58m + $50m − $200m | **$1,448.58m** |
| Value per diluted share | $1,448.58m / 100m | **$14.49** |

The original guide’s approximately $272m calculation was correct for the first three cash flows. It was incomplete as a continuing-business valuation because it omitted subsequent cash flows and the equity bridge.

**Best use:** Businesses with cash flows that can be modeled with reasonable confidence. **Main limitation:** Terminal assumptions dominate this example: about 83% of operating enterprise value comes from the terminal period. Growth must be supported by reinvestment; test multiple discount rates and business outcomes rather than treating $14.49 as a precise fact.

### 3.5 Dividend Discount Model: the present value of dividends

**Purpose and definition:** DDM estimates equity value from expected future dividends. The constant-growth, or Gordon growth, version assumes dividends grow at the same sustainable rate indefinitely. [Definition and assumptions: CFA Institute, *Discounted Dividend Valuation*](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/discounted-dividend-valuation).

```text
Value per share = D1 / (ke − g), with ke > g
D1 = Expected dividend per share over the next year
ke = Required equity return
g  = Sustainable perpetual dividend growth
If D0 is the dividend just paid: D1 = D0 × (1 + g)
```

**EXMP:** With next-year dividend $0.80, required return 8%, and growth 3%:

```text
Value = $0.80 / (0.08 − 0.03) = $16.00 per share
```

The original $2 dividend example equals $40 only if $2 is the **next-year** dividend. If it is the just-paid dividend, the value is $2 × 1.03 / 0.05 = **$41.20**.

**Best use:** Established dividend payers whose distributions have a reasonably stable relationship to earning power. **Main limitation:** It is less informative when dividends are absent, irregular, or far below distributable cash. Buybacks distribute value too, but this simple dividend-only model does not explicitly include them. Use a multistage dividend model or an appropriate cash-flow model when constant growth is implausible. [Dividends, equity cash flows, and model alternatives: Fidelity](https://www.fidelity.com/learning-center/trading-investing/fundamental-analysis/dividends-cash-flow-earnings-discount-models).

### 3.6 Tobin’s Q: market value relative to asset replacement cost

**Purpose and definition:** Conceptually, Q compares the financial-market value of assets with their current replacement cost. Q above 1 means market value exceeds that cost; Q below 1 means it is lower. [Definition: BEA, *Returns for Domestic Nonfinancial Business*, April 2025](https://apps.bea.gov/scb/issues/2025/04-april/0425-domestic-returns.htm).

```text
Conceptual Q = Market value of total assets / Replacement cost of total assets

Teaching approximation:
Q ≈ (Market value of equity + Market value of liabilities)
     / Replacement cost of total assets
```

**EXMP:** Assume total liabilities have market value equal to their $500m book value:

```text
Q ≈ ($2,000m + $500m) / $2,000m = 1.25×
```

**Best use:** Examining market valuation relative to productive capacity, especially in aggregate nonfinancial business analysis. **Main limitation:** Replacement cost is difficult to measure, particularly for intellectual property and organizational capabilities. The assumed market value of liabilities may also be wrong. Q is not P/B, and Q > 1 is not by itself evidence that stocks should fall.

The historical benchmark below uses **BEA Q3**, a specific aggregate proxy:

```text
BEA Q3 = (Market value of outstanding equity
          + Estimated market value of outstanding corporate bonds
          + Net liquid assets)
         / Net stock of produced assets at current cost
```

BEA defines net liquid assets for this calculation as financial assets less liabilities other than municipal securities, corporate bonds, and mortgages. Its bond market values are estimated. This construction differs from the teaching approximation above; compare a historical series only with the same definition. [Q3 construction and historical table E: BEA, May 2026](https://apps.bea.gov/scb/issues/2026/05-may/0526-domestic-returns.htm).

## 4. Historical market benchmarks: what 50 years can establish

### Scope and calculation rules

The target is **1976–2025**, the latest 50 complete calendar years before the research date. Partial 2026 observations are excluded. Each mean is the arithmetic mean of the published observations, equally weighted through time. Medians and the middle 50% show how much a few extreme observations can influence the mean. “Middle 50%” means the 25th to 75th percentiles, calculated by linear interpolation at position `(n − 1) × p` in sorted data.

These are time-series statistics of market ratios, not averages of individual companies’ ratios. Sampling frequency, definitions, and coverage differ across rows. A historical average is a reference point, not a timeless fair-value target.

### Results and coverage

| Method or related statistic | Universe and exact coverage | Observations | Mean | Median | Middle 50% | Status |
|:---|:---|---:|---:|---:|:---|:---|
| **Trailing P/E** | S&P 500; Jan 1976–Dec 2025, monthly observations | 600 | **20.87×** | **19.30×** | **14.62–24.05×** | Full target window; source-reported historical ratios [H1] |
| **P/S** | S&P 500 historical reconstruction; Jan 1976–Dec 2025, monthly observations | 600 | **1.32×** | **1.29×** | **0.68–1.80×** | Full target window, but earlier history is estimated and spliced [H2] |
| **P/B** | S&P 500; Dec 31, 1999–Dec 31, 2025, annual snapshots | 27 | **3.26×** | **2.92×** | **2.75–3.90×** | **27 observations, not a 50-year average** [H3] |
| **DCF** | No single standardized market DCF-value series used | — | **Not applicable** | — | — | A model output requires specified forecasts and discount rates |
| **DDM** | No single standardized market DDM-value series used | — | **Not applicable** | — | — | A model output requires specified dividend forecasts and required returns |
| **Tobin’s Q: BEA Q3 proxy** | Domestic U.S. nonfinancial corporations; 1975–2024, annual observations | 50 | **1.04×** | **0.96×** | **0.66–1.37×** | Latest 50 annual observations in this source; shifted one year from target [H4] |
| Dividend yield, a **DDM-related input** | S&P 500; Jan 1976–Dec 2025, monthly observations | 600 | **2.64%** | **2.08%** | **1.74–3.39%** | Full target window; **not a DDM valuation average** [H5] |

Historical data links:

- **[H1] [Multpl: monthly S&P 500 P/E table](https://www.multpl.com/s-p-500-pe-ratio/table/by-month).** The source’s full-history headline mean is not substituted for the selected-window calculation above.
- **[H2] [DQYDJ: S&P 500 P/S data and construction methodology](https://dqydj.com/sp-500-ps-ratio/).** The author reconstructs pre-2000 revenue from multiple series and proxies, including industrial-company data, then interpolates monthly revenue. This is not an unbroken official S&P 500 sales series. The published ratio column was used rather than recomputing from separately rounded prices and sales.
- **[H3] [Multpl: annual S&P 500 P/B table](https://www.multpl.com/s-p-500-price-to-book/table/by-year).** The accessible series starts December 1999. A consistent 1976–2025 public P/B dataset was not verified in this research. The table does not imply that earlier data do not exist elsewhere.
- **[H4] [BEA: May 2026 article, table E, Q3](https://apps.bea.gov/scb/issues/2026/05-may/0526-domestic-returns.htm).** The latest observation is 2024. This is broader nonfinancial corporate coverage, not the S&P 500 or the entire stock market.
- **[H5] [Multpl: monthly S&P 500 dividend-yield table](https://www.multpl.com/s-p-500-dividend-yield/table/by-month).** Uses the published yield observations; yield is dividends relative to price, not estimated intrinsic value.

**Additional P/S check:** The shorter [Multpl annual P/S series](https://www.multpl.com/s-p-500-price-to-sales/table/by-year) has 26 December 31 observations for 2000–2025: mean **1.86×**, median **1.72×**. Its different dates, coverage, and construction explain why it should not equal the reconstructed 50-year monthly result.

### Important limits on the requested averages

**P/B:** The shorter 3.26× mean cannot stand in for 50 years. Obtaining the full target would require an appropriately licensed historical index series or a documented reconstruction with historical constituents and consistent accounting treatment.

**DCF and DDM:** There is no assumption-free “average DCF” or “average DDM” comparable to a P/E ratio. Dollar values also change with index scale and share counts. A researcher could build historical price/model-value ratios, but would need a fixed methodology and forecasts available at each historical date. Using later realized results would introduce hindsight. Accordingly, no unsupported 50-year number is supplied for either model. The formulas in sections 3.4 and 3.5 explain why the missing inputs are essential.

**Q:** A 50-observation benchmark is supplied, but its 1975–2024 window and Q3 definition are explicit. It is not labeled a 1976–2025 average.

### How to interpret the historical distribution

For trailing market P/E, 14.62–24.05× was the middle half of the selected monthly sample. A 30× observation would be above that range, but it would not prove a bear market is approaching. The sample includes a **123.73×** P/E observation in May 2009, illustrating why distressed earnings can make the ratio extreme. [Historical observations: Multpl](https://www.multpl.com/s-p-500-pe-ratio/table/by-month).

“Historically high” and “overvalued” are different conclusions. Interest rates, expected growth, index sector weights, margins, and accounting changes can alter justified multiples. The reconstructed P/S history is particularly sensitive to changing industry composition. [Historical P/S methodology and limitations: DQYDJ](https://dqydj.com/sp-500-ps-ratio/).

For a single ticker, begin with appropriate industry peers and its own history. Use the broad market as context. A bank, a software company, and a commodity producer should not automatically receive the same multiple.

## 5. What the calculations look like in bull, normal, and bear scenarios

**These are illustrative scenarios, not historical regime averages or a diagnosis of today’s market.** “Bull” and “bear” below describe optimistic and pessimistic company assumptions associated with different market conditions. “Normal” means the base modeling case; it has no universal numerical market definition.

### A. Isolate the effect of changing share price

Hold EXMP’s EPS at $1, sales per share at $10, book value per share at $5, liability market value at $500m, and replacement assets at $2,000m. Hold its base DCF and DDM values fixed. Only the share price changes.

| Calculation | Bull-associated price: $30 | Normal/base price: $20 | Bear-associated price: $12 |
|:---|---:|---:|---:|
| P/E = Price / $1 EPS | **30×** | **20×** | **12×** |
| P/S = Price / $10 sales per share | **3.0×** | **2.0×** | **1.2×** |
| P/B = Price / $5 book value per share | **6.0×** | **4.0×** | **2.4×** |
| Base DCF value | **$14.49** | **$14.49** | **$14.49** |
| Price / unrounded base DCF value | **2.07×** | **1.38×** | **0.83×** |
| Base DDM value | **$16.00** | **$16.00** | **$16.00** |
| Price / base DDM value | **1.88×** | **1.25×** | **0.75×** |
| Q approximation = (Price × 100m shares + $500m) / $2,000m | **1.75×** | **1.25×** | **0.85×** |

This table shows multiple expansion and contraction. A lower price improves the valuation comparison only to the extent that fundamentals and expected cash generation hold up.

### B. Allow business prospects and required returns to change too

Keep debt at $200m, excess cash at $50m, and diluted shares at 100m. Assume all FCFF arrives at year-end and use the same three-year terminal-value method as section 3.4.

| DCF assumption or result | Bull scenario | Normal/base scenario | Bear scenario |
|:---|---:|---:|---:|
| FCFF: years 1 / 2 / 3 | $110m / $125m / $140m | $100m / $110m / $120m | $80m / $85m / $90m |
| WACC | 9% | 10% | 12% |
| Perpetual FCFF growth after year 3 | 3.5% | 3% | 2% |
| Operating enterprise value | $2,348.59m | $1,598.58m | $856.66m |
| **DCF value per share** | **$21.99** | **$14.49** | **$7.07** |
| Scenario share price | $30 | $20 | $12 |
| Upside/(downside) to DCF value: Value / Price − 1 | **−26.7%** | **−27.6%** | **−41.1%** |

For example, the bear DCF is:

```text
EV = 80/1.12 + 85/1.12² + 90/1.12³
     + [90 × 1.02 / (0.12 − 0.02)] / 1.12³
   = $856.66m
Value/share = (856.66 + 50 − 200) / 100 = $7.07
```

| DDM assumption or result | Bull scenario | Normal/base scenario | Bear scenario |
|:---|---:|---:|---:|
| Expected next-year dividend, D1 | $0.90 | $0.80 | $0.60 |
| Required equity return, ke | 7.5% | 8% | 10% |
| Perpetual dividend growth, g | 4% | 3% | 1% |
| **DDM value = D1 / (ke − g)** | **$25.71** | **$16.00** | **$6.67** |

The DDM and DCF assumptions are separate teaching models. A full company forecast should reconcile dividends, retained cash, financing, and reinvestment. These dividend paths are not automatically implied by the FCFF paths.

**Why this matters:** At a $12 share price, EXMP looks cheap against the unchanged base DCF of $14.49. Against the deteriorated bear-case DCF of $7.07, it looks expensive. Price declines do not guarantee bargains.

P/E can also move against the apparent trend: if price falls from $20 to $12 but EPS falls from $1 to $0.40, P/E rises from **20× to 30×**. Recalculate the denominator before interpreting the multiple.

## 6. How to check whether the market is bull, normal, or bear

### Step 1: measure the market’s price trend separately

Use daily closing levels for a broad index, such as the S&P 500, with dates and a consistent price-index series. A bear market commonly means a decline of at least 20% from a recent peak. A 20% rise from a low is a common bull-market convention, although bull-market definitions vary. [Definitions and their limitations: Fidelity, *Bear vs. Bull Market*](https://www.fidelity.com/learning-center/smart-money/bear-vs-bull-market).

```text
Drawdown from tracked peak = Current index close / Tracked peak close − 1
Rebound from tracked trough = Current index close / Tracked trough close − 1
```

| Illustrative index move | Calculation | Trend interpretation |
|:---|:---|:---|
| Peak 5,000; close 3,900 | 3,900 / 5,000 − 1 = **−22%** | Bear threshold crossed |
| Subsequent low 3,900; close 4,700 | 4,700 / 3,900 − 1 = **+20.5%** | Bull threshold crossed under the rebound convention |
| Recent peak 5,000; close 4,850 | 4,850 / 5,000 − 1 = **−3%** | This drawdown alone does not establish a regime |

A rebound to 4,700 can meet the bull convention while still being below the old 5,000 high. A market label describes a path, not whether the index has recovered every earlier loss.

For a repeatable check, initialize the analysis at a documented prior bull/bear turning point. During a bull phase, update the highest closing level and switch to bear when the close falls at least 20% below it. During a bear phase, update the lowest closing level and switch to bull when the close rises at least 20% above it. Use prices known at that date rather than choosing future peaks and troughs retrospectively. This is an explicit operating convention, not a universal official classification.

### Step 2: use corroborating trend evidence

As an additional check, calculate the average of the last 200 trading-day closes. Compare the current close with that average and compare today’s average with its value 20 trading days earlier. Price above a rising average supports an uptrend; price below a falling average supports a downtrend. Mixed readings can be described as transitional or sideways. These are descriptive checks, not guaranteed prediction rules.

```text
200-day moving average = Sum of last 200 daily closes / 200
20-day change in that average = MA200_today − MA200_20_trading_days_ago
```

“Normal” is not a third universally recognized regime with a fixed valuation range. For this guide, use **base case** for moderate financial assumptions and **sideways/transition** for an inconclusive price trend. A market can also be correcting within an ongoing bull phase.

### Step 3: put valuation beside the trend

| Observed trend | Relatively low valuation | Relatively high valuation |
|:---|:---|:---|
| Bull/uptrend | Recovery may be preceding improved fundamentals | Optimism may be pricing in demanding outcomes |
| Sideways/transition | Price may be waiting for business improvement | Fundamentals may be catching up with price |
| Bear/downtrend | Potential opportunity, subject to deterioration checks | Falling prices may still leave demanding expectations |

**How to check each valuation measure:**

| Method | Required cross-check before interpreting the apparent signal |
|:---|:---|
| P/E | Are earnings depressed, temporarily elevated, negative, or forecast rather than reported? Compare like definitions. |
| P/S | Are margins, leverage, and revenue quality comparable? Are sales shrinking? |
| P/B | Is book equity positive and economically credible? Could impairments reduce it? |
| DCF | Does price remain attractive when margins, growth, reinvestment, and discount rates are stressed? |
| DDM | Can the dividend be funded through a downturn? Is perpetual growth plausible? |
| Q | Are replacement costs and the numerator definition consistent with the benchmark? |

No one of these six methods confirms bull or bear status. A single ticker can also move differently from its market. Report both observations, for example: “The index meets the bull convention; this company trades above its base-case estimated value.”

## 7. Bring the results back to one ticker

For EXMP at $20, the calculations produce:

| Method | Result | What it says in this example |
|:---|---:|:---|
| P/E | 20× | Price is 20 times current annual EPS |
| P/S | 2× | Price is twice annual revenue per share |
| P/B | 4× | Equity market value is four times common accounting equity |
| DCF | $14.49/share | Price exceeds value under the base cash-flow assumptions |
| DDM | $16.00/share | Price exceeds value under the separate dividend assumptions |
| Q approximation | 1.25× | Estimated asset market value exceeds assumed replacement cost |

The illustrative comparable multiples gave $18 from P/E, $18 from P/S, and $15 from P/B. Alongside DCF and DDM, they form an illustrative **base-case range of roughly $14.49–$18**, before deciding which models deserve weight. These peer multiples were assumptions, not independently researched evidence about EXMP.

The useful conclusion is therefore conditional: **a $20 price requires stronger fundamentals, lower required returns, or higher justified multiples than these base assumptions provide.** Q offers asset context rather than a directly comparable share-price estimate.

For a real analysis, finish with a short statement containing the ticker, price date, financial periods, suitable models, value range, most influential assumptions, and the separately measured market trend. Mark inapplicable methods as such instead of forcing all six into the conclusion. Preserve the data and forecasts used so later changes can be explained.

## 8. Reproduction and data audit

Statistics in this guide were calculated from the public table values retrieved on November 7, 2026. Historical sources can revise their data; the displayed precision describes the calculation, not the accuracy of the underlying estimates.

The reproducible selection rules are:

1. Download the five historical sources H1–H5 and the additional Multpl annual P/S table.
2. For monthly P/E and dividend yield, retain dates in calendar years 1976–2025. Confirm exactly 600 observations per series, one per calendar month; exclude all 2026 points and current-date estimates outside that window.
3. For DQYDJ P/S, use rows whose month is January 1976 through December 2025 and the published **Price/Sales** column. Confirm 600 observations. Preserve its reconstruction qualification.
4. For P/B, retain the 27 December 31 rows from 1999 through 2025. The source flags its 2025 value as an estimate; keep that qualification. For the additional P/S check, retain 26 December 31 rows from 2000 through 2025; its 2025 value is also source-flagged as estimated.
5. For BEA Q3, use the Q3 column in table E for 1975–2024, exactly 50 annual observations. Q3 is the **third Q definition**, not the third calendar quarter.
6. Calculate means and medians using all retained values without trimming outliers. Calculate quartiles with the inclusive linear interpolation rule below. Round final displays to two decimal places; calculate scenario percentages from unrounded model values.

```python
from statistics import mean, median, quantiles

def summarize(values):
    q1, _, q3 = quantiles(values, n=4, method="inclusive")
    return {
        "n": len(values),
        "mean": mean(values),
        "median": median(values),
        "p25": q1,
        "p75": q3,
    }

def fcff_value_per_share(cash_flows, wacc, g,
                         debt=200, excess_cash=50, shares=100):
    # Dollar quantities in millions; shares in millions.
    assert wacc > g
    n = len(cash_flows)
    explicit_pv = sum(cf / (1 + wacc)**t
                      for t, cf in enumerate(cash_flows, 1))
    terminal_value = cash_flows[-1] * (1 + g) / (wacc - g)
    enterprise_value = explicit_pv + terminal_value / (1 + wacc)**n
    return (enterprise_value + excess_cash - debt) / shares
```

<!--
DOCUMENT RECREATION METADATA — hidden in rendered Markdown; visible in source.
Version: 1.0
Document date: 2026-11-07
Date timezone: America/Chicago
Research cutoff: 2026-11-07
Filename: six-valuation-methods-guide.md

ORIGINAL USER REQUEST, VERBATIM:
Improve this document and create a new MD document to download. Before giving the individual formulas define the purpose and what information the explains when you take all the calculations combined as a whole for one ticker. Define each calculation and give examples. Give the statistics for the average values for each calculation for the last 50 years for each at the market level. Access the internet for all the data needed and provide links to the reference values and all definitions. Show me the how each calculation would look under a bull, normal or bear market and how it can be checked as what to the type of market it is. Create a hidden section with  the version, date, and the complete prompt necessary to recreated this document.

COMPLETE SELF-CONTAINED RECREATION PROMPT:
Create an improved, downloadable English Markdown document titled "Six Valuation Methods: A Unified Guide for One Ticker and the Broader Market". Use version 1.0, date November 7, 2026, America/Chicago, and research cutoff November 7, 2026 for an archival recreation. If creating an updated edition, change version and date explicitly, refresh the evidence, and explain any changes to coverage. Write for an investor who needs clear definitions and numerical examples. Browse the internet and link directly to definitions, input data, and historical reference tables. Distinguish observed historical statistics, reconstructed series, and hypothetical examples. Do not fabricate missing data or claim full task coverage where a metric is not comparable or a series is shorter.

The original source guide covered six methods: P/E = share price / EPS; P/S = market cap / revenue; P/B = share price / book value per share, with book value = assets minus liabilities; DCF = sum of discounted future cash flows; constant-growth DDM = dividend / (required return minus growth); and Tobin's Q = market value of assets / replacement cost. Its examples were Apple price $220 and EPS $7.20 (30.6x), Microsoft price $500 and EPS $13.50 (37.0x), Apple market cap $3.3T and sales $400B (8.25x), Microsoft market cap $3.8T and sales $260B (14.6x), Apple book value per share $4.50 (48.9x), Microsoft book value per share $40 (12.5x), DCF cash flows $100M/$110M/$120M discounted at 10% (about $272M), DDM dividend $2 with required return 8% and growth 3% ($40), and Q assets valued at $150B versus replacement cost $100B (1.5x). These original company inputs were undated examples, not verified contemporaneous financial data. Replace them with a coherent fictional company rather than presenting them as current real-company facts. Correct the DCF omission of terminal value and enterprise-to-equity conversion. Specify whether DDM uses the next-year or just-paid dividend.

Begin with the combined purpose before any individual formulas: what the six methods together reveal about expectations, business economics, price, and sensitivity for one ticker. Explain that the signals overlap and must not be mechanically averaged. Separate valuation from bull/bear price trends. Add a practical input checklist and define TTM, EPS, book equity, FCFF, WACC, perpetual growth, required equity return, and replacement cost. For every method include its purpose, a sourced definition, all variables, formula, a worked example, suitable uses, and limitations.

Use the fictional teaching label EXMP, not an identified real security: price $20; constant 100m shares; market cap $2,000m; common net income $100m; EPS $1; sales $1,000m and sales/share $10; accounting assets $1,000m; liabilities $500m; all-common equity $500m and book/share $5; debt $200m included in liabilities; excess cash $50m included in assets; replacement total assets $2,000m; next-year dividend $0.80. Simplify liabilities' market value to $500m for the teaching Q. Thus P/E 20x, P/S 2x, P/B 4x, and teaching Q (2,000+500)/2,000 = 1.25x. Explain that actual diluted EPS uses weighted-average diluted shares. Use purely illustrative peer multiples 18x P/E, 1.8x P/S, and 3x P/B, producing $18/$18/$15; do not label these empirical fair-value thresholds.

For base FCFF DCF, use end-year cash flows in millions [100,110,120], WACC 10%, perpetual growth 3% after year 3, debt 200, excess cash 50, shares 100m, and no other claims. Include explicit cash-flow PV 271.9759579m, terminal value at t3 1,765.7142857m, terminal PV 1,326.6072770m, enterprise value 1,598.5832349m, common equity 1,448.5832349m, and value/share 14.48583235. State that terminal PV is about 83% of EV. Match FCFF with WACC and equity cash flow with cost of equity; require discount rate above terminal growth. Explain FCFF from EBIT after tax plus D&A less capex and working-capital investment. Use DDM $0.80/(8%-3%)=$16. Clarify original $2 next-year dividend gives $40; $2 just-paid dividend gives $41.20.

For historical market statistics target January 1976 through December 2025, the 50 complete calendar years before the archival date. Download public tables, select exact rows, calculate arithmetic means and medians, and inclusive linearly interpolated 25th and 75th percentiles. Use these URLs:
H1 https://www.multpl.com/s-p-500-pe-ratio/table/by-month
H2 https://dqydj.com/sp-500-ps-ratio/
H3 https://www.multpl.com/s-p-500-price-to-book/table/by-year
H4 https://apps.bea.gov/scb/issues/2026/05-may/0526-domestic-returns.htm
H5 https://www.multpl.com/s-p-500-dividend-yield/table/by-month
Additional check https://www.multpl.com/s-p-500-price-to-sales/table/by-year
Use published ratio/yield columns rather than recomputing from separately rounded inputs. Retain 600 monthly observations each for P/E, reconstructed P/S, and dividend yield; retain 27 annual Dec31 P/B observations 1999-2025; retain 50 annual Q3 observations 1975-2024 from BEA table E; retain 26 annual Dec31 P/S observations 2000-2025 for the additional check. Explicitly preserve the source estimate flags on 2025 P/B and annual P/S, the pre-2000 reconstruction and splicing of DQYDJ sales history, the shorter P/B history, and Q3's different population and window. Explain Q3 means the third Q definition, not third quarter. Do not call any all-history website headline mean a 50-year mean. Do not invent standardized DCF/DDM market averages; explain what a point-in-time historical model valuation study would require. Dividend yield is a DDM-related input, not a DDM average.

Archival calculation checks, in the order n/mean/median/p25/p75:
P/E: 600 / 20.8706333333 / 19.3 / 14.6225 / 24.0475.
P/S reconstruction: 600 / 1.3201666667 / 1.285 / 0.6775 / 1.8.
P/B annual: 27 / 3.2607407407 / 2.92 / 2.745 / 3.9.
BEA Q3 annual: 50 / 1.0378 / 0.955 / 0.655 / 1.3675.
Dividend yield in percentage points: 600 / 2.6352666667 / 2.08 / 1.74 / 3.39.
Additional annual P/S check: 26 / 1.8603846154 / 1.715 / 1.43 / 2.185.
Source revisions can change these outputs; report differences rather than forcing refreshed data to match.

Explain BEA Q3 as (market equity + estimated market corporate bonds + net liquid assets) divided by current-cost net stock of produced assets. Describe the exact net-liquid-assets definition from the source. Do not equate this series with the fictional total-asset teaching Q, P/B, or an S&P 500 measure. For Q definitions also use https://apps.bea.gov/scb/issues/2025/04-april/0425-domestic-returns.htm.

Include two scenario analyses for every method. First hold fundamentals and base DCF/DDM constant and vary prices $30/$20/$12 for bull-associated/base/bear-associated examples; calculate P/E, P/S, P/B, price/DCF, price/DDM, and Q. Second change FCFF forecasts/WACC/terminal growth: bull [110,125,140],9%,3.5%; base [100,110,120],10%,3%; bear [80,85,90],12%,2%. Keep debt/cash/shares constant. DCF values/share should be about $21.99/$14.49/$7.07. DDM scenarios D1/ke/g are bull .90/.075/.04, base .80/.08/.03, bear .60/.10/.01, values $25.71/$16/$6.67. Explain the DDM and FCFF examples are distinct models and should be reconciled in a full forecast. Show that price falling 20 to 12 and EPS falling 1 to .4 raises P/E from 20 to 30. No scenario number is an empirical historical regime mean or a claim about the current market.

Explain how to check bull/bear price regimes independently using dated daily broad-index closes: drawdown from a tracked peak of at least 20% for bear; common rebound convention of at least 20% from tracked trough for bull; definitions vary. Use an explicit stateful convention initialized at a documented previous turning point, updating the bull peak or bear trough as appropriate. Explain that a rebound bull can remain below an old high. Use examples peak5000/close3900 = -22%, trough3900/close4700 = +20.5%, peak5000/close4850 = -3% inconclusive alone. Define a 200-trading-day moving average and its 20-trading-day change as corroboration, not prediction. Explain there is no universal 'normal' regime; base financial assumptions and sideways/transition price conditions are different concepts. Add a valuation-versus-trend matrix and a per-method cross-check table. Do not infer today's regime from valuation ratios.

Definitions and guidance sources to verify and cite near relevant content:
https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/equity-valuation-concepts-basic-tools
https://www.fidelity.com/learning-center/trading-investing/technical-analysis/technical-indicator-guide/pe-ratio
https://www.fidelity.com/learning-center/trading-investing/fundamental-analysis/company-valuation-ratios
https://admainnew.morningstar.com/webhelp/glossary_definitions/quicktakes/STKStockValuation.htm
https://www.sec.gov/about/reports-publications/beginners-guide-financial-statements
https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide
https://www.multpl.com/shiller-pe/faq
https://pages.stern.nyu.edu/~adamodar/New_Home_Page/lectures/val.html
https://pages.stern.nyu.edu/adamodar/New_Home_Page/littlebook/terminalvalue.htm
https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/free-cash-flow-valuation
https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/discounted-dividend-valuation
https://www.fidelity.com/learning-center/trading-investing/fundamental-analysis/dividends-cash-flow-earnings-discount-models
https://www.fidelity.com/learning-center/smart-money/bear-vs-bull-market

Finish with the conditional EXMP interpretation and an input/date/model checklist. Include visible reproducibility rules and short Python functions for inclusive quantiles and FCFF valuation. Verify the arithmetic, observation counts, dates, Markdown tables, and links. Keep a hidden HTML comment containing version, date, the verbatim original request above, and this complete self-contained recreation prompt. Save the deliverable as six-valuation-methods-guide.md and provide its download link.
END DOCUMENT RECREATION METADATA
-->



##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

It doesn't matter what we want.
Once we get it, we want something else. <br/>
**- Peter Baelish** <br/>

##

The ones who made it look easy did the hard part in private. <br/>
**- Anonymous** <br/>

##

The magic in our childhood wasn't because you were a child
, it was because you were living in the present. <br/>
**- Unknown** <br/>

##

It always seems impossible until it's done. <br/>
**- Nelson Mandela** <br/>

##

The disciplined man seems lucky because the weak
only arrive in time to witness the reward,
never the sacrifice. <br/>
**- Epictetus** <br/>

##
