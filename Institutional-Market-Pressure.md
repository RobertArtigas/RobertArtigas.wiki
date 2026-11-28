
# Ghost Prints and Institutional Market Pressure
## Explanation, proposed calculations, and a top-50 ticker analysis tool

Document version: 1.0.0  
Prompt version: 1.0.0  
Research date: October 11, 2026  
Status: Research and tool specification; calculations are proposed and unvalidated.

## 1. Scope and source limitations

This document explains the ideas behind TheoTrade’s Ghost Prints and proposes an independent, testable framework for detecting unusual activity and estimating its potential influence on individual ticker prices.

The requested sales page could not be retrieved:

[Requested Ghost Prints Weekly Signals page](https://orders.theotrade.com/products/ghost-prints-weekly-signals)

Related TheoTrade pages were accessible through web retrieval or indexed excerpts. They describe unusual options activity, block trades, trade aggression, spread structure, strike concentration, and timing as institutional-positioning clues. Those materials support this explanation, but do not establish the exact contents, current commercial terms, proprietary calculations, or performance of the inaccessible sales page.

The references section includes the sources used for this document. Links contained only inside the inaccessible sales page could not be collected.

No live market dataset was acquired or analyzed. Accordingly, this document does not present a current top-50 ranking, observed institutional identities, or verified predictions.

## 2. What a “ghost print” means

TheoTrade uses Ghost Prints as a branded description of unusual trading activity interpreted as evidence of large participants positioning before a more visible price move. Related materials emphasize options flow, large transactions, and hidden liquidity.

Sources:
- [TheoTrade instructor and methodology](https://theotrade.com/brandon-chapman/)
- [TheoTrade product descriptions](https://go.theotrade.com/our-products/)
- [Ghost Prints promotional landing page](https://explore.theotrade.com/ghost-prints-landing/)

For this proposed analysis tool, define a ghost-print candidate as:

> A trade or linked group of trades whose size, execution behavior, structure, or repetition is unusual relative to an appropriate historical baseline.

That definition is operational and independent of TheoTrade’s proprietary system.

A large print alone does not reveal:

- The beneficial owner or whether the participant is an institution.
- Whether the position opens or closes exposure.
- Whether other legs or stock hedges offset the trade.
- Whether a dealer takes the other side.
- Whether the trade causes a future price move.

Every execution has a buyer and a seller. The measurable question is whether one side demands immediate liquidity, whether related transactions change net exposure, and whether available liquidity can absorb that demand.

## 3. Components of the idea and testable interpretations

| Component | Observable evidence | Proposed calculation | Part of the market affected | Main uncertainty |
|---|---|---|---|---|
| Large size | Shares, contracts, premium, notional | Size percentile and robust anomaly score | Equity liquidity or options market | Large size does not establish informed intent |
| Aggression | Execution price relative to contemporaneous bid and ask | Signed trade imbalance | Immediate demand for liquidity | Quote timing and complex trades can distort signs |
| Options structure | Linked strikes, expirations, ratios, stock legs | Net delta, gamma, premium, payoff | Options exposure and possible underlying hedges | Missing legs can reverse interpretation |
| Repetition | Similar events over time | Directional persistence and cluster size | Continued execution demand | Separate traders may resemble one parent order |
| Hidden liquidity | Off-exchange executions and delayed ATS statistics | Off-exchange share and venue concentration | Equity execution venues | Off-exchange activity includes retail internalization |
| Timing | Expiration, event dates, execution sequence | Horizon buckets and decay weights | Near-term hedging and event exposure | Expiration is not a promised price-move date |
| Strike concentration | Volume and open interest by strike | Delta/gamma exposure by strike | Potential hedging sensitivity near strikes | Position ownership and dealer inventory remain unknown |
| Price confirmation | Subsequent stock flow, liquidity, returns | Forward residual returns and flow agreement | Underlying price discovery | Confirmation may arrive after the opportunity |

TheoTrade’s GLD example interprets a call vertical using its purchased and sold strikes and expiration. This supports examining the whole structure. A strike is a contract term, not a verified price target.

Source: [TheoTrade GLD spread example](https://theotrade.com/3-ways-to-trade-gold-ghost-prints/).

## 4. Statistics that exist and statistics to aggregate

“Available” means a dataset or product exists. It does not mean this project has licensed, downloaded, or validated it.

| Data | Availability and timing | Aggregation needed | Analytical role |
|---|---|---|---|
| Equity trades and NBBO | Licensed consolidated feeds; latency depends on subscription | Clean trades, synchronize quotes, classify aggressor side | Realized stock flow and liquidity |
| Exchange depth | Licensed venue feeds; fragmented displayed coverage | Reconstruct books and synchronize events | Supply, demand, replenishment, cancellations |
| Options executions with NBBO | Commercial OPRA-derived data | Clean conditions, classify side, link structures | Options activity and inferred exposure |
| Options Greeks and IV | Vendor/model derived | Validate model inputs and timestamps | Delta and gamma conversion |
| Options open interest | Daily clearing-derived data | Compare successive published snapshots | Outstanding contracts and aggregate changes |
| Options opening/closing and participant categories | Some exchange-specific commercial products | Aggregate within documented venue coverage | Improve opening/closing and participant inference |
| FINRA ATS/non-ATS volume | Published weekly, generally two- or four-week delayed by tier | Match reporting weeks and consolidated stock volume | Historical off-exchange context |
| Short interest | Periodic position snapshots | Match settlement and publication dates; join float | Crowding and covering sensitivity |
| Short-sale volume | Daily activity; FINRA coverage is not all-market consolidated volume | Combine compatible exchange and FINRA coverage if licensed | Short-marked trading activity |
| Institutional 13F holdings | Quarterly filings, generally due within 45 days | Parse filings, amendments, identifiers, adjusted share counts | Slow institutional ownership context |
| Corporate actions and float | Filings and reference-data services | Maintain point-in-time adjustments | Correct denominators and contract deliverables |
| Earnings and other events | Filings, issuers, event-data providers | Preserve announcement availability time | Explain event-driven activity |
| Securities lending | Commercial datasets with provider-specific coverage | Borrow fees, utilization, availability | Conditional covering and borrow stress |
| Institutional identity and intent | Generally unavailable from anonymous public tape | Cannot reliably reconstruct from size alone | Must remain unknown |
| Dealer inventory and hedge completion | Generally unavailable comprehensively | Scenario assumptions or specialized data | Conditional hedge estimates |

Relevant sources:
- [Cboe Option Trades](https://datashop.cboe.com/option-trades)
- [Cboe Option Quotes](https://datashop.cboe.com/option-quote-intervals)
- [Cboe Open-Close Volume Summary](https://datashop.cboe.com/cboe-options-open-close-volume-summary)
- [OIC/OCC market-data overview](https://www.optionseducation.org/referencelibrary/market-data)
- [FINRA API documentation](https://developer.finra.org/docs)
- [SEC Form 13F FAQ](https://www.sec.gov/rules-regulations/staff-guidance/division-investment-management-frequently-asked-questions/frequently-asked-questions-about-form-13f)

Cboe’s open-close product describes coverage of its own exchanges, rather than the entire options market. Its current page also announces schema changes effective November 8, 2026. The ingestion layer must version schemas and apply changes by their effective date.

## 5. Shared calculation conventions

All formulas below are proposed unless explicitly attributed to research.

Use separate analysis horizons:

- Intraday: trailing 60 minutes; refresh every five minutes.
- Daily: completed trading session.
- Swing: trailing five sessions, with separate 1-, 5-, and 20-session evaluation.

Never combine these horizons without explicit normalization.

Notation:

- `S`: underlying share price, dollars/share.
- `q`: equity execution size, shares.
- `n`: option contracts.
- `M`: underlying-share exposure per contract for standard contracts.
- `u`: option premium, dollars per quoted unit.
- `delta`: option delta.
- `gamma`: change in delta per $1 underlying move.
- `a`: inferred aggressor sign, +1 buy, -1 sell, 0 unresolved.
- `c`: classification confidence, between 0 and 1.
- `ADV20`: average consolidated daily share volume over the previous 20 completed sessions.
- `Vh`: expected consolidated share volume for the specific analysis horizon.
- `sigma`: daily return volatility estimated using earlier observations.
- `eps`: documented positive floor for numerical stability.

Standard equity options commonly represent 100 shares. Adjusted contracts can have different deliverables. Resolve premium multipliers and underlying exposure from contract reference data; exclude unsupported adjustments from exposure calculations.

Point-in-time requirement:

An observation is usable only when its publication or receipt time is no later than the ranking timestamp. Store event time, report time, receipt time, publication time, and revision time separately.

## 6. Proposed component calculations

### 6.1 Size and unusual activity

Equity executed notional:

`N_stock = q × S`

Standard option gross premium:

`Premium = n × 100 × u`

Gross premium measures premium exchanged, not stock buying demand.

Compare activity with prior observations for the same ticker, time of day, and, for options, comparable expiration and moneyness buckets:

`robust_z(x) = [x − median(history)] / max(1.4826 × MAD(history), eps)`

Where:

`MAD = median(abs(x − median(history)))`

Use log-transformed premium and size when distributions are strongly skewed. Require minimum history; otherwise label the anomaly estimate unavailable.

Intraday relative volume:

`RVOLh = cumulative_volume_today_to_time / mean(prior_same_time_volume)`

Initial candidate rules, subject to validation:

- Size at or above the historical 99th percentile; or
- Robust anomaly score at least 3; and
- Valid quote context and clean trade conditions.

These thresholds do not prove institutional origin.

### 6.2 Aggression and trade direction

For a valid, non-crossed quote immediately preceding an execution:

`mid = (bid + ask) / 2`

Assign a probable buy near the ask and probable sell near the bid, using a configured tolerance. Midpoint executions, stale quotes, auctions, and unresolved complex trades receive no directional sign.

Confidence-weighted signed stock flow:

`Q_stock = Σ(c × a × q)`

Signed dollar flow:

`D_stock = Σ(c × a × q × execution_price)`

Stock imbalance:

`I_stock = Q_stock / max(Σ(c × q), eps)`

Classification coverage:

`coverage = confidently_classified_share_volume / eligible_share_volume`

Report coverage alongside imbalance. A strong imbalance based on a small classified fraction is weak evidence.

For options, classify complex structures at the package level when possible. A leg trading near the ask does not establish the direction of the entire package.

### 6.3 Options structure and delta-equivalent exposure

For a reconstructed package with signed leg quantities:

`DeltaShares_package = Σ(signed_contracts_leg × M_leg × delta_leg)`

A bought call generally contributes positive delta; a bought put generally contributes negative delta. Sold legs reverse those signs.

For trades with inferred package direction:

`Q_options = Σ(c_package × DeltaShares_package)`

Delta-dollar exposure:

`DeltaDollars = S × Q_options`

Source: [OIC delta explanation](https://www.optionseducation.org/advancedconcepts/delta).

This is inferred options exposure expressed in share equivalents. It is not observed stock purchases, an outstanding equity order, or a completed hedge.

Structure handling:

1. Use explicit complex-order identifiers when provided.
2. Otherwise link legs by tightly matched timing, size ratios, underlying, and condition codes.
3. Preserve uncertainty in heuristic links.
4. Compute all legs together.
5. Identify possible stock-option combinations.
6. Exclude unresolved packages from directional exposure; retain their gross activity.

### 6.4 Opening versus closing

For option series `k`:

`ChangeOI_k = OI_next_published_snapshot − OI_prior_snapshot`

Aggregate OI expansion relative to session activity:

`OI_expansion_ratio_k = max(ChangeOI_k, 0) / max(session_volume_k, 1)`

This describes aggregate expansion. It cannot identify which execution opened exposure.

Use direct open/close data where available, with venue coverage displayed. Otherwise report “opening status unknown.”

Never insert the following day’s OI into a prior-day ranking. It becomes available only in a later update.

Source: [OIC explanation of OI and opening/closing](https://www.optionseducation.org/referencelibrary/faq/general-information).

### 6.5 Repetition and persistence

Build event clusters using ticker, structure, direction, and a configured time gap.

For classified events:

`persistence = abs(Σ signed_exposure) / max(Σ abs(signed_exposure), eps)`

Values near one indicate aligned exposure; values near zero indicate offsetting flow.

Time-decayed exposure:

`Q_decay(t) = Σ Q_event × exp[−ln(2) × age / half_life]`

Start with a 60-minute half-life for the intraday model. Estimate alternative half-lives using training data only.

Report event count and concentration in the largest cluster. Repeated prints may come from unrelated participants; do not assign a shared owner without evidence.

### 6.6 Off-exchange and dark-pool context

Off-exchange trading is broader than dark-pool trading. It includes non-ATS activity such as internalization.

For a matched reporting week:

`ATS_share = ATS_share_volume / consolidated_share_volume`

`nonATS_share = nonATS_share_volume / consolidated_share_volume`

`mean_ATS_trade_size = ATS_share_volume / ATS_trade_count`

Venue concentration:

`HHI = Σ(venue_share_of_ATS_volume²)`

Compare these statistics with prior published weeks. Keep them as historical context, without assigning bullish or bearish direction.

A reporting firm or venue is not the beneficial owner. Do not add FINRA aggregate volume to stock tape volume already containing those executions.

Source: [FINRA weekly OTC transparency documentation](https://developer.finra.org/docs).

### 6.7 Displayed liquidity and order-flow imbalance

Static top-of-book imbalance:

`BookImbalance = (bid_size − ask_size) / max(bid_size + ask_size, eps)`

For successive best quotes, define event-level order-flow imbalance:

`e_n = 1[b_n ≥ b_(n−1)] × B_n`
`      − 1[b_n ≤ b_(n−1)] × B_(n−1)`
`      − 1[a_n ≤ a_(n−1)] × A_n`
`      + 1[a_n ≥ a_(n−1)] × A_(n−1)`

Where `b,a` are bid/ask prices and `B,A` are displayed share sizes.

`OFIh = Σ e_n`

Normalize by average displayed depth:

`DepthNormalizedOFI = OFIh / max(mean((B + A)/2), eps)`

Preserve quote-event sequencing and feed coverage. This captures displayed supply/demand changes, including cancellations and replenishment; it does not reveal all hidden orders.

Cont, Kukanov, and Stoikov find a short-interval relationship between OFI and price changes, with sensitivity related to depth. That is empirical motivation, not a guarantee of forward predictability.

Source: [The Price Impact of Order Book Events](https://arxiv.org/abs/1011.6402).

### 6.8 Conditional dealer delta hedging

If a dealer takes the opposite side of customer option exposure and hedges a fraction `h` in the underlying:

`Q_hedge_scenario = h × Q_options`

Evaluate `h = 0, 0.25, 0.50, 1.00`.

These are sensitivity scenarios, not estimated probabilities.

Potential hedge participation:

`HedgeParticipation = Q_hedge_scenario / Vh`

Dollar equivalent:

`HedgeDollars = S × Q_hedge_scenario`

Dealers may offset exposure against existing inventory, other customers, other instruments, or prior hedges. Consequently, this estimate cannot be treated as incremental stock demand without additional evidence.

### 6.9 Gamma and expiry sensitivity

Given an assumed signed dealer position:

`DealerGammaSharesPerDollar = Σ(dealer_contracts × M × gamma)`

For a small underlying change `dS`:

`ChangeHedgeShares ≈ −DealerGammaSharesPerDollar × dS`

Under that assumption, a short-gamma dealer tends to buy into an upward move and sell into a downward move; a long-gamma dealer tends to hedge in the opposite direction.

Calculate sensitivities for underlying changes of ±1%, then reprice for larger moves. Near-expiry gamma can change sharply.

OI alone cannot establish the dealer’s position sign. An OI-based gamma map must show alternative ownership scenarios.

Source: [OIC gamma explanation](https://prd-web.optionseducation.org/advancedconcepts/gamma).

### 6.10 Short crowding and potential covering

`ShortFloatRatio = reported_short_interest / point_in_time_float`

`DaysToCover = reported_short_interest / ADV20`

Hypothetical covering participation:

`CoverParticipation = f × reported_short_interest / (days × ADV20)`

Evaluate explicitly stated covering fractions `f`; do not infer compulsory covering from high short interest.

Borrow fee, availability, utilization, positive stock flow, and event catalysts can provide supporting context.

Short-sale volume measures trading activity. Short interest measures outstanding positions. They are not interchangeable.

Source: [FINRA distinction between short interest and short-sale volume](https://syndication.finra.org/content/short-interest-what-it-what-it-not).

### 6.11 Institutional ownership context

For a comparable manager universe:

`OwnershipChange = Σ(adjusted_current_shares − adjusted_prior_shares) / float`

Use share counts, corporate-action adjustments, and filing availability dates. A dollar-value increase caused by a stock-price rise is not evidence of purchases.

13F changes are slow context, not current flow. Handle amendments, missing managers, confidential treatment, and option holdings separately.

Source: [SEC Form 13F FAQ](https://www.sec.gov/rules-regulations/staff-guidance/division-investment-management-frequently-asked-questions/frequently-asked-questions-about-form-13f).

## 7. Connecting pressure to ticker price

Keep three outputs distinct:

1. Observed stock activity.
2. Inferred options exposure.
3. Conditional additional hedging or covering demand.

Do not mechanically add stock flow and option hedge scenarios. The stock tape may already contain the hedge.

### 7.1 Observable flow participation

`StockParticipation = Q_stock / Vh`

This measures signed classified execution flow relative to expected volume. It does not measure an unexecuted order backlog.

### 7.2 Conditional impact illustration

For a hypothetical incremental parent order of `Q` shares:

`ImpactFraction ≈ Y × sigma × sign(Q) × sqrt(abs(Q)/ADV20)`

`ImpactDollars ≈ S × ImpactFraction`

Fit `Y` by ticker/liquidity regime using appropriate execution data. Do not impose a universal coefficient or use the formula as a validated prediction.

This describes a conditional execution-impact scenario. Inferred option exposure is not automatically an incremental parent order.

### 7.3 Forward forecast model

For each horizon, fit a separate model:

`future_residual_return = intercept`
`  + beta1 × lagged_stock_participation`
`  + beta2 × lagged_normalized_OFI`
`  + beta3 × lagged_options_participation`
`  + beta4 × spread`
`  + beta5 × volatility`
`  + beta6 × event_indicators`
`  + error`

Residual returns remove estimated market and sector effects.

Estimate coefficients only from prior data, use regularization where appropriate, and show out-of-sample prediction intervals. A contemporaneous flow/price relationship does not establish a forward trading edge or causality.

## 8. Worked example — synthetic numbers

Assume:

- Stock price: $50.
- ADV20: 10,000,000 shares.
- Expected 60-minute volume: 2,000,000 shares.
- Classified stock buying: 400,000 shares.
- Classified stock selling: 250,000 shares.
- Option package: buy 5,000 calls with delta 0.60; sell 5,000 calls with delta 0.30.
- Both legs are standard 100-share contracts.
- Package direction is correctly reconstructed.

Stock flow:

`Q_stock = 400,000 − 250,000 = +150,000 shares`

`StockParticipation = 150,000 / 2,000,000 = +7.5%`

Package delta:

`Q_options = 5,000 × 100 × (0.60 − 0.30) = +150,000 share equivalents`

`DeltaDollars = 150,000 × $50 = $7,500,000`

At 50% assumed dealer hedging:

`Q_hedge_scenario = 75,000 shares`

`HedgeParticipation = 75,000 / 2,000,000 = 3.75%`

Do not report 225,000 shares as verified incremental demand. The observed stock buying may already include hedging.

For a separate hypothetical, unexecuted 75,000-share parent order, assume daily volatility of 2% and an illustrative `Y = 0.5`:

`ImpactFraction ≈ 0.5 × 0.02 × sqrt(75,000/10,000,000)`
`               ≈ 0.000866`

That equals approximately 8.66 basis points, or $0.0433 at a $50 share price.

This arithmetic illustrates units and scale. The coefficient, order assumption, and price result are not market estimates.

## 9. Top-50 ticker ranking specification

Interpret “pressure order” as rank order by pressure strength. The system does not submit trades.

### 9.1 Eligible universe

Initial configurable universe:

- U.S.-listed common stocks and ETFs.
- At least 20 completed sessions of usable history.
- Price at least $5.
- ADV20 dollar volume at least $20 million.
- Valid stock trade and quote coverage.
- No unresolved halt or corporate-action mapping problem.

These are design defaults, not optimized thresholds. Rank stocks and ETFs separately in optional views.

### 9.2 Directional features

For the intraday model:

`x_stock = Q_stock / Vh`

`x_options = Q_options / Vh`

`x_book = DepthNormalizedOFI`

Transform each into a signed, capped historical scale:

`g(x) = clip[x / max(prior_60_session_p95(abs(x)), eps), −1, +1]`

Use same-time-of-day historical windows. The scaling history must precede the ranking timestamp.

Starting weights:

- Stock execution flow: 0.45.
- Options delta-equivalent flow: 0.35.
- Order-flow imbalance: 0.20.

`P = 0.45×g(x_stock) + 0.35×g(x_options) + 0.20×g(x_book)`

Weights are research defaults. Correlated features require ablation testing.

Define disagreement:

`Agreement = abs(P) / max(Σ weight×abs(g(x)), eps)`

Define each component’s data-quality score from:

- Coverage.
- Freshness.
- Quote/condition validity.
- Classification or reconstruction quality.

`C = 0.45×C_stock + 0.35×C_options + 0.20×C_book`

A missing component has feature zero and confidence zero. Do not silently redistribute its weight.

Display:

`SignedPressure = 100 × P`

`RankScore = 100 × abs(P) × C × Agreement`

Direction is positive, negative, or mixed/uncertain using a configured dead band, initially `abs(P) < 0.10`.

Confidence is a data-quality measure, not a probability of profit.

### 9.3 Ranking procedure

1. Apply universe and freshness checks.
2. Build point-in-time features for one horizon.
3. Remove candidates with `C < 0.60` or unresolved core data faults.
4. Compute pressure, agreement, and rank score.
5. Sort descending by rank score.
6. Break ties by confidence, then stock dollar liquidity, then ticker.
7. Return up to 50 eligible tickers.
8. Show fewer than 50 when quality requirements are not met.
9. Publish separate positive-pressure and negative-pressure views.

Delayed ownership and ATS data remain context fields. Gamma and covering scenarios remain scenario fields. They do not become observed directional flow.

Until validation succeeds, label the output “experimental pressure ranking.”

## 10. Tool architecture

```text
Licensed feeds + public filings/reference data
                    |
           Raw immutable storage
                    |
     Cleaning, corrections, timestamp alignment
                    |
      Security and contract identity resolution
                    |
       Trade signing and package reconstruction
                    |
       Point-in-time feature store by horizon
                    |
      Quality checks + ranking + scenario engine
                    |
      Top-50 dashboard, exports, research archive
                    |
       Forward-outcome evaluation and monitoring
```

Suggested components:

| Component | Responsibility |
|---|---|
| Ingestion adapters | Stock trades/quotes, option executions, depth, OI, filings, events |
| Reference service | Ticker history, persistent IDs, splits, adjusted contracts |
| Normalization service | Corrections, deduplication, conditions, synchronized clocks |
| Structure engine | Complex-option grouping and uncertainty |
| Feature engine | Flow, anomalies, participation, liquidity, persistence |
| Ranking service | Separate horizon rankings and quality gates |
| Scenario engine | Dealer hedge, gamma, covering, conditional impact |
| Evaluation service | Point-in-time backtests and forward outcomes |
| Dashboard/export | Evidence, freshness, ranking explanations, CSV/JSON |
| Audit archive | Data snapshots, schema versions, model and prompt versions |

Minimum event fields:

`security_id, ticker, contract_id, source, venue, event_time, report_time,
received_time, publication_time, sequence_id, correction_id, condition,
price, size, bid, ask, quote_time, multiplier, delta, gamma,
classification_sign, classification_confidence, package_id`

Ranking output fields:

`rank, ticker, security_type, as_of, horizon, direction, signed_pressure,
rank_score, quality_score, agreement, stock_net_shares,
stock_net_dollars, option_delta_shares, option_delta_dollars,
gross_option_premium, expected_volume, participation,
anomaly_score, persistence, classified_coverage, quote_age,
OI_as_of, ATS_as_of, short_interest_as_of, event_flags,
scenario_low, scenario_high, exclusion_flags, model_version`

Each row should allow the user to inspect its contributing trades and understand why it ranks highly.

API structure:

```text
GET /rankings?as_of=...&horizon=60m&limit=50
GET /tickers/{ticker}/pressure?as_of=...&horizon=60m
GET /tickers/{ticker}/events?start=...&end=...
GET /tickers/{ticker}/scenarios?as_of=...
GET /data-quality?as_of=...
GET /models/{version}/validation
```

Simplified ranking logic:

```python
snapshot = load_only_information_available_at(as_of)
universe = apply_point_in_time_universe(snapshot)

rows = []
for ticker in universe:
    events = clean_and_reconstruct(snapshot[ticker])
    features = compute_features(events, horizon)
    quality = assess_quality(features)

    if quality.core_failure or quality.confidence < 0.60:
        continue

    pressure, agreement = score_direction(features)
    rank_score = 100 * abs(pressure) * quality.confidence * agreement
    rows.append(build_explainable_row(ticker, rank_score, features))

return deterministic_sort(rows)[:50]
```

## 11. Evaluation statistics to calculate

The following must be aggregated before performance claims are justified:

| Statistic | Calculation or method | What it tests |
|---|---|---|
| Forward residual return | Future ticker return less estimated market/sector contribution | Incremental directional information |
| Rank correlation | Spearman correlation of signed pressure with forward residual returns | Ranking usefulness |
| Directional hit rate | Correct-direction observations / resolved observations | Direction accuracy |
| Precision at 50 | Fraction of selected tickers meeting a predeclared outcome | Top-list quality |
| Top-minus-bottom spread | Return difference between positive and negative groups | Cross-sectional separation |
| Turnover | Entries, exits, and rank changes per refresh | Stability and practical costs |
| Coverage | Eligible and classified observations / expected observations | Reliability |
| Latency | Receipt time minus event time | Timeliness |
| Calibration | Observed outcomes against predicted probabilities, if later modeled | Probability accuracy |
| Cost-adjusted performance | Returns after spread, slippage, fees, borrow costs | Economic usefulness |
| Drawdown and tail losses | Chronological strategy-level outcomes | Risk |
| Ablation | Compare stock-only, options-only, OFI-only, combined models | Incremental component value |

Validation requirements:

- Use chronological training, validation, and untouched test periods.
- Purge overlapping labels and apply an embargo appropriate to the horizon.
- Preserve delisted securities and historical universe membership.
- Replay data using original availability times, rather than later revisions.
- Cluster uncertainty estimates by trading day.
- Include earnings, high-volatility periods, and liquidity regimes.
- Account for multiple model/threshold trials.
- Compare with price momentum, RVOL, liquidity, and random eligible selections.
- Evaluate all signals, including failures; selected promotional examples are insufficient.
- Separate stock-price accuracy from option-strategy profit.
- Run forward paper monitoring before considering execution integration.

The claim that pressure precedes price requires showing incremental predictive value after existing price movement, events, and liquidity are controlled for.

## 12. Recommended implementation sequence

1. Build daily stock-flow and options-exposure features with transparent data quality.
2. Add structure reconstruction and opening/closing information where coverage supports it.
3. Add synchronized OFI and intraday ranking.
4. Add delayed ATS, 13F, short-interest, and lending context.
5. Add clearly labeled hedge and impact scenarios.
6. Validate ranking behavior and freeze a tested model version.
7. Publish the top-50 dashboard with source timestamps and event-level explanations.

Acceptance criteria:

- Identical snapshot and model version reproduce the same ranking.
- Cancelled/corrected trades do not inflate exposure.
- Spread legs do not become independent bullish or bearish bets.
- Missing data lowers confidence.
- Late-reported activity is not represented as new live execution demand.
- Future OI and filings do not leak into earlier rankings.
- Adjusted contracts use supported deliverables.
- Rankings show fewer than 50 when necessary.
- Every score is traceable to inputs and assumptions.

## 13. References and access notes

All sources were reviewed through available web retrieval or indexed excerpts on October 11, 2026. Commercial datasets were not purchased.

### TheoTrade descriptions and examples

1. [Requested Ghost Prints Weekly Signals sales page — inaccessible](https://orders.theotrade.com/products/ghost-prints-weekly-signals)
2. [TheoTrade product descriptions](https://go.theotrade.com/our-products/)
3. [Ghost Prints promotional landing page](https://explore.theotrade.com/ghost-prints-landing/)
4. [Brandon Chapman and Ghost Prints methodology](https://theotrade.com/brandon-chapman/)
5. [GLD options-spread interpretation example](https://theotrade.com/3-ways-to-trade-gold-ghost-prints/)
6. [HTZ call-activity and concentration example](https://theotrade.com/the-htz-time-bomb/)
7. [TheoTrade trading rooms and Weekly Signals listing](https://theotrade.com/trading-rooms/)

These describe the seller’s ideas and selected examples; they are not independent performance verification.

### Market data and institutional disclosures

8. [Cboe Option Trades](https://datashop.cboe.com/option-trades)
9. [Cboe Option Quotes](https://datashop.cboe.com/option-quote-intervals)
10. [Cboe Open-Close Volume Summary](https://datashop.cboe.com/cboe-options-open-close-volume-summary)
11. [FINRA Developer documentation](https://developer.finra.org/docs)
12. [FINRA dataset catalog](https://developer.finra.org/catalog)
13. [FINRA OTC transparency API file specification](https://www.finra.org/sites/default/files/OTC-Transparency-Data-File-Download-API-v04.pdf)
14. [FINRA short-interest versus short-sale-volume explanation](https://syndication.finra.org/content/short-interest-what-it-what-it-not)
15. [SEC Form 13F FAQ](https://www.sec.gov/rules-regulations/staff-guidance/division-investment-management-frequently-asked-questions/frequently-asked-questions-about-form-13f)

### Options mechanics and market-impact research

16. [OIC/OCC market-data overview](https://www.optionseducation.org/referencelibrary/market-data)
17. [OIC delta](https://www.optionseducation.org/advancedconcepts/delta)
18. [OIC gamma](https://prd-web.optionseducation.org/advancedconcepts/gamma)
19. [OIC open-interest and opening/closing FAQ](https://www.optionseducation.org/referencelibrary/faq/general-information)
20. [Cont, Kukanov, and Stoikov: The Price Impact of Order Book Events](https://arxiv.org/abs/1011.6402)
21. [Cont, Cucuringu, and Zhang: Cross-Impact of Order Flow Imbalance in Equity Markets](https://arxiv.org/abs/2112.13213)

<!--
HIDDEN DOCUMENT AND PROMPT HISTORY
This section is hidden in normal Markdown rendering but visible in source.
It is version metadata, not secure or encrypted storage.

Document filename: ghost-prints-institutional-pressure-analysis-v1.0.0.md
Document version: 1.0.0
Prompt version: 1.0.0
Created: 2026-10-11
Previous version: none
Changes: Initial explanation, component formulas, data inventory,
conditional impact scenarios, top-50 ranking design, evaluation plan,
references, and source-access limitations.

ORIGINAL PROMPT — VERSION 0.0.0

Create an MD document explaining ghost print that you can download. Read [https\://orders.theotrade.com/products/ghost-prints-weekly-signals?utm_source=google&utm_medium=youtube&utm_campaign=GPW_YT_AD3&utm_term={{adset.name}}&utm_content={{ad.name}}&cmc_adid=ga_794358173932_23299280763&wickedsource=google&wickedid=&wickedid=794358173932&wv=3.1&gad_source=2&gad_campaignid=23299280763&wbraid=ClkKCAjwxKfWBhAuEkkAbJWkrK3ZRvzGjr-BOrkoNyY5rxabbuXgCEMC6xMPs3VUVwIbdm0MYd8eeELup-q_J6o21ch6ttiSY38w6aUIBqwx-axuW9gxGgJqig]\(https\://orders.theotrade.com/products/ghost-prints-weekly-signals?utm_source=google&utm_medium=youtube&utm_campaign=GPW_YT_AD3&utm_term={{adset.name}}&utm_content={{ad.name}}&cmc_adid=ga_794358173932_23299280763&wickedsource=google&wickedid=&wickedid=794358173932&wv=3.1&gad_source=2&gad_campaignid=23299280763&wbraid=ClkKCAjwxKfWBhAuEkkAbJWkrK3ZRvzGjr-BOrkoNyY5rxabbuXgCEMC6xMPs3VUVwIbdm0MYd8eeELup-q_J6o21ch6ttiSY38w6aUIBqwx-axuW9gxGgJqig) then add all the references links to the document. Examine and create proposed calculations for each section of components of the ideas presented for the market tracking of large institutions. Identify statistics that currently exist or need to be aggregated to examine the evaluation and identify how each data affects what part of the market to show the amount and volume (the pressure) that will affect individual ticker price. Create a structure for an analysis tool that identify the top 50 tickers that have an pressure order based on the calculations created by the analysis. In hidden section version this document and show the prompt and the original prompt and version the prompt and put the version on the document name.

OPERATIONAL PROMPT — VERSION 1.0.0

Create ghost-prints-institutional-pressure-analysis-v1.0.0.md.
Read the requested TheoTrade page when accessible; record access failures.
Use related first-party TheoTrade descriptions and primary market-data,
regulatory, and research sources to support the explanation.
Distinguish seller claims, observed data, inferred exposure, and assumptions.
For each component, specify inputs, units, formulas, availability,
aggregation requirements, price-transmission mechanism, uncertainty,
and evaluation criteria.
Design reproducible, horizon-specific top-50 pressure rankings with
quality gates, deterministic ordering, explanations, and audit history.
Include synthetic arithmetic examples and conditional impact scenarios.
Do not invent current rankings, institutional identities, proprietary
formulas, verified trading outcomes, or guaranteed price effects.
Include every reference used and disclose inaccessible-page link gaps.
Preserve the original prompt and this operational prompt in an HTML
comment with document and prompt versions.
-->


##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

Until the lion learns to write, every story will glorify the hunter. <br/>
**- African Proverb** <br/>

##

The difference between humans and animals is that animals never allow a fool to lead the pack. <br/>
**- Winston Churchill** <br/>

##

We judge others by their worst moments; ourselves by our best intentions. <br/>
**- Pyodor Dostoevsky** <br/>

##

I was waiting for something extraordinary to happen,
but as the years drifted past,
nothing ever did unless I caused it. <br/>
**- Charles Bukowski** <br/>

##

A man who fears suffering is already suffering from what he fears. <br/>
**- Montaigne** <br/>

##