
# Pressure–Price Institutional Analysis Framework

## A volume-first, price-second framework for unusual options flow, blocks, dark-pool prints, and market-impact confirmation

**Version:** 1.0  
**Research date:** September 21, 2026  
**Purpose:** Research and trading-process design—not individualized investment advice.

---

## Executive summary

The core idea is simple:

1. **Pressure first:** Rank tickers using evidence that unusually large, urgent, or concentrated orders have entered the market.
2. **Price second:** Observe whether the underlying price confirms, absorbs, or rejects that pressure.

TheoTrade’s public description of its “Ghost Prints” or Surveillance Console is an example of this approach. Its stated filters include at least 2,000 option contracts, same-day contract volume greater than prior open interest, a high “sizzle” or relative-volume reading, and execution at or above the ask as evidence of aggressive buying. Its materials also consider strike, expiration, underlying-stock volume, sector, and time of the print. See [TheoTrade’s console overview](https://theotrade.com/slug-brandon-chapman-surveillance-console-theotrade/), [strategy description](https://theotrade.com/brandon-chapman-trading-strategy-theotrade/), and [block-trade guide](https://theotrade.com/how-to-read-institutional-block-trades-theotrade/).

This is a reasonable **idea-generation framework**, but the public tape rarely proves that a trade is:

- institutional rather than retail or market-maker activity;
- a new position rather than a closing trade;
- directional rather than a hedge or one leg of a spread;
- bullish merely because it is a call bought at the ask; or
- predictive after spreads, slippage, data latency, and false positives.

The correct use is therefore not “copy every large print.” It is **rank, classify, confirm, control risk, and test**.

Academic evidence supports the broader premise that signed option volume and order-flow imbalance can contain price information. Easley, O’Hara, and Srinivas found that positive and negative option volume contained information about future stock prices. Pan and Poteshman found predictive information in buyer-initiated, opening put/call volume—but their result used opening/closing data unavailable in most retail feeds. Market-microstructure research also finds that order-flow imbalance can explain short-horizon price changes more robustly than raw trade volume alone. See [Easley, O’Hara & Srinivas](https://onlinelibrary.wiley.com/doi/pdf/10.1111/0022-1082.194060), [Pan & Poteshman](https://www.nber.org/system/files/working_papers/w10925/w10925.pdf), and [Cont, Kukanov & Stoikov](https://arxiv.org/abs/1011.6402).

The framework below converts those ideas into a reproducible workflow.

---

## 1. What “pressure before price” means

“Pressure” is not volume by itself. It is an estimate of **signed trading urgency relative to available liquidity**.

Useful evidence includes:

- abnormally high option or stock volume;
- volume concentrated in one strike, expiration, price level, or short time window;
- buyer- or seller-initiated executions near the ask or bid;
- sweeps across multiple exchanges;
- large blocks relative to the contract’s normal activity;
- delta-adjusted option exposure large relative to the underlying’s average dollar volume;
- repeated prints with the same direction;
- rising implied volatility accompanying aggressive option purchases;
- unusual stock, ETF, futures, or off-exchange activity in the same direction; and
- subsequent price behavior consistent with the estimated pressure.

Price is deliberately evaluated second. A large move can make ordinary volume look important after the fact. Ranking pressure before examining the outcome reduces this narrative bias.

### The four pressure–price states

| Pressure state | Subsequent price state | Interpretation | Default response |
|---|---|---|---|
| High bullish pressure | Price rises and holds above VWAP/trigger | Confirmation or continuation | Candidate for a defined-risk continuation setup |
| High bullish pressure | Price remains flat | Absorption, delayed response, hedge, or misclassification | Watch; require a break before entry |
| High bullish pressure | Price falls through invalidation | Rejection, hedge/complex trade, or informed seller on the other side | Reject the long thesis |
| Price rises sharply | No prior measurable pressure | Price-led move, news shock, or signal missed by dataset | Do not retrofit an institutional narrative |

Apply the mirror image to bearish pressure.

---

## 2. What TheoTrade publicly describes

TheoTrade’s public materials describe a real-time unusual-options-activity scan with the following main elements:

| Publicly described element | Intended inference | Important limitation |
|---|---|---|
| Minimum 2,000 contracts | Size large enough to matter | A fixed threshold ignores the ticker’s liquidity, option multiplier economics, and premium paid |
| Contract volume greater than prior open interest | “Fresh” activity | It does **not** prove today’s trades opened positions; official new open interest is calculated after clearing |
| Trade at or above ask | Aggressive buyer | Quote timing, crossed/locked markets, complex orders, and reporting latency can cause misclassification |
| High sizzle/relative volume | Activity unusual for that name | Thin contracts can generate extreme ratios from modest dollar amounts |
| Strike and expiration | Directional target and timeframe | Strike is not necessarily a forecast; it may be selected for delta, volatility, financing, or hedge efficiency |
| Dark-pool/block context | Possible institutional participation | A reported print does not disclose investor identity or economic intent |
| Price confirmation levels | Checks whether pressure reaches the underlying | Confirmation rules and independently verified performance are not provided publicly |

The Options Industry Council explains why today’s volume cannot establish opening interest: open interest changes depend on whether **both** buyer and seller are opening or closing, and the OCC can calculate the result only after end-of-day clearing. Open interest itself is neither bullish nor bearish. See the [OIC open-interest FAQ](https://www.optionseducation.org/referencelibrary/faq/general-information) and [OIC open-interest explainer](https://prd-web.optionseducation.org/news/open-interest-why-it-matters).

### Bottom line on the TheoTrade technique

It is best understood as a **high-volume alert and discretionary confirmation system**, not a direct window into institutional books. Its public criteria are useful starting features, but a serious implementation should normalize by liquidity, classify complex trades, calculate delta-adjusted exposure, wait for open-interest confirmation when appropriate, and test the signal out of sample.

TheoTrade’s landing materials contain promotional claims and selected case studies, while also stating that past examples are not guarantees. No independently audited track record or complete signal history was located in the reviewed public material. See the [Ghost Prints description and disclaimer](https://explore.theotrade.com/ghost-prints-landing/).

---

## 3. Data model: the fields to collect

### 3.1 Underlying-security fields

| Field | Use |
|---|---|
| Symbol, sector, industry, market cap | Cross-sectional grouping and neutralization |
| Timestamped bid, ask, last, and NBBO | Execution classification and realistic entry prices |
| OHLCV at 1-minute or finer resolution | Price response and intraday event study |
| Current volume and 20-/60-day volume profile | Relative-volume calculation |
| Average daily dollar volume (ADV) | Capacity and normalization |
| VWAP and anchored VWAP | Confirmation, absorption, and invalidation |
| Bid/ask depth or Level 2, if available | True liquidity and order-book imbalance |
| Short interest, borrow cost, ETF membership | Alternative explanations and squeeze sensitivity |
| Earnings, dividends, splits, news, and macro calendar | Event controls |
| Index and sector returns | Relative-return calculation |

### 3.2 Option trade and quote fields

| Field | Use |
|---|---|
| Trade timestamp, exchange, condition code | Sequence reconstruction and exclusion rules |
| Underlying, call/put, strike, expiration | Contract identity |
| Trade price, contemporaneous bid/ask/mid | Aggressor-side estimate |
| Contracts and dollar premium | Absolute economic size |
| Prior-day open interest | Context—not proof of opening activity |
| Contract daily volume and normal volume | Volume/OI and relative-volume ratios |
| Delta, gamma, vega, implied volatility | Exposure normalization and volatility interpretation |
| Sweep/block/complex-order identifier | Urgency and strategy classification |
| Implied-volatility change | Distinguishes volatility demand from passive execution |
| Opening/closing and participant origin, when licensed | Stronger classification than public-tape inference |

Cboe sells an Open-Close dataset that labels trades by participant type, buy/sell action, and open/close status on its exchanges. This is materially stronger than inferring new positions from public volume, although it covers Cboe venues rather than the entire market. See [Cboe Open-Close Volume Summary](https://datashop.cboe.com/cboe-options-open-close-volume-summary).

### 3.3 Off-exchange and block fields

Collect symbol, timestamp, price, shares, dollar value, sale condition, venue classification when known, and distance from the NBBO/VWAP.

“Dark pool” is an informal label. FINRA explains that ATSs do not display pre-trade quotations, but their completed listed-stock trades must be reported and appear on the consolidated tape. That post-trade record still does not reveal the customer’s identity or motive. FINRA also publishes delayed aggregated ATS and non-ATS statistics. See [FINRA: Where Do Stocks Trade?](https://syndication.finra.org/content/where-do-stocks-trade) and [FINRA OTC Transparency](https://www.finra.org/filing-reporting/otc-transparency).

---

## 4. The two-stage ranking framework

## Stage A — Rank pressure first

Do not look at future price returns when creating this ranking.

### A.1 Universe and liquidity gates

Suggested starting rules for U.S. equities and ETFs:

- Underlying price at least $5.
- Underlying 20-day median dollar volume at least $25 million.
- Listed options with a usable contemporaneous NBBO.
- Option spread no wider than the greater of $0.10 or 15% of the midpoint, unless the research explicitly studies illiquid contracts.
- Exclude adjusted/nonstandard contracts unless normalized correctly.
- Flag earnings within five trading days rather than silently mixing event and non-event signals.
- Treat index and ETF options separately from single stocks.

These are research defaults, not universal trading rules.

### A.2 Contract-level measures

For each option print or reconstructed parent order, calculate:

#### 1. Relative option volume

```text
Relative option volume = current contract or chain volume / median comparable volume
```

Compare like with like: same time of day, similar day-to-expiration bucket, and preferably the same ticker. Intraday seasonality matters because volume is normally heavy near the open and close.

#### 2. Volume-to-open-interest ratio

```text
Volume/OI = current-day contract volume / max(prior-day OI, 1)
```

Cap or log-transform this feature. Tiny prior OI can produce spectacular but economically meaningless ratios.

#### 3. Dollar premium

```text
Premium = contracts × option price × 100
```

A 2,000-contract print at $0.05 is only $10,000; a 500-contract print at $20 is $1 million. Contract count alone is a poor cross-ticker size measure.

#### 4. Signed delta-equivalent shares

```text
Delta-equivalent shares = aggressor sign × contracts × 100 × option delta
```

Use `+1` for estimated buyer initiation and `−1` for estimated seller initiation. Because put delta is negative, buying puts produces negative underlying pressure in this convention.

#### 5. Delta-adjusted dollar pressure

```text
Delta-dollar pressure = delta-equivalent shares × underlying price
Normalized pressure = delta-dollar pressure / underlying 20-day ADV
```

This allows a large order in a mega-cap to be compared with an order in a smaller stock.

#### 6. Aggressor imbalance

```text
Aggressor imbalance = (ask-side volume − bid-side volume) / total classified volume
```

Mid-market trades remain unclassified unless a defensible quote- or tick-based method assigns them. Do not force every trade into a direction.

#### 7. Concentration and repetition

Measure the percentage of flow concentrated in the same direction, expiration, strike zone, and rolling time window. Ten related prints can be one parent order sliced by an execution algorithm; treating them as ten independent institutions exaggerates conviction.

### A.3 Ticker-level pressure score

Aggregate contract-level events into each ticker. A transparent starting model is:

```text
PressureScore = direction × [
  0.20 × Z(log(1 + absolute delta-dollar pressure / ADV))
+ 0.15 × Z(relative option volume)
+ 0.10 × Z(log(1 + capped Volume/OI))
+ 0.15 × Z(absolute aggressor imbalance)
+ 0.10 × Z(sweep/block urgency)
+ 0.10 × Z(repetition and strike/expiry concentration)
+ 0.10 × Z(underlying relative volume)
+ 0.10 × Z(IV response consistent with the flow)
] − penalties
```

Possible penalties:

- wide option spread or stale quote;
- ambiguous midpoint execution;
- identified complex or stock-option combination;
- likely dividend, conversion, dispersion, or volatility-arbitrage trade;
- print reported late or out of sequence;
- tiny premium despite large contract count;
- scheduled catalyst that dominates the flow signal; and
- contradictory flow in related expirations or the underlying.

`Z()` should preferably be a robust within-universe percentile or median/MAD score rather than a classical z-score vulnerable to extreme tails.

### A.4 Required output: volume/pressure leaderboard

Sort by **absolute PressureScore**, not by price change. Display at least:

| Rank | Ticker | Direction | PressureScore | Option rel. volume | Volume/OI | Premium | Delta $ / ADV | Aggressor imbalance | Sweep/block | Confidence |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Example A | Bullish | 92 | 8.4× | 3.2× | $4.2M | 1.8% | +0.74 | Yes | High |
| 2 | Example B | Bearish | −87 | 6.1× | 5.7× | $2.0M | −2.3% | −0.69 | Yes | Medium |

The numbers above are illustrative only.

## Stage B — Evaluate price second

After freezing the pressure ranking and signal timestamp, calculate price response.

### B.1 Price-response measures

- Return from signal to 5, 15, 30, and 60 minutes.
- Return from signal to close, next open, next close, and five-day close.
- Sector- and market-adjusted return.
- Distance and hold time above/below session VWAP.
- Break of the pre-signal range on increased underlying volume.
- Maximum favorable excursion (MFE) and maximum adverse excursion (MAE).
- Realized volatility and implied-volatility change.
- Spread- and slippage-adjusted hypothetical outcome.

### B.2 Price-response efficiency

```text
Price response efficiency = signed abnormal return / max(abs(normalized pressure), small floor)
```

Interpret this only within similar liquidity and volatility groups:

- **High pressure + efficient directional move:** confirmation.
- **High pressure + little movement:** absorption or latent pressure; wait for resolution.
- **High pressure + opposite movement:** rejection or incorrect flow classification.
- **Large movement + little measured pressure:** price/news-led move or missing data.

### B.3 Confirmation score

Keep confirmation separate from pressure so the model does not conceal whether it is leading or merely following price.

```text
ConfirmationScore =
  0.30 × signed abnormal return percentile
+ 0.20 × VWAP hold/break score
+ 0.20 × underlying relative-volume expansion
+ 0.15 × range-break quality
+ 0.15 × cross-market agreement
```

Suggested decision matrix:

| Pressure percentile | Confirmation | Research classification |
|---:|---:|---|
| ≥ 90 | Strong same direction | Confirmed continuation candidate |
| ≥ 90 | Neutral | Absorption/watchlist candidate |
| ≥ 90 | Strong opposite direction | Rejected or misclassified signal |
| 70–89 | Strong same direction | Secondary candidate |
| < 70 | Any | Usually ignore unless separate catalyst model applies |

---

## 5. How to infer direction without fooling yourself

### Stronger evidence

- Exchange-origin data explicitly identifying buy/sell and open/close.
- A reconstructed multi-exchange sweep lifting offers or hitting bids.
- A large premium relative to the ticker’s ADV, repeated in the same direction.
- A simultaneous IV increase and underlying response.
- Next-day open-interest change consistent with the estimated opening trade.
- Agreement between options flow, stock order flow, and related ETF/futures flow.

### Weaker evidence

- Call volume alone.
- Put volume alone.
- Volume greater than yesterday’s OI.
- One block at the midpoint.
- A strike above spot interpreted as a “price target.”
- A dark-pool print without initiator direction.
- A large contract count in a nearly worthless option.

### Common alternative explanations

- Covered-call writing.
- Put selling rather than put buying.
- Closing a profitable position.
- A vertical, calendar, butterfly, straddle, or other complex order.
- Stock-option conversion/reversal or dividend trade.
- Merger, index, dispersion, volatility, or correlation hedging.
- Dealer inventory transfer.
- Delta hedging that causes mechanical stock flow but expresses no fundamental view.

---

## 6. Pros and cons

### Advantages

1. **Potentially earlier than price-only indicators.** Options or aggressive orders can incorporate information before the underlying fully adjusts. This is consistent with the empirical results in the option-volume literature.
2. **Focuses attention efficiently.** A cross-sectional leaderboard reduces thousands of tickers to a manageable research list.
3. **Measures commitment.** Premium, urgency, concentration, and relative size contain more information than a chart pattern alone.
4. **Supports falsifiable hypotheses.** A signal has a timestamp, direction, expected horizon, and invalidation level.
5. **Works as a confirmation layer.** Flow can strengthen or weaken a thesis based on fundamentals, catalysts, volatility, or technical structure.
6. **Can identify absorption.** Large estimated pressure with little price response can reveal an important contest at a level.

### Disadvantages and failure modes

1. **Identity is usually unknowable.** Large does not automatically mean institutional, and institutional does not automatically mean informed.
2. **Intent is hidden.** Public prints omit the rest of a portfolio and often conceal complex-order relationships.
3. **Open interest is delayed.** Volume/OI is a useful anomaly feature, not proof that new money entered.
4. **Trade signing is error-prone.** Ask/bid inference can fail with stale quotes, wide markets, midpoint crosses, or latency.
5. **Hedging can invert the apparent message.** A bullish-looking call purchase may hedge a short stock position or be one leg of a volatility trade.
6. **Selection and survivorship bias are severe.** Marketing case studies tend to show memorable winners rather than every alert.
7. **Crowding erodes edge.** Widely distributed alerts can cause immediate price and volatility changes before a subscriber acts.
8. **Options have high implementation costs.** Bid/ask spreads, IV changes, theta, and execution delay can consume a small statistical edge.
9. **Regimes change.** Zero-day options, retail participation, event density, and dealer inventory alter signal behavior.
10. **More volume can mean more disagreement, not better direction.** Every trade has both a buyer and seller; classification and context matter.

---

## 7. Comparison with similar techniques

| Technique | Primary data | Best question answered | Strength | Main weakness | Relationship to pressure–price analysis |
|---|---|---|---|---|---|
| Unusual options activity | Option prints, quotes, OI, IV | Is abnormal derivative pressure appearing before price? | Early, leveraged, cross-sectional | Direction and opening/closing often inferred | Core technique |
| Limit-order-book OFI | Adds, cancels, executions at bid/ask | Is displayed liquidity becoming imbalanced now? | Direct microstructure measure | Very short-lived; full-depth data costly | Better for execution and intraday timing |
| Footprint/cumulative delta | Buyer- vs seller-initiated traded volume | Who is crossing the spread at each price? | Intuitive and price-local | Ignores hidden liquidity and can mis-sign trades | Useful Stage B confirmation |
| Volume profile/market profile | Historical volume by price | Where has the market accepted or rejected price? | Strong level/context tool | Primarily descriptive and lagging | Defines confirmation and invalidation levels |
| VWAP/anchored VWAP | Price and volume | Is price holding above/below institutional benchmark? | Simple, transparent | Not a leading signal | Strong Stage B filter |
| Dark-pool/block analysis | Off-exchange and block prints | Where did large completed stock trades occur? | Shows executed size | Initiator and motive often unknown | Secondary pressure/context input |
| Dealer gamma/GEX | OI, Greeks, flow, inventory assumptions | Might hedging dampen or amplify movement? | Explains volatility regime and key strikes | Dealer sign and hedging behavior are modeled | Complements direction with market-structure risk |
| Price/volume momentum | OHLCV and relative strength | Is a move already gaining broad participation? | Cheap, robust, easy to test | Later than flow; vulnerable to reversals | Conservative confirmation alternative |
| 13F/ownership analysis | Quarterly holdings | Which institutions accumulated over months? | Named positions and longer-horizon context | Delayed up to 45 days; no shorts | Strategic, not tactical |
| News/catalyst event study | News and scheduled events | Is there a fundamental reason for the flow? | Explains intent and horizon | News may already be priced | Essential confounder/control |

Research on order-book events finds short-horizon price changes more robustly related to order-flow imbalance than to raw trade volume. That result argues for measuring **signed demand versus available liquidity**, not simply sorting by total volume. See [The Price Impact of Order Book Events](https://arxiv.org/abs/1011.6402).

---

## 8. Organizations and research services working on related problems

These are examples, not endorsements.

### Exchange and market-data providers

- **Cboe LiveVol / Cboe Data Vantage:** Options time-and-sales, volatility analytics, alerts, and visualizations. Cboe describes its Trade Alert technology as order-flow analysis with directional trades, complex orders, and unusual-option-activity alerts. [Cboe services](https://www.cboe.com/services/) and [LiveVol](https://www.livevol.com/)
- **Cboe Open-Close data:** Participant category, buy/sell, and open/close classifications for activity on Cboe options exchanges; useful for research that needs stronger labels than public OPRA inference. [Product description](https://datashop.cboe.com/cboe-options-open-close-volume-summary)
- **Nasdaq Options Trade Outline (NOTO):** Aggregated quantity and volume by customer-origin type for each option series traded electronically on the relevant Nasdaq options market. [Nasdaq NOTO](https://www.nasdaq.com/products/data/options/trade-outline)
- **FINRA OTC Transparency:** Delayed regulatory data for ATS and non-ATS off-exchange activity, including aggregated volume and block information. [FINRA data portal](https://www.finra.org/filing-reporting/otc-transparency)

### Specialized analytics firms

- **SpotGamma:** Models dealer gamma exposure, key strikes, and intraday options flow using OPRA, direct exchange feeds, and proprietary inventory assumptions. Its own documentation correctly notes that GEX describes volatility sensitivity and structure rather than predicting direction by itself. [GEX methodology](https://spotgamma.com/gamma-exposure-gex/) and [data sources](https://support.spotgamma.com/hc/en-us/articles/50266146223123-Where-does-SpotGamma-s-data-come-from)
- **SqueezeMetrics:** Researches off-exchange short-volume interpretation and modeled gamma exposure. Its “Short Is Long” paper explains its use of trade-reporting-facility data and its market-making interpretation. [Short Is Long](https://squeezemetrics.com/monitor/download/pdf/short_is_long.pdf)
- **TheoTrade:** Provides the Ghost Prints/Surveillance Console and education centered on unusual options volume, volume/OI, ask-side execution, blocks, and confirmation. [Console overview](https://theotrade.com/slug-brandon-chapman-surveillance-console-theotrade/)

### Academic and institutional research

- **Cornell University / World Bank researchers:** Easley, O’Hara, and Srinivas studied the informational role of signed option volume. [Paper](https://onlinelibrary.wiley.com/doi/pdf/10.1111/0022-1082.194060)
- **MIT / University of Illinois researchers:** Pan and Poteshman studied buyer-initiated opening option volume and subsequent stock returns. [NBER working paper](https://www.nber.org/system/files/working_papers/w10925/w10925.pdf)
- **Cont, Kukanov, and Stoikov:** Studied order-flow imbalance and the price impact of limit orders, market orders, and cancellations using NYSE TAQ data. [Paper](https://arxiv.org/abs/1011.6402)
- **Hasbrouck and Seppi:** Documented common factors in order flows, returns, and liquidity across large stocks. [Journal abstract](https://doi.org/10.1016/S0304-405X%2800%2900091-x)

---

## 9. A defensible research and backtesting protocol

### 9.1 State the hypothesis before testing

Example:

> Among liquid U.S. single stocks, tickers in the top decile of positive delta-adjusted unusual-option pressure, measured without future price data, will have higher sector-adjusted returns over the next 60 minutes and next trading day than matched controls. Price confirmation above VWAP should improve precision but enter later.

Define the universe, direction logic, horizon, entry convention, costs, and failure rule before examining results.

### 9.2 Prevent look-ahead bias

- Use only the prior night’s OI during the session.
- Use the contemporaneous NBBO, not the final daily bid/ask.
- Timestamp news and corporate events.
- Freeze each signal at the moment it would have been available.
- Do not use next-day OI to generate a same-day trade; use it only for after-the-fact classification or next-day models.
- Avoid vendor fields whose historical calculation has been revised with later data.

### 9.3 Reconstruct parent orders

Group likely child executions by ticker, option series, direction, price proximity, exchange sequence, and a short time window. Identify complex-order legs where possible. Report both raw-print and reconstructed-order results.

### 9.4 Create matched controls

Match each signal ticker to securities with similar:

- market cap and sector;
- underlying volatility and liquidity;
- option liquidity;
- earnings/event status;
- prior return and gap; and
- time of day.

### 9.5 Use realistic execution

Test underlying-stock and option implementations separately. For options, model entry at an attainable quote—not the alert print—and include:

- bid/ask spread;
- commissions and fees;
- alert/data latency;
- partial fills;
- implied-volatility change;
- time decay; and
- early exercise/assignment where relevant.

### 9.6 Evaluate more than win rate

Report:

- mean, median, and distribution of abnormal returns;
- hit rate with confidence intervals;
- MFE and MAE;
- profit factor and expectancy after costs;
- drawdown, turnover, and capacity;
- results by ticker size, liquidity, time, DTE, moneyness, and catalyst;
- false-discovery-rate adjustment for multiple tests; and
- walk-forward/out-of-sample performance.

### 9.7 Compare nested models

Test these in order:

1. Market and sector baseline.
2. Price/volume momentum only.
3. Options pressure only.
4. Pressure plus price confirmation.
5. Pressure plus confirmation plus catalyst and gamma context.

If Model 4 does not improve out-of-sample results after costs over Model 2, the complicated flow system has not justified itself.

---

## 10. Operating checklist

### Before the session

- Load prior-day OI and option-chain reference data.
- Mark earnings, economic releases, dividends, expirations, and corporate actions.
- Calculate baseline option and stock volume curves by time of day.
- Record market gamma/volatility regime separately from directional signals.

### During the session

1. Ingest and clean trades and quotes.
2. Exclude or flag late, out-of-sequence, adjusted, and complex executions.
3. Estimate aggressor side.
4. Reconstruct parent orders.
5. Calculate relative volume, premium, Volume/OI, delta-dollar/ADV, concentration, and IV response.
6. Rank tickers by PressureScore.
7. Only then calculate price confirmation.
8. Label each candidate confirmed, absorbed, rejected, or unconfirmed.
9. Record the signal even if no trade is taken; otherwise the research database will be biased.

### After the session

- Reconcile next-day OI without rewriting the original real-time signal.
- Attribute outcomes by event, trade type, and confidence.
- Review every alert—not only winners.
- Re-estimate thresholds on a scheduled cadence, never in response to one loss.

---

## 11. Recommended minimum viable implementation

For a first version, avoid pretending the public tape reveals perfect institutional intent. Use a conservative, auditable pipeline:

1. Restrict the universe to liquid U.S. single stocks and ETFs.
2. Detect option chains in the top 5% of time-of-day-adjusted relative volume.
3. Require at least $250,000 of aggregate directional premium and a usable NBBO.
4. Aggregate likely related prints for five minutes.
5. Calculate delta-dollar pressure as a percentage of underlying ADV.
6. Penalize midpoint, complex, late, and wide-spread trades.
7. Rank the top 20 tickers by pressure without viewing forward returns.
8. Mark confirmation only after price crosses and holds the predeclared trigger with underlying relative volume.
9. Use a fixed invalidation rule and maximum risk per idea.
10. Paper-test for at least several hundred independent signal clusters and include every alert.

The numerical thresholds are starting assumptions that must be validated for the chosen universe and holding period.

---

## 12. Conclusions

The strongest version of pressure–price institutional analysis is not “large volume predicts price.” It is:

> **Unusually large, signed, urgent, concentrated flow—normalized by liquidity and stripped of likely complex or hedging activity—may contain information. Subsequent price behavior determines whether that pressure is being confirmed, absorbed, or rejected.**

TheoTrade’s public method captures part of this logic through contract volume, Volume/OI, ask-side execution, sizzle, blocks, and price confirmation. The method’s advantages are early detection and efficient idea generation. Its main weaknesses are hidden intent, delayed OI, trade-signing errors, hedge/complex-order contamination, promotional selection bias, and execution costs.

For institutional-quality research, improve the approach with:

- delta- and liquidity-normalized size instead of contract count alone;
- explicit open/close and participant-origin data where available;
- reconstructed parent and complex orders;
- market, sector, event, and gamma controls;
- separate pressure and confirmation scores; and
- a complete timestamped out-of-sample record after realistic costs.

No order-flow signal should be treated as proof of future direction. It is a probabilistic research input whose value must be demonstrated on the exact data, universe, latency, and execution process that will be used in practice.

---

## Reference links

### TheoTrade

1. [Brandon Chapman’s Surveillance Console](https://theotrade.com/slug-brandon-chapman-surveillance-console-theotrade/)
2. [Brandon Chapman Trading Strategy](https://theotrade.com/brandon-chapman-trading-strategy-theotrade/)
3. [How to Read Institutional Block Trades](https://theotrade.com/how-to-read-institutional-block-trades-theotrade/)
4. [Ghost Prints landing page and disclaimer](https://explore.theotrade.com/ghost-prints-landing/)
5. [TheoTrade unusual-options-activity resources](https://theotrade.zendesk.com/hc/en-us/articles/19022122932635-Where-can-I-find-Unusual-Options-Activity-candidates)

### Market structure and official data

6. [Options Industry Council FAQ: volume, open interest, and liquidity](https://www.optionseducation.org/referencelibrary/faq/general-information)
7. [Options Industry Council: Open Interest—Why It Matters](https://prd-web.optionseducation.org/news/open-interest-why-it-matters)
8. [Cboe Open-Close Volume Summary](https://datashop.cboe.com/cboe-options-open-close-volume-summary)
9. [Cboe LiveVol](https://www.livevol.com/)
10. [Cboe analytics services](https://www.cboe.com/services/)
11. [Nasdaq Options Trade Outline](https://www.nasdaq.com/products/data/options/trade-outline)
12. [FINRA: Where Do Stocks Trade?](https://syndication.finra.org/content/where-do-stocks-trade)
13. [FINRA OTC Transparency](https://www.finra.org/filing-reporting/otc-transparency)

### Related commercial research

14. [SpotGamma: Gamma Exposure methodology and limitations](https://spotgamma.com/gamma-exposure-gex/)
15. [SpotGamma data sources](https://support.spotgamma.com/hc/en-us/articles/50266146223123-Where-does-SpotGamma-s-data-come-from)
16. [SqueezeMetrics: Short Is Long](https://squeezemetrics.com/monitor/download/pdf/short_is_long.pdf)

### Academic research

17. [Easley, O’Hara & Srinivas: Option Volume and Stock Prices](https://onlinelibrary.wiley.com/doi/pdf/10.1111/0022-1082.194060)
18. [Pan & Poteshman: The Information in Option Volume for Future Stock Prices](https://www.nber.org/system/files/working_papers/w10925/w10925.pdf)
19. [Cont, Kukanov & Stoikov: The Price Impact of Order Book Events](https://arxiv.org/abs/1011.6402)
20. [Hasbrouck & Seppi: Common Factors in Prices, Order Flows, and Liquidity](https://doi.org/10.1016/S0304-405X%2800%2900091-x)

---

## Research disclaimer

This document describes a research framework. It does not recommend any security, options strategy, data vendor, or trading service. Options involve substantial risk and may lose their entire value. Historical relationships, selected examples, simulated results, and vendor claims do not guarantee future performance. Verify data licenses, exchange coverage, timestamp quality, transaction costs, and regulatory obligations before implementation.


##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

People will quit a program before they will quit a relationship. <BR/>
**- Tim Francis' kinesiology professor** <BR/>

##

The world doesn't care about your entrenched assumptions. <BR/>
**- NCSEA Future of Structural Engineering study, 2026** <BR/>

##