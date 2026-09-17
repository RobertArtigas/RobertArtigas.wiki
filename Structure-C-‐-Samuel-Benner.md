

# Samuel Benner's Structural Market Cycle

## Definitions, historical examples, statistical transition framework, and comparison with Ray Dalio and Sir John Bagot Glubb

> **Name clarification:** The market model commonly requested as the “Brenner cycle” is properly called the **Benner cycle**, after Ohio farmer and author **Samuel Benner**. Robert Brenner is a different scholar whose work concerns capitalist development, profitability, overcapacity, and the post-1973 “long downturn.” A brief distinction appears near the end of this document.
>
> **Status of the model:** Benner's work is historically important as an early attempt to identify recurring commodity, business, and financial patterns. It is not a scientifically established calendar that reliably forecasts stock-market peaks or crashes. The statistical framework below modernizes and tests the idea; it is not part of Benner's original method.

---

## Contents

1. [Executive summary](#executive-summary)
2. [Origin and historical setting](#origin-and-historical-setting)
3. [What Benner actually proposed](#what-benner-actually-proposed)
4. [Cycle A: Panic Years](#cycle-a-panic-years)
5. [Cycle B: Good Times and High Prices](#cycle-b-good-times-and-high-prices)
6. [Cycle C: Hard Times and Low Prices](#cycle-c-hard-times-and-low-prices)
7. [Benner's underlying commodity cycles](#benners-underlying-commodity-cycles)
8. [A modern five-stage Benner structure](#a-modern-five-stage-benner-structure)
9. [How transitions occur](#how-transitions-occur)
10. [Statistical implementation framework](#statistical-implementation-framework)
11. [Worked historical examples](#worked-historical-examples)
12. [Comparison with Dalio and Glubb](#comparison-with-dalio-and-glubb)
13. [Robert Brenner: a separate structural theory](#robert-brenner-a-separate-structural-theory)
14. [Limitations and responsible use](#limitations-and-responsible-use)
15. [References and data sources](#references-and-data-sources)

---

## Executive summary

Samuel Benner published *Benner's Prophecies of Future Ups and Downs in Prices* in the 1870s after studying historical prices for pig iron, hogs, corn, cotton, and provisions, along with U.S. financial panics. He believed economic fluctuations contained recurring intervals that could help farmers, manufacturers, and merchants decide when to accumulate or sell goods and property.

The simplified chart now circulated online divides the pattern into three labels:

- **A — Panic Years:** financial distress, failures, forced liquidation, and abrupt loss of confidence.
- **B — Good Times / High Prices:** prosperity, high commodity and asset prices, optimism, and a favorable environment for selling or reducing exposure.
- **C — Hard Times / Low Prices:** depression, weak demand, low prices, and—according to Benner—a favorable environment for gradual accumulation by buyers able to wait.

Benner did not derive one clean, universal three-state clock. His book examined several partially independent rhythms:

- agricultural price patterns, including alternating five- and six-year movements associated with hogs and corn;
- pig-iron high-price intervals that he described with an 8–9–10-year sequence;
- pig-iron low-price intervals described with an 11–9–7-year sequence; and
- financial-panic intervals commonly summarized as 16–18–20 years, forming a 54-year repeating total.

Later publishers and internet graphics extended these sequences far beyond Benner's original forecast horizon. The familiar chart running to 2053 or 2059 should therefore be treated as a **later extrapolation**, not as evidence that Benner personally and immutably predicted every modern date.

For modern analysis, the strongest use of Benner's intuition is not to obey calendar years. It is to test whether the economy is moving through a recurring causal structure:

```text
Low prices and liquidation
        ↓
Balance-sheet repair and accumulation
        ↓
Recovery and expanding credit
        ↓
Prosperity, high prices, and overconfidence
        ↓
Tightening, declining profitability, or external shock
        ↓
Panic and forced liquidation
        ↓
Hard times and low prices
```

The statistical framework in this document uses growth, inflation, credit, profitability, valuation, financial stress, and market data to estimate the probability of each stage. It also requires genuine out-of-sample tests so that an attractive historical chart is not mistaken for a validated forecasting system.

---

## Origin and historical setting

### Samuel Benner

Samuel Benner was an Ohio farmer and businessman. The Panic of 1873 and problems affecting agricultural production reportedly contributed to severe personal financial losses. He responded by compiling historical commodity prices and panic dates in search of recurring patterns.

His book was entered for copyright in 1875, and a digitized 1876 edition is held by the Library of Congress. Its full title is *Benner's Prophecies of Future Ups and Downs in Prices: What Years to Make Money on Pig-Iron, Hogs, Corn, and Provisions*.

The title matters. Benner's primary subject was not a broad stock index of the kind investors use today. He focused on commodity and business prices important to a nineteenth-century agricultural and industrial economy.

### Economic conditions of Benner's era

Benner worked in a period characterized by:

- no modern Federal Reserve;
- recurrent banking panics;
- limited deposit protection;
- a monetary system tied in varying ways to specie;
- highly seasonal agricultural production;
- costly and slow transportation;
- inventories that could not be managed with modern logistics;
- rapid railroad and heavy-industrial expansion; and
- commodity prices that strongly influenced incomes and credit.

These conditions could generate pronounced cycles. A high hog price encouraged farmers to raise more hogs. Because production took time, supply arrived after prices had already changed. The later surplus depressed prices, causing farmers to cut production, which eventually created another shortage. This delayed supply response is a recognizable economic mechanism and is more credible than a fixed calendar by itself.

### Original book versus viral chart

Three different objects are often blended together:

1. **Benner's original historical observations and forecasts** in editions of his book.
2. **Later editions and derivative charts** that extended or reformatted his sequences.
3. **Modern internet graphics** that project A, B, and C dates to 2053 or 2059 and often describe them as stock-market instructions.

The Library of Congress version establishes what appeared in the historical book. Any later date should be traced to the edition or extrapolation that produced it before being attributed to Benner.

---

## What Benner actually proposed

### Recurrence rather than a modern causal model

Benner tabulated historical highs, lows, and panics, observed intervals between them, and projected those interval sequences forward. This is an early form of pattern extrapolation. It is not equivalent to a modern structural econometric model, which would specify variables, causal relationships, probability distributions, estimation methods, and uncertainty.

### Multiple nested rhythms

Benner's framework can be represented as three overlapping clocks:

```text
Agricultural supply clock
    ≈ alternating 5- and 6-year movements

Industrial price clock
    highs ≈ 8, 9, 10 years
    lows  ≈ 11, 9, 7 years

Financial panic clock
    ≈ 16, 18, 20 years
```

The intervals should be read as Benner's proposed pattern, not an accepted empirical law.

### Three popular labels

The later A–B–C presentation is useful as a summary, but the categories are not perfectly sequential:

- A Panic Years can interrupt or overlap a broader commodity movement.
- B high-price years refer to selling opportunities or price culmination.
- C low-price years refer to buying opportunities or price troughs.

A statistical implementation should therefore allow stages to overlap. For example, commodity prices may be high while equity-market stress has already begun, or a recession may end while unemployment remains elevated and asset prices are recovering.

---

## Cycle A: Panic Years

### Definition

A **Panic Year** is a period of abrupt financial distress in which confidence falls, credit becomes scarce, leveraged positions are liquidated, businesses or banks fail, and asset prices can decline quickly.

### Benner's proposed rhythm

The panic sequence is commonly summarized as intervals of approximately:

```text
16 years → 18 years → 20 years → repeat
```

Together the three intervals total 54 years. Benner constructed the sequence from the panic history known to him. The nineteenth-century events commonly associated with the calibration include 1819, 1837, 1857, and 1873.

These gaps are not perfectly mechanical:

- 1819 to 1837: 18 years
- 1837 to 1857: 20 years
- 1857 to 1873: 16 years

The apparent 18–20–16 arrangement can be rotated into 16–18–20 depending on the chosen starting point. That flexibility is one reason the sequence must be tested rather than accepted visually.

### Economic mechanism

A panic usually requires vulnerability plus a trigger.

**Vulnerabilities may include:**

- high leverage;
- maturity mismatch;
- weak lending standards;
- speculative asset prices;
- concentrated exposure to one industry or collateral type;
- declining profitability;
- fragile banks or shadow banks; and
- widespread belief that liquidity will always be available.

**Triggers may include:**

- monetary tightening;
- bank or broker failure;
- unexpected default;
- commodity-price shock;
- war or political crisis;
- fraud disclosure;
- collapse of a speculative project; or
- sudden loss of access to refinancing.

The trigger alone does not explain severity. A shock becomes systemic when it activates preexisting balance-sheet fragility.

### Observable signs

- sharp increase in credit spreads;
- sudden tightening of bank lending standards;
- falling market liquidity;
- large equity or commodity drawdowns;
- rising volatility;
- bank funding stress;
- defaults and forced asset sales;
- falling industrial production and employment; and
- emergency intervention by monetary or fiscal authorities.

### Historical example: Panic of 1819

The Panic of 1819 followed credit expansion, land speculation, international commodity changes, and monetary tightening. Bank failures, foreclosures, unemployment, and falling property values followed. It represents the leverage–tightening–liquidation pattern that Benner later classified as recurrent.

### Historical example: Panic of 1837

The Panic of 1837 involved land and commodity speculation, banking fragility, policy changes, international capital conditions, and a collapse in confidence. The downturn became prolonged. It illustrates how a financial panic can initiate or intensify Hard Times.

### Historical example: Panic of 1857

The failure of the Ohio Life Insurance and Trust Company, railroad and land speculation, declining commodity prices, and interconnected credit contributed to a rapid panic. Telegraphs and expanding financial linkages helped stress travel quickly.

### Historical example: Panic of 1873

Railroad overinvestment and financial fragility culminated in failures including Jay Cooke & Company. The crisis began a long period of weak prices and difficult economic conditions. This event directly shaped the environment in which Benner developed his work.

### Transition out of Panic

Panic ends when funding pressure and forced liquidation recede. That can occur through:

- lender-of-last-resort support;
- bank recapitalization;
- debt restructuring or default;
- fiscal intervention;
- decline in interest rates;
- inventory liquidation;
- restoration of confidence; and
- sufficiently low prices attracting buyers with liquidity.

Financial markets may stabilize before employment and output recover. Therefore, **Panic → Hard Times** and **Panic → Recovery** are both possible classifications depending on which variable is measured.

---

## Cycle B: Good Times and High Prices

### Definition

**Good Times** describe a phase of strong business activity, expanding credit, rising incomes, high commodity or asset prices, and widespread optimism. In the popular Benner chart, these are high-price years and a favorable time to sell stocks, goods, or property rather than chase prices upward.

### Important distinction

“Good Times” can refer to two different points:

1. a healthy expansion in which productivity, profits, income, and credit grow together; or
2. a late-stage high-price environment in which optimism and leverage have moved beyond sustainable cash flows.

The first is broadly constructive. The second is vulnerable. Benner's selling language is most relevant to the second.

### Economic mechanism

Recovery raises income and improves balance sheets. Stronger collateral supports lending, while increased credit supports spending and prices. Business profits encourage capacity expansion. As success continues, risk premiums decline and leverage rises.

The same feedback that strengthens recovery can eventually create excess:

```text
Rising income and prices
        ↓
Better collateral and confidence
        ↓
More borrowing and investment
        ↓
Greater supply, leverage, and valuation
        ↓
Lower future return and higher vulnerability
```

### Observable signs of healthy Good Times

- broad growth in output and employment;
- rising real household income;
- improving corporate profits;
- increased capital expenditure;
- moderate credit expansion;
- contained default rates;
- stable inflation; and
- productivity growth.

### Observable signs of late Good Times

- prices rising much faster than income or cash flow;
- unusually high valuation ratios;
- narrow credit spreads and weak covenants;
- rapid margin debt or speculative borrowing;
- strong issuance of low-quality debt;
- capacity expansion despite falling marginal returns;
- inventory accumulation;
- inflation pressure and monetary tightening; and
- popular belief that the cycle has been permanently abolished.

### Historical example: railroad expansion before 1873

Railroad construction, land development, and financial promotion created genuine productive infrastructure. They also attracted excessive capital and leverage. High expectations encouraged overbuilding, making the system vulnerable when financing tightened and anticipated revenues failed to materialize.

### Historical example: the late 1920s

Industrial innovation and productivity were real, but equity speculation, leverage, and optimistic extrapolation also grew. The 1929 crash demonstrates how Good Times can contain both legitimate progress and financial excess.

### Historical example: U.S. housing and credit, 2003–2007

Low rates, rising house prices, securitization, leverage, and confidence reinforced one another. The expansion initially supported construction and consumption, but lending quality deteriorated. By 2007, high prices and apparently favorable conditions concealed substantial fragility.

### Transition from Good Times

Good Times can transition in three ways:

1. **Soft moderation:** productivity and income catch up with prices; inflation cools without major defaults.
2. **Ordinary downturn:** tighter policy slows demand, inventories, hiring, and investment.
3. **Panic:** leverage and funding fragility transform tightening or a shock into forced liquidation.

The transition probability rises when valuation, leverage, and capacity are elevated while profits, credit growth, and market breadth are decelerating.

---

## Cycle C: Hard Times and Low Prices

### Definition

**Hard Times** describe weak demand, depressed profits, low commodity or asset prices, unemployment, excess capacity, restricted credit, and pessimism. Benner described low-price years as favorable for accumulating stocks, property, or goods and holding them until a future boom.

### Economic mechanism

After a boom, businesses discover that expected demand cannot absorb the capacity created. Prices and profits fall. Indebted firms cut investment and employment. Banks restrict lending after suffering losses. Households increase saving or reduce debt.

The contraction creates the conditions for eventual recovery:

- inventories are liquidated;
- inefficient capacity closes;
- debt is repaid, restructured, or defaulted;
- interest rates fall;
- valuations decline;
- stronger buyers acquire assets cheaply; and
- the surviving supply base becomes better aligned with demand.

### Observable signs

- output below trend;
- elevated unemployment;
- weak real investment;
- declining or depressed commodity prices;
- low capacity utilization;
- high defaults and nonperforming loans;
- wide credit spreads;
- pessimistic surveys;
- reduced leverage; and
- low valuations relative to normalized income or replacement cost.

### A critical caution about “buy low”

Low price is not the same as value. An asset can be permanently impaired, legally subordinate, technologically obsolete, diluted, or headed toward bankruptcy. Benner's general accumulation idea requires modern credit analysis, valuation, diversification, and attention to survival.

### Historical example: the depression following 1837

Bank failures, deflation, weak trade, and unemployment persisted after the initial panic. The episode shows that Hard Times can last much longer than the dramatic panic itself.

### Historical example: 1873 and the long price depression

The post-1873 period involved railroad failures, financial distress, falling prices, and difficult conditions across industries. Although output trends varied and historical measurement is disputed, the prolonged price weakness was central to Benner's experience.

### Historical example: 1930–1933

The Great Depression combined collapsing output, mass unemployment, bank failures, deflation, and debt distress. Asset prices became low, but purchasing during the decline required liquidity, diversification, and the ability to survive further losses.

### Transition from Hard Times to recovery

A durable transition usually requires several of the following:

- credit spreads stop widening;
- bank funding stabilizes;
- leading indicators improve;
- inventories fall relative to sales;
- real income stops contracting;
- new orders exceed inventories;
- monetary or fiscal policy becomes supportive;
- defaults peak;
- market breadth improves; and
- productivity-enhancing investment begins.

Markets frequently turn before official economic data. A statistical system should therefore estimate probabilities rather than wait for every lagging indicator to recover.

---

## Benner's underlying commodity cycles

## Cycle 1: The hog–corn production cycle

### Definition

This is an agricultural supply-response cycle. High livestock prices encourage breeding and production; supply arrives after a biological delay; increased supply depresses prices; producers then reduce herds, eventually creating scarcity and higher prices.

### Benner's interval

Benner associated hog and corn prices with an approximately eleven-year structure containing alternating five- and six-year movements.

### Mechanism

Corn is a major feed input for hog production. The relative price of hogs and feed affects production decisions. Because breeding, feeding, slaughter, and inventory adjustments take time, current supply reflects earlier price signals.

### Example

If hog prices rise relative to feed costs, producers expand. Months or years later, more animals reach market and prices weaken. Low profitability then causes herd reduction, which limits later supply and prepares another upswing.

### Modern relevance

Refrigeration, futures markets, global trade, improved breeding, contract production, data, and inventory management have changed the cycle. The mechanism of delayed supply response remains relevant, but the nineteenth-century period length should not be assumed stable.

## Cycle 2: Pig-iron high-price cycle

### Definition

This sequence attempts to date recurring peaks in pig-iron prices, a proxy for nineteenth-century industrial demand and heavy investment.

### Benner's interval

High-price intervals are commonly summarized as:

```text
8 years → 9 years → 10 years → repeat
```

The total is 27 years.

### Mechanism

Industrial expansion raises demand for iron. High prices encourage furnace construction and capacity growth. Because heavy industry has long construction lags, new supply can arrive after demand has slowed. Excess capacity then depresses prices and investment.

### Example

Railroad booms required iron for rails, locomotives, bridges, and equipment. Investment and iron demand reinforced one another. When railroad financing weakened, iron demand and prices could decline sharply.

## Cycle 3: Pig-iron low-price cycle

### Definition

This sequence attempts to date recurring troughs in industrial prices.

### Benner's interval

Low-price intervals are commonly summarized as:

```text
11 years → 9 years → 7 years → repeat
```

The total again equals 27 years, but the internal spacing contracts.

### Mechanism

Low industrial prices reflect weak demand, excessive capacity, or both. Capacity closure and reduced investment eventually limit supply, permitting demand recovery to lift utilization and prices.

### Statistical warning

A sequence whose intervals can change by one or two years can fit many noisy series. Proper validation must fix the rule in advance and penalize date flexibility.

## Cycle 4: The 54-year panic sequence

### Definition

This is the longer sequence of financial panics produced by three alternating intervals commonly represented as 16, 18, and 20 years.

### Possible interpretation

The sequence may be read as a rough generational or balance-sheet rhythm: memories of a crisis restrain behavior, then fade; leverage and financial innovation accumulate; a new generation of participants treats prior constraints as obsolete.

That interpretation is compatible with modern behavioral finance, but it was not statistically demonstrated by Benner.

---

## A modern five-stage Benner structure

The original A–B–C labels are useful but too coarse for transition analysis. The following five-stage structure preserves Benner's intuition while separating early and late expansion.

## Stage 1: Liquidation and Hard Times

**Definition:** Output, credit, profits, and confidence are weak; inventories and leverage are being reduced; prices are depressed.

**Dominant forces:** debt reduction, capacity closure, unemployment, weak demand, risk aversion.

**Statistical signature:** negative growth score, high but peaking stress, wide credit spreads, low valuation, weak inflation.

**Next-stage condition:** stress stops worsening and forward-looking growth measures turn upward.

## Stage 2: Accumulation and Early Recovery

**Definition:** Economic levels remain weak, but their direction improves. Liquid investors begin purchasing assets and businesses rebuild inventories cautiously.

**Dominant forces:** easier policy, repaired balance sheets, restocking, low comparison bases, improving liquidity.

**Statistical signature:** positive change in leading indicators, falling credit spreads, steepening yield curve, improved market breadth, employment still lagging.

**Next-stage condition:** recovery diffuses from financial indicators to income, employment, production, and investment.

## Stage 3: Good Times and Broad Expansion

**Definition:** Output, income, employment, profits, and credit rise together. Capacity utilization improves and defaults decline.

**Dominant forces:** reinforcing income–credit–spending loop, capital investment, productivity, confidence.

**Statistical signature:** positive growth diffusion, rising profits, moderate inflation, contained stress, reasonable leverage growth.

**Next-stage condition:** resource constraints, high valuation, slowing profit growth, and tighter policy emerge.

## Stage 4: High Prices and Late-Cycle Excess

**Definition:** Prices and leverage become elevated relative to income or cash flow. Growth may remain strong, but its quality deteriorates.

**Dominant forces:** extrapolation, speculative finance, overinvestment, capacity growth, tightening policy.

**Statistical signature:** valuation and leverage in high historical percentiles, flattening yield curve, restrictive real rates, falling market breadth, tighter lending standards.

**Next-stage condition:** refinancing stress, profit compression, collateral decline, or an external shock activates fragility.

## Stage 5: Panic and Credit Rupture

**Definition:** Liquidity demand jumps, credit spreads widen, forced selling begins, and economic expectations reset abruptly.

**Dominant forces:** margin calls, funding runs, default fears, cash hoarding, emergency policy.

**Statistical signature:** extreme stress percentile, rapid drawdown, volatility spike, sharp lending contraction, falling production.

**Next-stage condition:** intervention and liquidation stabilize funding; the system returns to Stage 1 or, after a short shock, directly toward Stage 2.

---

## How transitions occur

### Transition map

```text
Stage 1: Hard Times / Liquidation
   │  stress peaks; leading data improve
   ▼
Stage 2: Accumulation / Early Recovery
   │  improvement becomes broad and persistent
   ▼
Stage 3: Good Times / Expansion
   │  capacity tightens; leverage and valuation rise
   ▼
Stage 4: High Prices / Late Excess
   │  profits slow; policy tightens; shock hits fragility
   ▼
Stage 5: Panic / Credit Rupture
   │  forced liquidation and policy response
   └──────────────────────────────► Stage 1 or Stage 2
```

### Transition is probabilistic

The economy is not required to move one stage at a time. Examples:

- A pandemic can move Stage 3 directly to Stage 5.
- A credible rescue can move Stage 5 rapidly to Stage 2 while the real economy remains weak.
- A productivity boom can extend Stage 3 and prevent Stage 4 excess from becoming systemic.
- Inflation can keep nominal prices high even during real Hard Times.

### Levels versus direction

Transitions are identified more reliably when both are measured:

- **Level:** Is unemployment high or low? Are valuations expensive or cheap?
- **Direction:** Is unemployment rising or falling? Are valuations becoming more or less extreme?

Stage 2 often begins while economic levels still look terrible; what changes first is direction.

### Breadth, persistence, and confirmation

One data series should not determine a transition. Require:

- **breadth:** several independent domains agree;
- **persistence:** the signal lasts more than one release; and
- **confirmation:** both leading and coincident data move consistently, allowing for expected lags.

---

## Statistical implementation framework

## 1. Define the research question before examining results

Choose one of these questions:

1. Do Benner's fixed calendar dates predict financial panics better than chance?
2. Do returns or commodity-price changes differ between labeled A, B, and C years?
3. Can modern economic indicators identify Benner-like regimes in real time?
4. Do the proposed 5–6, 8–9–10, 11–9–7, or 16–18–20 periodicities appear in data?

Do not change the question after seeing which result looks favorable.

## 2. Select data representing the mechanism

The links in the following tables lead to the exact series when a stable public series exists. Rows that require construction identify the component sources and calculation. Downloaded data should be stored with the retrieval date, vintage, units, frequency, seasonal-adjustment status, and transformation history.

### Growth and real activity

| Variable | Example source/series | Purpose |
|---|---|---|
| Real GDP | [BEA via FRED `GDPC1`](https://fred.stlouisfed.org/series/GDPC1) | Quarterly aggregate output |
| Industrial production | [Federal Reserve via FRED `INDPRO`](https://fred.stlouisfed.org/series/INDPRO) | Monthly production cycle |
| Payroll employment | [BLS via FRED `PAYEMS`](https://fred.stlouisfed.org/series/PAYEMS) | Labor-market breadth |
| Unemployment | [BLS via FRED `UNRATE`](https://fred.stlouisfed.org/series/UNRATE) | Lagging labor stress |
| Real personal income less transfers | [BEA via FRED `W875RX1`](https://fred.stlouisfed.org/series/W875RX1) | NBER-style coincident activity |
| Capacity utilization | [Federal Reserve via FRED `TCU`](https://fred.stlouisfed.org/series/TCU) | Industrial slack or pressure |

### Inflation and commodity prices

| Variable | Example source/series | Purpose |
|---|---|---|
| Consumer prices | [BLS via FRED `CPIAUCSL`](https://fred.stlouisfed.org/series/CPIAUCSL) | General inflation |
| Producer prices | [BLS via FRED `PPIACO`](https://fred.stlouisfed.org/series/PPIACO) | Broad wholesale pressure |
| Corn prices | [USDA NASS Quick Stats](https://www.nass.usda.gov/Quick_Stats/) and [monthly price charts](https://www.nass.usda.gov/Charts_and_Maps/A_to_Z/in-prices.php) | Agricultural cycle |
| Hog prices | [USDA NASS Quick Stats](https://www.nass.usda.gov/Quick_Stats/) and [monthly price charts](https://www.nass.usda.gov/Charts_and_Maps/A_to_Z/in-prices.php) | Livestock supply cycle |
| Industrial metals | [World Bank Pink Sheet](https://thedocs.worldbank.org/en/doc/74e8be41ceb20fa0da750cda2f6b9e4e-0050012026/world-bank-commodities-price-data-the-pink-sheet) or [IMF Primary Commodity Price System](https://data.imf.org/en/datasets/IMF.RES%3APCPS) | Modern analogue to pig iron |

### Credit and liquidity

| Variable | Example source/series | Purpose |
|---|---|---|
| High-yield option-adjusted spread | [ICE BofA via FRED `BAMLH0A0HYM2`](https://fred.stlouisfed.org/series/BAMLH0A0HYM2) | Default and liquidity risk |
| Baa–Treasury spread | [Moody's/FRED `BAA10Y`](https://fred.stlouisfed.org/series/BAA10Y) | Long historical credit stress |
| Senior Loan Officer Survey | [Federal Reserve SLOOS data](https://www.federalreserve.gov/data/sloos.htm) | Lending standards and demand |
| Financial Conditions Index | [Chicago Fed via FRED `NFCI`](https://fred.stlouisfed.org/series/NFCI) | Broad financial tightness |
| St. Louis Fed Financial Stress Index | [FRED `STLFSI4`](https://fred.stlouisfed.org/series/STLFSI4) | Panic intensity |
| Bank credit | [Federal Reserve H.8 release and downloads](https://www.federalreserve.gov/releases/h8/) | Credit expansion or contraction |

### Profitability, valuation, and markets

| Variable | Example source | Purpose |
|---|---|---|
| Corporate profits | [BEA Corporate Profits and NIPA tables](https://www.bea.gov/data/income-saving/corporate-profits) | Profit cycle |
| Profit share/margins | [BEA NIPA data](https://www.bea.gov/itable/national-gdp-and-personal-income) and consistently defined company-account data | Capacity for investment and debt service |
| Equity total returns | [CRSP U.S. Stock and Index data](https://www.crsp.org/research/) or another documented total-return series | Market outcome |
| Drawdown | Calculated from a selected [CRSP total-return index](https://www.crsp.org/research/) or equivalent; retain the provider's variable-definition guide with the analysis | Panic identification |
| Valuation | [Robert Shiller's historical market data](https://www.econ.yale.edu/~shiller/) for earnings yield/CAPE; CRSP or company accounts for other ratios | High- versus low-price context |
| Volatility | [Cboe VIX historical data](https://www.cboe.com/tradable_products/vix/vix_historical_data) or realized volatility calculated from the selected return series | Stress and uncertainty |

### Policy and yield curve

| Variable | Example source/series | Purpose |
|---|---|---|
| Federal funds rate | [Federal Reserve via FRED `FEDFUNDS`](https://fred.stlouisfed.org/series/FEDFUNDS) | Monetary stance |
| 10-year minus 2-year yield | [Treasury/Federal Reserve via FRED `T10Y2Y`](https://fred.stlouisfed.org/series/T10Y2Y) | Tightening and growth expectations |
| Real policy rate | Construct from [`FEDFUNDS`](https://fred.stlouisfed.org/series/FEDFUNDS) minus a declared inflation measure such as [`CPIAUCSL`](https://fred.stlouisfed.org/series/CPIAUCSL) | Restrictiveness |
| Fiscal balance | [Treasury Monthly Treasury Statement data](https://fiscaldata.treasury.gov/datasets/monthly-treasury-statement/), [BEA NIPA data](https://www.bea.gov/itable/national-gdp-and-personal-income), or [CBO historical budget data](https://www.cbo.gov/data/budget-economic-data) | Fiscal impulse and sustainability |

## 3. Transform the data consistently

### Year-over-year growth

For a monthly level series `X`:

```text
growth_t = 100 × (X_t / X_(t−12) − 1)
```

### Rolling z-score

```text
z_t = (X_t − rolling_mean_t) / rolling_standard_deviation_t
```

Use only information available through time `t`. A 10-year expanding or rolling window is common, but the choice must be tested for robustness.

### Historical percentile

```text
percentile_t = rank of X_t within data available through t
```

Percentiles are often easier to interpret than z-scores for skewed variables such as credit spreads and volatility.

### Momentum or direction

```text
momentum_t = short_average(X) − long_average(X)
```

For example, compare three-month annualized industrial-production growth with twelve-month growth.

## 4. Construct domain scores

The following weights are illustrative, not universal.

### Growth score

```text
G = 0.30 × z(real income growth)
  + 0.25 × z(payroll growth)
  + 0.25 × z(industrial production growth)
  + 0.20 × z(real sales growth)
```

### Credit score

Define positive values as easy/improving credit:

```text
C = −0.35 × z(high-yield spread)
  − 0.25 × z(lending tightening)
  − 0.20 × z(financial stress)
  + 0.20 × z(bank credit growth)
```

### Price-pressure score

```text
P = 0.40 × z(producer-price inflation)
  + 0.30 × z(commodity-price momentum)
  + 0.30 × z(capacity utilization)
```

### Excess score

```text
E = 0.35 × valuation percentile
  + 0.30 × leverage percentile
  + 0.20 × issuance/risk-appetite percentile
  + 0.15 × capacity-investment percentile
```

Scale every component consistently before aggregation.

### Panic score

```text
S = 0.30 × stress percentile
  + 0.25 × credit-spread percentile
  + 0.20 × volatility percentile
  + 0.15 × drawdown percentile
  + 0.10 × lending-tightening percentile
```

## 5. Assign preliminary regimes

An illustrative rule set:

| Stage | Example statistical conditions |
|---|---|
| Hard Times | `G < −0.5`, credit weak, output below trend, stress elevated |
| Early Recovery | `ΔG > 0`, `ΔC > 0`, stress falling, at least three leading indicators improve |
| Good Times | `G > 0.5`, profits rising, credit supportive, stress below median |
| High Prices/Late Excess | `E > 80th percentile`, policy restrictive, profit momentum falling |
| Panic | `S > 90th percentile` plus rapid deterioration in at least two credit/market measures |

Thresholds should be estimated on a training sample and frozen before testing.

## 6. Estimate transition probabilities

### Simple transition matrix

Count movements from stage `i` at time `t` to stage `j` at `t+1`:

```text
P(i → j) = count(i at t and j at t+1) / count(i at t)
```

This reveals persistence and common pathways but ignores current conditions.

### Conditional transition model

Use logistic or multinomial regression:

```text
Pr(Stage_(t+1) = j) = logistic(
    current stage,
    growth score,
    credit score,
    excess score,
    panic score,
    policy stance,
    profit momentum
)
```

### Markov-switching or hidden Markov model

A hidden Markov model treats regimes as unobserved states that generate observed data. This is appropriate because “Good Times” and “Hard Times” are conceptual conditions, not directly measured objects.

The method should:

- allow persistence within stages;
- estimate transition probabilities;
- use multiple indicators;
- report uncertainty rather than one absolute label; and
- be evaluated with real-time or vintage data.

Chauvet and Hamilton's work on quantitative business-cycle dating provides a rigorous example of multiple-indicator and Markov-switching approaches, though it is not a Benner model.

## 7. Define transition confirmation rules

Illustrative rules:

### Hard Times → Early Recovery

Require at least four of six:

1. financial stress declines for three consecutive months;
2. credit spreads fall materially from their peak;
3. new orders rise relative to inventories;
4. industrial production's short momentum becomes positive;
5. market breadth improves;
6. the yield curve or policy impulse becomes supportive.

### Early Recovery → Good Times

Require:

- positive growth diffusion across production, income, employment, and sales;
- improving profits;
- falling default rate; and
- no renewed stress spike.

### Good Times → High Prices/Late Excess

Require at least three:

- valuation above its historical 80th percentile;
- leverage or debt growth above income growth;
- capacity utilization high and capital spending surging;
- inflation pressure increasing;
- yield curve flattening or real policy rate restrictive;
- profit growth decelerating while prices continue rising.

### Late Excess → Panic

Do not predict panic from valuation alone. Require activation:

- major funding or credit-spread shock;
- rapid drawdown;
- lending standards tightening sharply;
- default or counterparty event; or
- abrupt macro shock interacting with leverage.

### Panic → Hard Times or Recovery

Classify **Hard Times** if real activity and credit continue contracting after markets stabilize. Classify **Early Recovery** if stress recedes quickly and production, income, and credit turn upward.

## 8. Test Benner's fixed calendar honestly

### Freeze the forecast vintage

Use the exact dates printed in a specified edition available at a specified date. Do not mix dates from later revisions with earlier forecasts.

### Separate in-sample from out-of-sample

- **In-sample:** observations Benner used to construct the pattern.
- **Out-of-sample:** events occurring after publication, without retroactive rule changes.

### Define “panic” before testing

Possible objective definitions:

- a banking panic in a historical chronology;
- a recession plus a specified financial-stress threshold;
- an equity drawdown exceeding 20%; or
- a credit-spread increase exceeding two standard deviations.

Each definition answers a different question. Report all prespecified definitions rather than selecting the most favorable one.

### Evaluate date windows

Test exact year, ±1 year, and ±2 years separately. Wider windows mechanically increase apparent accuracy.

### Metrics

- **Precision:** fraction of predicted panics that were followed by an actual panic.
- **Recall:** fraction of actual panics captured by predictions.
- **False-positive rate:** predicted panics with no qualifying event.
- **Mean/median return difference:** B years versus C years.
- **Maximum drawdown:** within each label.
- **Risk-adjusted return:** return divided by volatility or downside risk.
- **Brier score:** accuracy of probabilistic forecasts.

### Statistical significance

Use:

- bootstrap confidence intervals;
- permutation tests that randomly rotate or shuffle cycle labels;
- correction for multiple comparisons;
- sensitivity to start date and asset definition; and
- comparison with simple benchmarks such as always invested, moving average, valuation, or NBER chronology.

### Account for data revisions

Modern GDP, employment, and income data are revised. A real-time forecasting test should use the vintage available on each historical date. Otherwise the model benefits from information no analyst then possessed.

## 9. Produce a recurring dashboard

Recommended monthly output:

| Field | Report |
|---|---|
| Current stage probabilities | Hard, Recovery, Good, Excess, Panic |
| Highest-probability stage | Label plus confidence |
| Change from prior month | Probability movement |
| Strongest evidence | Three indicators |
| Contrary evidence | Three indicators |
| Transition watch | Conditions that would change the label |
| Data risk | Revisions, missing series, structural breaks |
| Calendar comparison | Benner date shown separately, never used as sole trigger |

---

## Worked historical examples

## Case 1: 1873 — Panic into Hard Times

### Before the break

- railroad construction and land speculation expanded;
- financing structures became fragile;
- expectations depended on continued investment and revenue growth; and
- industrial capacity grew.

### Transition

The failure of major financial firms and loss of confidence activated the vulnerabilities. Credit contracted, projects failed, and financial stress spread.

### Benner classification

- **Stage 4:** High prices/overinvestment
- **Stage 5:** Panic in 1873
- **Stage 1:** prolonged liquidation and low-price conditions

### Statistical signature expected

Falling security prices, banking failures, declining industrial demand, weak commodity prices, and rising business failures. Modern measures did not exist, so reconstruction requires historical series and qualitative records.

### Lesson

The causal sequence is more informative than the calendar. Overinvestment plus fragile finance explains why the trigger became systemic.

## Case 2: 1929–1933 — A severe panic–deleveraging sequence

### Before the break

- strong industrial and technological expansion;
- high equity valuation and leverage;
- tightening monetary and credit conditions; and
- underlying fragility in banking and international finance.

### Transition

The 1929 crash was followed by banking panics, credit contraction, deflation, and collapsing output.

### Benner-style stages

- Good Times and High Prices
- Panic
- deep Hard Times
- eventual recovery after monetary, fiscal, banking, and institutional changes

### Calendar caveat

Later Benner charts often place nearby dates around the event. A loose visual match is not enough. The original forecast vintage, event definition, and permitted error window must be fixed before judging success.

## Case 3: 2003–2009 — Credit expansion, excess, panic, liquidation

### Good Times

Housing, construction, consumption, and securitized credit expanded. House-price appreciation strengthened collateral and encouraged additional lending.

### High Prices/Late Excess

Underwriting weakened, leverage grew, structured products obscured risk, and the system became dependent on refinancing and collateral values.

### Panic

Mortgage losses undermined financial institutions, funding markets froze, and failures culminated in the 2008 crisis.

### Hard Times

Employment, output, housing, and credit weakened. The NBER dates the recession from December 2007 through June 2009.

### Statistical signals

- inverted yield curve before recession;
- tightening lending standards;
- widening credit spreads;
- falling housing activity;
- declining payrolls and industrial production; and
- extreme financial-stress readings during panic.

### Calendar caveat

The popular extended Benner chart lists 2007 as a Good Times/high-price year and 2012 as a Hard Times/low-price year. The former is defensible as a late-cycle marker; the latter does not match the March 2009 U.S. equity-market low. This illustrates why exact outcomes depend on what price, market, and definition are chosen.

## Case 4: 2020 — Exogenous shock and rapid policy reversal

### Starting condition

The economy was in a long expansion, with some valuation and leverage vulnerabilities but without a normal inventory-led recession underway.

### Panic

The pandemic produced an abrupt stop in activity and a global scramble for liquidity. The NBER dates the U.S. peak to February 2020 and trough to April 2020.

### Rapid transition

Extraordinary monetary and fiscal measures stabilized finance and income. Markets entered recovery before many real-economy measures improved.

### Lesson

A calendar model cannot explain the pandemic. A regime model can recognize the transition from expansion to panic and then early recovery, while explicitly classifying the cause as an external shock.

## Case 5: Modern extrapolations—2023, 2026, and beyond

Popular charts frequently label 2023 as a C/low-price or accumulation year and 2026 as a B/high-price or selling year. These are mechanical extrapolations of a historical pattern.

They should be treated as hypotheses only. To evaluate them:

1. specify the asset—stocks, real estate, industrial commodities, or agricultural goods;
2. specify nominal or inflation-adjusted price;
3. define the observation window;
4. compare with valuation, growth, credit, and stress data; and
5. wait for a causal transition signal instead of trading solely because a year appears on a chart.

---

## Comparison with Dalio and Glubb

## High-level comparison

| Dimension | Samuel Benner | Ray Dalio | Sir John Bagot Glubb |
|---|---|---|---|
| Main subject | Commodity prices, business conditions, panics | Productivity, debt, money, internal/external order | Rise and decline of empires |
| Historical horizon | Roughly 5–20-year intervals nested into 27/54-year patterns | 5–8-year business cycle, 50–75-year debt cycle, longer power cycle | Roughly 250 years or ten generations |
| Stages | Panic, Good Times/high prices, Hard Times/low prices | Expansion, tightening, contraction, deleveraging; rise, top, decline | Pioneers, Conquests, Commerce, Affluence, Intellect, Decadence |
| Main mechanism | Recurring price and panic intervals; delayed commodity supply | Credit, debt service, productivity, policy, institutions, power | Generational character, wealth, duty, cohesion, external challenge |
| Method | Historical tabulation and interval extrapolation | Historical case comparison plus economic indicators | Comparative historical narrative |
| Strongest application | Commodity/business-cycle intuition | Macro-financial and geopolitical scenario analysis | Civilizational and institutional reflection |
| Main weakness | Calendar overfitting and unstable market definitions | Subjective weights and elastic historical analogies | Moralized categories and selection of empire dates |

## Stage mapping

| Modern Benner stage | Dalio parallel | Glubb parallel |
|---|---|---|
| Hard Times/liquidation | Contraction or deleveraging | Crisis, decline, or aftermath of Decadence |
| Accumulation/early recovery | Early-cycle easing and balance-sheet repair | New order or Age of Pioneers |
| Good Times/expansion | Credit expansion plus productivity growth | Age of Commerce |
| High prices/late excess | Bubble, tightening, top of debt cycle | Age of Affluence |
| Panic | Debt bubble bursts; policy and restructuring crisis | Acute disintegration or external defeat |

## Benner and Dalio

### Agreements

- Booms and busts recur because human behavior and finance recur.
- Credit and confidence can amplify price movements.
- High prices and optimism can precede distress.
- Depressed conditions can create future opportunity.
- Several shorter cycles can fit inside a longer pattern.

### Differences

- Benner starts with observed date intervals and commodity prices; Dalio starts with transactions, credit, debt service, income, and policy.
- Dalio explains why central banks and governments change the path; Benner's calendar is less adaptive to institutional intervention.
- Dalio distinguishes domestic-currency and foreign-currency debt, inflationary and deflationary deleveraging, and productivity-led versus credit-led growth.
- Benner's model is primarily a timing hypothesis; Dalio's is primarily a causal template.

### Best synthesis

Use Benner to ask whether delayed supply, investment, and generational memory produce recurrence. Use Dalio to measure leverage, debt service, policy space, and the transmission from credit to income. Do not accept a Benner date unless Dalio-style causal indicators confirm growing vulnerability or recovery.

## Benner and Glubb

### Agreements

- Success leads participants to extrapolate favorable conditions.
- Memory of hardship fades.
- Prosperity can encourage overconfidence and reduced discipline.
- Crisis clears or restructures an established order.
- Recurrence can span generations.

### Differences

- Benner focuses on prices, production, and panics; Glubb focuses on civic character and imperial power.
- Benner's cycles are much shorter and repeat within the life of a country.
- Glubb's Age of Commerce and Affluence can contain several Benner booms and panics.
- Glubb's decline is moral and institutional; Benner's Hard Times are economic and can be followed by recovery without imperial replacement.

## Nested-cycle synthesis

The three models can be placed on different levels:

```text
Benner:
commodity, investment, price, and panic fluctuations
        inside
Dalio:
short-term and long-term debt-money cycles
        inside
Glubb/Dalio Big Cycle:
multi-generational rise and decline of national power and order
```

This is a conceptual nesting, not proof that the models share one master clock.

## Integrated monitoring framework

### Layer 1 — Benner market structure

- Are prices low, recovering, broadly strong, excessive, or in panic?
- Are production lags creating shortage or surplus?
- Are credit and market stress confirming the price stage?

### Layer 2 — Dalio balance-sheet structure

- Is spending financed by income or debt?
- Can debt service be met at current rates?
- Does policy have room to ease?
- Would deleveraging likely be inflationary or deflationary?

### Layer 3 — Glubb institutional structure

- Can institutions make and enforce legitimate decisions?
- Is prosperity producing durable capability or only private consumption?
- Is education connected to productivity and public competence?
- Is internal division preventing adaptation?

### Combined decision rule

Never infer systemic collapse from one layer. Confidence should rise only when several independent mechanisms align. For example:

```text
Benner late-excess signals
    + Dalio high debt-service and weak policy space
    + Glubb/Dalio internal legitimacy stress
    = elevated probability of a damaging transition
```

Conversely:

```text
Benner low-price/recovery signals
    + Dalio falling debt burden and improving productivity
    + strong institutional capacity
    = stronger case for durable renewal
```

---

## Robert Brenner: a separate structural theory

If “Brenner structure cycle” was intended literally, the relevant author may be historian **Robert Brenner**, not Samuel Benner.

Robert Brenner's *The Economics of Global Turbulence* and related essays divide the postwar advanced-capitalist economy into:

1. a **long boom** from the late 1940s to the late 1960s or early 1970s; and
2. a **long downturn** beginning in the 1970s.

His explanation emphasizes intensified international manufacturing competition, overcapacity, overproduction, and persistent pressure on profitability. New producers entered markets without sufficient exit by older, higher-cost capacity. System-wide capacity therefore grew faster than profitable demand, reducing returns and investment.

### Simplified Robert Brenner transition structure

```text
High postwar profitability
    ↓
Strong investment and productivity growth
    ↓
New international competitors enter
    ↓
Manufacturing overcapacity and price pressure
    ↓
Profitability declines
    ↓
Investment, productivity, and wage growth slow
    ↓
Policy and asset bubbles support demand without fully resolving overcapacity
```

### Statistical indicators for Robert Brenner's thesis

- manufacturing profit rate;
- capacity utilization;
- fixed investment growth;
- productivity growth;
- real wage growth;
- manufacturing trade shares;
- markups and price-cost margins;
- entry and exit of productive capacity;
- nonfinancial corporate debt; and
- asset-price growth relative to productive investment.

### Relation to Samuel Benner

Robert Brenner offers a structural profitability theory, not a calendar cycle. Samuel Benner offers recurring commodity and panic intervals. The statistical transition framework in this document is primarily for Samuel Benner, but the profitability and overcapacity variables from Robert Brenner are valuable additions to the late-Good-Times and Hard-Times transition analysis.

---

## Limitations and responsible use

## 1. The original model was fitted to a small historical sample

Four nineteenth-century panics can generate an appealing interval pattern without establishing a stable law. With few observations, chance alignment is difficult to rule out.

## 2. Later charts can introduce hindsight

If dates were extended, relabeled, or visually adjusted after events, they are not true forecasts. Each test must identify the publication and edition used.

## 3. “The market” is ambiguous

Benner studied pig iron, hogs, corn, cotton, and provisions. A date that fits one commodity may fail for equities, bonds, housing, or inflation-adjusted wealth.

## 4. Economic structure changes

Central banks, deposit insurance, automatic fiscal stabilizers, global trade, derivatives, refrigeration, crop technology, information systems, and financial regulation alter both cycle duration and transmission.

## 5. Nominal and real prices can disagree

During inflation, nominal asset prices may rise while real purchasing power falls. Every analysis must state whether prices are nominal, inflation-adjusted, or relative to income.

## 6. A cycle is not a cause

Saying that a panic occurs every specified number of years does not explain why it occurs. A useful framework must identify leverage, funding, profitability, supply, policy, or shock mechanisms.

## 7. Flexible windows create false accuracy

Allowing a prediction to count if an event occurs several years before or after it greatly increases the match rate. Report exact and flexible-window results separately.

## 8. Turning points are recognized late

Even the NBER dates recessions retrospectively using multiple indicators. Real-time regime classification must include uncertainty and revisions.

## 9. Calendar investing ignores valuation and survival

A “buy year” does not establish that a particular company is solvent or an asset is cheap. A “sell year” does not prove prices cannot rise further. Security selection, valuation, liquidity, taxes, diversification, and risk tolerance remain necessary.

## 10. Use probabilistic language

Prefer:

> “Credit stress and late-cycle excess raise the probability of transition.”

Avoid:

> “The chart proves the market must crash this year.”

---

## References and data sources

### Primary Benner sources

- Samuel Benner, [*Benner's Prophecies of Future Ups and Downs in Prices* (1876), Library of Congress](https://www.loc.gov/resource/gdcmassbookdig.bennersprophecie01benn/?st=text). Digitized primary text and images.
- Samuel Benner, [Google Books bibliographic record and full-view editions](https://books.google.com/books/about/Benner_s_Prophecies_of_Future_Ups_and_Do.html?id=CZ4pbugo8_UC).
- Open Library, [1876 edition and Internet Archive download links](https://openlibrary.org/books/OL20531679M/Benner%27s_Prophecies_of_Future_Ups_and_Downs_in_Prices_What_Years_to_Make_...).

### Historical and methodological context

- NBER, [Business Cycle Dating](https://www.nber.org/research/business-cycle-dating). Official U.S. peak-and-trough chronology and explanation of depth, diffusion, and duration.
- NBER, [Business Cycle Dating Procedure: Frequently Asked Questions](https://www.nber.org/research/business-cycle-dating/business-cycle-dating-procedure-frequently-asked-questions). Indicators, revisions, and retrospective dating limitations.
- Marcelle Chauvet and James D. Hamilton, [“Dating Business Cycle Turning Points”](https://www.nber.org/papers/w11422). Multiple-indicator, real-time, and Markov-switching methods.
- Christina D. Romer, [“Remeasuring Business Cycles”](https://www.nber.org/papers/w4150). Historical consistency problems in prewar and postwar cycle chronology.
- A. G. van der Linde and others, [“The History of Research on the Pig Cycle”](https://ageconsearch.umn.edu/record/205144/). Historical discussion of livestock-cycle research.
- “Mechanical refrigeration, seasonality, and the hog–corn cycle in the United States: 1870–1940,” [*Explorations in Economic History*](https://www.sciencedirect.com/science/article/pii/S0014498307000216). Example of technology changing an agricultural cycle.

### Robert Brenner sources

- Robert Brenner, [“The World Economy at the Turn of the Millennium: Toward Boom or Crisis?”](https://eco.ieu.edu.tr/wp-content/Brenner%20RIPE1.pdf). Profitability, international competition, overcapacity, and the long downturn.
- Robert Brenner, [*The Boom and the Bubble* essay](https://newleftreview.org/issues/ii6/articles/robert-brenner-the-boom-and-the-bubble.pdf).
- Robert Brenner, [“Overproduction not Financial Collapse is the Heart of the Crisis”](https://apjjf.org/robert-brenner/3043/article).

### Official statistical data

- Federal Reserve Bank of St. Louis, [FRED economic database](https://fred.stlouisfed.org/). Growth, prices, labor, yields, credit, and stress data. Exact series used above: [`GDPC1`](https://fred.stlouisfed.org/series/GDPC1), [`INDPRO`](https://fred.stlouisfed.org/series/INDPRO), [`PAYEMS`](https://fred.stlouisfed.org/series/PAYEMS), [`UNRATE`](https://fred.stlouisfed.org/series/UNRATE), [`W875RX1`](https://fred.stlouisfed.org/series/W875RX1), [`TCU`](https://fred.stlouisfed.org/series/TCU), [`CPIAUCSL`](https://fred.stlouisfed.org/series/CPIAUCSL), [`PPIACO`](https://fred.stlouisfed.org/series/PPIACO), [`BAMLH0A0HYM2`](https://fred.stlouisfed.org/series/BAMLH0A0HYM2), [`BAA10Y`](https://fred.stlouisfed.org/series/BAA10Y), [`NFCI`](https://fred.stlouisfed.org/series/NFCI), [`STLFSI4`](https://fred.stlouisfed.org/series/STLFSI4), [`FEDFUNDS`](https://fred.stlouisfed.org/series/FEDFUNDS), and [`T10Y2Y`](https://fred.stlouisfed.org/series/T10Y2Y).
- Federal Reserve Board, [Industrial Production and Capacity Utilization](https://www.federalreserve.gov/releases/g17/).
- Federal Reserve Board, [Senior Loan Officer Opinion Survey](https://www.federalreserve.gov/data/sloos.htm).
- Federal Reserve Board, [H.8 Assets and Liabilities of Commercial Banks](https://www.federalreserve.gov/releases/h8/).
- Federal Reserve Bank of Chicago, [National Financial Conditions Index](https://www.chicagofed.org/research/data/nfci/current-data).
- U.S. Bureau of Economic Analysis, [GDP and national accounts](https://www.bea.gov/data/gdp/gross-domestic-product).
- U.S. Bureau of Economic Analysis, [Corporate Profits](https://www.bea.gov/data/income-saving/corporate-profits).
- U.S. Bureau of Labor Statistics, [Consumer Price Index](https://www.bls.gov/cpi/) and [Producer Price Index](https://www.bls.gov/ppi/).
- USDA National Agricultural Statistics Service, [Quick Stats](https://quickstats.nass.usda.gov/). Agricultural production and price data.
- USDA National Agricultural Statistics Service, [monthly corn and hog prices received](https://www.nass.usda.gov/Charts_and_Maps/A_to_Z/in-prices.php) and [Agricultural Prices Program methodology](https://www.nass.usda.gov/Surveys/Guide_to_NASS_Surveys/Prices/).
- USDA Agricultural Marketing Service, [Market News](https://www.ams.usda.gov/market-news). Livestock and commodity-market information.
- World Bank, [Commodity Markets “Pink Sheet” data](https://thedocs.worldbank.org/en/doc/74e8be41ceb20fa0da750cda2f6b9e4e-0050012026/world-bank-commodities-price-data-the-pink-sheet).
- International Monetary Fund, [Primary Commodity Price System](https://data.imf.org/en/datasets/IMF.RES%3APCPS) and [documentation](https://www.imf.org/en/research/commodity-prices).
- U.S. Treasury, [Monthly Treasury Statement dataset](https://fiscaldata.treasury.gov/datasets/monthly-treasury-statement/).
- Congressional Budget Office, [Key Budget and Economic Data](https://www.cbo.gov/data/budget-economic-data), including historical budget balances and vintage projections.

### Market, valuation, and volatility data

- Center for Research in Security Prices, [CRSP research data products](https://www.crsp.org/research/). CRSP is subscription data; record the database vintage, selected index, return field, and the variable-definition guide supplied with that release.
- Robert J. Shiller, [official Yale data page](https://www.econ.yale.edu/~shiller/). Long-run U.S. stock-price, earnings, dividend, interest-rate, and CAPE data; document the workbook vintage used.
- Cboe Global Markets, [VIX historical data](https://www.cboe.com/tradable_products/vix/vix_historical_data) and [VIX methodology](https://cdn.cboe.com/resources/vix/VIX_Methodology.pdf).

### Data citation and reproducibility rules

- Cite the originating agency as well as the redistribution platform. For example, `GDPC1` is produced by BEA and distributed through FRED.
- Record series ID, title, units, frequency, seasonal adjustment, observation window, retrieval date, and transformation for every analytical variable.
- Preserve real-time vintages when testing forecasts. Revised historical data must not be substituted silently for the data available at the forecast date.
- State whether market indexes are price-return or total-return indexes and whether prices are nominal or inflation-adjusted.
- For constructed variables—drawdowns, real policy rates, profit shares, or spreads—publish the formula and all component series.
- Note licensing restrictions. Links to CRSP, Moody's/ICE BofA series, or proprietary index providers do not imply unrestricted redistribution rights.

### Modern Benner-chart reference—use cautiously

- [Benner's cycle overview and commonly circulated A–B–C dates](https://en.wikipedia.org/wiki/Benner%27s_cycle). Useful for locating the popular chart, but secondary and not a substitute for checking the original book.

---

## Final takeaway

Samuel Benner's durable insight was that production delays, investment behavior, credit, confidence, and human memory can produce recurring economic patterns. His weakest claim is that those patterns can be projected indefinitely through a fixed calendar.

A responsible modern application therefore uses two separate layers:

1. **Calendar hypothesis:** preserve and test Benner's printed dates without revision.
2. **Structural regime model:** estimate Hard Times, Recovery, Good Times, Late Excess, and Panic from real activity, prices, profitability, credit, valuation, policy, and stress.

The calendar may suggest when to look more closely. The data must determine whether a transition is actually occurring. Dalio adds the balance-sheet and policy mechanisms; Glubb adds questions about institutional durability and generational behavior. Together they form a richer historical lens, but none should be treated as an infallible clock.

---

*Prepared as an educational research reference. It is not investment advice or a prediction of a particular market outcome.*

<!--
HIDDEN DOCUMENT HISTORY

Document metadata
- Working title: Samuel Benner's Structural Market Cycle
- Current version: 1.1
- Version date: 2026-09-17
- Internal filename: Samuel_Benner_Structural_Market_Cycle_v1.1.md

Version history

Version 1.1 — 2026-09-17
- Added direct links for every dataset or constructed-data source named in the statistical implementation tables.
- Expanded the official-data bibliography with exact FRED series, Federal Reserve, Chicago Fed, USDA, World Bank, IMF, Treasury, CBO, CRSP, Yale/Shiller, and Cboe sources.
- Added data-citation, vintage-control, reproducibility, transformation, and licensing requirements.
- Added this hidden version and prompt history section.

Version 1.0 — source document supplied by the user
- Established the definitions, historical examples, statistical transition framework, worked cases, limitations, and comparisons with Ray Dalio, Sir John Bagot Glubb, and Robert Brenner.

Prompt history

Prompt 1 — 2026-09-17
- The user supplied the document beginning “Samuel Benner's Structural Market Cycle” and requested that reference links be added for all data sources, followed by a hidden section recording the version and prompt.
-->

##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

The most profitable prison has no walls, just a monthly salary. <br/>
**- Karl Marx** <br/>

##

[This 150-Year Farmer's Chart Predicted Every Major Crash — What 2026 Says](https://www.youtube.com/watch?v=ii4LnjSUifQ) - Video for the chart below.

<img width="1754" height="490" alt="image" src="https://github.com/user-attachments/assets/958ba787-fadf-4059-915e-e509ac8b771e" />

<img width="1806" height="490" alt="image" src="https://github.com/user-attachments/assets/2872f389-8709-463d-885f-3d17047a9630" />

##


##

