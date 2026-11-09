# U.S. Market Rates, Federal Reserve Policy, and Precious Metals

**Version:** 1.0  
**As-of date:** 2026-09-20  
**Scope:** United States; nominal and real interest rates, bonds, equities, inflation, the dollar, gold, and silver  
**Purpose:** Research and education—not investment, legal, accounting, or tax advice

## Executive summary

The Federal Reserve directly **sets or administers only a small group of short-term policy rates and facilities**. It does not set Treasury yields, mortgage rates, corporate-bond yields, equity prices, or precious-metal prices. Those are market prices, but Fed policy affects them through expected future overnight rates, liquidity, inflation expectations, risk premia, credit conditions, and the U.S. dollar.

The most useful simplified chain is:

> FOMC decision and communication → expected path of overnight rates and the Fed balance sheet → Treasury curve, real yields, term premium, dollar, and credit spreads → borrowing costs and discount rates → spending, employment, profits, inflation, and asset prices.

For gold, the most important rate is often a **real yield**, not the nominal federal-funds rate. Higher real yields increase the opportunity cost of holding a non-yielding asset and are therefore frequently a headwind for gold; lower or negative real yields are frequently supportive. The dollar, risk aversion, official-sector purchases, fiscal credibility, liquidity, and physical supply and demand can overwhelm that relationship. Silver shares gold's monetary characteristics but also has substantial industrial exposure, making it more cyclical and usually more volatile.

Relationships in this handbook are mechanisms and tendencies, not trading rules. Markets react to **surprises relative to expectations**, and the sign and strength of correlations change across regimes.

## 1. What the Fed sets—and what it does not

### 1.1 Current policy snapshot

As of this document's date, the [September 16, 2026 FOMC statement](https://www.federalreserve.gov/newsevents/pressreleases/monetary20260916a.htm) set the target range for the federal funds rate at **3.75%–4.00%**. The accompanying [implementation note](https://www.federalreserve.gov/newsevents/pressreleases/monetary20260916a1.htm) specified, effective September 17, 2026:

| Instrument | Rate or setting | Who determines it? | Role |
|---|---:|---|---|
| Federal-funds target range | 3.75%–4.00% | FOMC | Announced policy objective for overnight federal-funds trading |
| Interest on reserve balances (IORB) | 3.90% | Federal Reserve Board | Principal administered rate supporting control of overnight rates |
| Standing overnight repo facility rate | 4.00% | FOMC/NY Fed implementation | Backstop source of secured overnight funding |
| Overnight reverse-repo offering rate | 3.75% | FOMC/NY Fed implementation | Investment option that helps support overnight-rate control |
| Primary credit rate | 4.00% | Reserve Banks, subject to Board approval | Discount-window rate for generally sound depository institutions |

This is a dated snapshot, not a permanent table. Verify every current setting from the latest [FOMC statement and implementation note](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm).

### 1.2 Administered, effective, market, and calculated rates

| Type | Examples | Meaning |
|---|---|---|
| **Target** | Federal-funds target range | Policy objective announced by the FOMC; not a transaction rate |
| **Administered** | IORB, ON RRP offering rate, standing repo rate, primary credit rate | Rates explicitly set by a Federal Reserve body |
| **Effective/transaction-based** | EFFR, OBFR, SOFR, TGCR, BGCR | Statistics calculated from eligible market transactions |
| **Market yield** | Treasury, TIPS, municipal, corporate, mortgage, swap yields | Prices determined in markets; affected but not mechanically set by the Fed |
| **Market-implied** | Fed-funds futures path, OIS path, breakeven inflation, forward rates | Calculations from traded prices; include risk premia and technical effects |
| **Model-estimated** | ACM term premium, Wu–Xia shadow rate, neutral rate estimates | Outputs that depend on model assumptions and may be revised |
| **Realized macroeconomic rate** | CPI or PCE inflation rate | Calculated change in a published price index, not an interest rate |

### 1.3 Key overnight reference rates

- **EFFR — Effective Federal Funds Rate:** volume-weighted median of eligible overnight, unsecured federal-funds transactions reported on Form FR 2420. It is the rate the FOMC seeks to keep within its target range.
- **OBFR — Overnight Bank Funding Rate:** broader unsecured measure that adds certain Eurodollar and domestic-deposit transactions to federal-funds trades.
- **SOFR — Secured Overnight Financing Rate:** broad measure of the cost of overnight borrowing collateralized by Treasury securities. It is based on repo transactions and is not the same as the unsecured EFFR.
- **TGCR/BGCR:** progressively broader Treasury general-collateral repo measures. SOFR is broader still.
- **Prime rate:** a bank-posted reference rate for some loans. It is not set by the Fed, although banks often change it after FOMC moves.

The [New York Fed reference-rates portal](https://www.newyorkfed.org/markets/reference-rates) provides definitions, current observations, historical searches, volumes, percentiles, and methodology.

## 2. How policy reaches market rates

### 2.1 The expected-path principle

A longer-maturity nominal Treasury yield can be decomposed conceptually as:

```text
n-year nominal yield
≈ average expected future overnight nominal rates over n years
  + term premium
```

And an expected nominal short rate can be decomposed as:

```text
expected nominal short rate
≈ expected real short rate + expected inflation
```

Thus:

```text
n-year nominal yield
≈ expected average real short rate
  + expected average inflation
  + term premium
```

The **term premium** is compensation for duration, inflation, and interest-rate uncertainty, net of hedging and demand effects. It is not observed directly. The [New York Fed's ACM estimates](https://www.newyorkfed.org/research/data_indicators/term-premia-tabs#/overview) are one model, not ground truth.

### 2.2 Why long yields can move opposite to a Fed decision

A rate increase can be followed by a falling 10-year yield if investors conclude that tighter policy will reduce future inflation and growth enough to require later cuts. A rate cut can be followed by a rising 10-year yield if it increases inflation or fiscal-risk concerns. The decision matters less than the decision **relative to what was already priced**.

Useful event-study surprise:

```text
Policy surprise = announced policy path − path priced immediately before announcement
```

For research, use narrow intraday windows around the announcement to reduce contamination from other news. Daily or monthly correlations cannot by themselves prove causation.

### 2.3 Balance-sheet policy

- **QE:** Fed purchases increase demand for longer-duration securities, add reserves, and generally seek to lower term premia and ease broader financial conditions.
- **QT:** runoff reduces Fed holdings and may place upward pressure on term premia or liquidity premia, although the effect depends on Treasury issuance, reserve demand, regulation, and private demand.
- **Forward guidance:** changes the expected path of policy rates even when the current rate does not move.
- **Liquidity facilities:** can compress stress spreads without representing a general easing of the policy stance.

Track assets and liabilities in the Fed's [H.4.1 release](https://www.federalreserve.gov/releases/h41/) and downloadable series in [FRED](https://fred.stlouisfed.org/categories/32215).

## 3. Formula handbook

Rates in formulas should be expressed as decimals unless stated otherwise.

### 3.1 Inflation

Year-over-year inflation from a price index (I):

```text
π(t, 12m) = [I(t) / I(t−12) − 1] × 100%
```

Annualized monthly inflation:

```text
πannualized = {[I(t) / I(t−1)]^12 − 1} × 100%
```

Do not multiply a volatile one-month rate by 12 when precision matters; compound it.

### 3.2 Nominal and real rates: Fisher relation

Exact:

```text
1 + nominal rate = (1 + real rate)(1 + expected inflation)
real rate = (1 + nominal rate)/(1 + expected inflation) − 1
```

Approximation for moderate rates:

```text
real rate ≈ nominal rate − expected inflation
```

An ex-ante real rate uses expected inflation; an ex-post real rate uses realized inflation. They answer different questions.

### 3.3 TIPS breakeven inflation

```text
n-year breakeven inflation
= n-year nominal Treasury yield − n-year TIPS real yield
```

Breakeven inflation is **not a pure forecast**. More completely:

```text
breakeven
≈ expected inflation + inflation-risk premium
  − TIPS liquidity premium + technical/option effects
```

Use the official [nominal Treasury curve](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) and [real TIPS curve](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_real_yield_curve), or ready-made FRED series such as [T5YIE](https://fred.stlouisfed.org/series/T5YIE) and [T10YIE](https://fred.stlouisfed.org/series/T10YIE).

### 3.4 Bond pricing

For a fixed-rate bond with coupon cash flow (C), face value (F), yield per period (y), and (n) periods:

```text
Price = Σ[t=1…n] C/(1+y)^t + F/(1+y)^n
```

Price and yield move inversely because a higher discount rate reduces the present value of fixed cash flows.

Approximate price sensitivity:

```text
ΔP/P ≈ −Modified Duration × Δy
       + 0.5 × Convexity × (Δy)^2
```

Current yield:

```text
Current yield = annual coupon / market price
```

Current yield is not yield to maturity because it ignores capital gain or loss, reinvestment, and time to maturity.

### 3.5 Zero rates and forward rates

For annual compounding, the implied forward rate from year (m) to year (n):

```text
(1 + f[m,n])^(n−m) = (1 + z[n])^n / (1 + z[m])^m
```

where (z[k]) is the k-year zero-coupon yield. Forward rates contain expected future short rates **plus term premia**.

### 3.6 Yield-curve spreads

```text
10y–2y spread = 10-year Treasury yield − 2-year Treasury yield
10y–3m spread = 10-year Treasury yield − 3-month Treasury yield
```

An inversion often reflects expectations of future easing and has historically preceded recessions, but timing is variable and the signal can be distorted by term premia and asset purchases. Data: [10y–2y](https://fred.stlouisfed.org/series/T10Y2Y) and [10y–3m](https://fred.stlouisfed.org/series/T10Y3M).

### 3.7 Credit and mortgage rates

```text
Corporate yield = matched Treasury yield + credit spread
```

```text
Mortgage rate ≈ benchmark Treasury or swap rate
                + MBS option/convexity spread
                + credit, servicing, guarantee, and originator margins
```

Credit spreads can widen so much in a crisis that private borrowing costs rise even while Treasury yields and the policy rate fall.

### 3.8 Equity valuation

Discounted cash flow:

```text
Equity value = Σ[t=1…∞] expected free cash flow(t)/(1+k[e])^t
```

Gordon growth model:

```text
Price = next-period dividend / (cost of equity − perpetual growth)
```

CAPM-style required return:

```text
k[e] = risk-free rate + beta × equity-risk premium
```

Equity risk premium proxy:

```text
ERP ≈ expected equity return − Treasury yield
```

Earnings yield:

```text
E/P = trailing or forward earnings per share / share price
```

Higher real yields usually reduce present values, especially for long-duration growth stocks, but rates may rise because growth and earnings expectations improve. That cash-flow channel can offset the valuation channel.

### 3.9 Foreign exchange

Covered interest parity, simplified:

```text
Forward FX / Spot FX ≈ (1 + domestic rate)/(1 + foreign rate)
```

An unexpected increase in the expected U.S. rate path relative to foreign paths often supports the dollar in the short run. Hedging demand, safe-haven flows, fiscal risk, and relative growth can reverse or weaken this tendency. Track the Fed's [H.10 exchange-rate release](https://www.federalreserve.gov/releases/h10/) or [Broad Dollar Index](https://fred.stlouisfed.org/series/DTWEXBGS).

### 3.10 Gold, silver, and real prices

```text
Real gold price index = nominal gold price index / CPI index × 100
Real silver price index = nominal silver price index / CPI index × 100
Gold–silver ratio = gold price per troy ounce / silver price per troy ounce
```

Gold and silver have no contractual coupon. A useful conceptual model is:

```text
Expected metal return
≈ change in scarcity/convenience value
  + currency effect
  + crisis/insurance value
  − real opportunity cost
  − storage, insurance, and financing cost
```

This is an organizing identity, not a single accepted pricing equation.

## 4. Relationship map

| Shock, all else equal | Nominal bonds | Equities | U.S. dollar | Gold | Silver | Important qualification |
|---|---|---|---|---|---|---|
| Hawkish policy surprise | Yields usually rise; prices fall | Valuations usually fall | Often strengthens | Often weakens | Often weakens more | Growth fears or crisis hedging can reverse moves |
| Dovish policy surprise | Yields usually fall; prices rise | Valuations usually rise | Often weakens | Often strengthens | Can strengthen more | If the cut signals severe recession, risky assets can fall |
| Higher expected inflation | Nominal yields/breakevens tend to rise | Mixed; margin and discount-rate pressure | Regime-dependent | Often supportive | Often supportive | If Fed response drives real yields higher, metals can fall |
| Higher real yields | TIPS prices fall | Long-duration equities pressured | Often supportive | Usually a headwind | Usually a headwind | Safe-haven or supply shocks can dominate |
| Wider credit spreads | Treasuries may rally; corporate bonds fall | Usually negative | Dollar may gain in global stress | Mixed-to-positive after liquidity phase | Often negative initially | Forced selling can hit gold in the first phase |
| Stronger growth/productivity | Real yields may rise | Earnings improve | Often strengthens | Mixed/negative | Industrial demand can help | Inflation and Fed reaction determine the net effect |
| Fiscal-risk/term-premium shock | Long yields rise; bond prices fall | Discount rates rise | Mixed | Often supportive if credibility erodes | Often supportive but volatile | A stronger dollar can offset metal gains in USD |
| QE/liquidity easing | Term premia often fall | Usually supportive | Often weaker at margin | Often supportive | Often supportive | Effect depends on expectations and economic regime |

## 5. Bonds, inflation, and rates

### 5.1 Nominal Treasuries

Nominal Treasury holders face real-rate risk, expected-inflation risk, inflation-risk-premium risk, term-premium risk, and supply/demand risk. Bills are dominated by the near-term policy path; long bonds are much more sensitive to long-run inflation, real-growth expectations, term premia, duration supply, and structural demand.

### 5.2 TIPS

TIPS principal adjusts with the CPI-U index subject to security terms. Their quoted yield is a market real yield. A TIPS yield is not a risk-free forecast of the future real policy rate: it also embeds liquidity, taxation, indexation-lag, and market-technical effects.

### 5.3 Inflation measures

- **CPI:** household out-of-pocket perspective with fixed-basket features; produced by BLS.
- **PCE price index:** broader expenditure coverage, chain weighting, and substitution; produced by BEA and used by the FOMC for its 2% longer-run inflation goal.
- **Core indexes:** exclude food and energy; useful for trend analysis but do not represent a household's complete cost of living.
- **Median/trimmed-mean indexes:** reduce the influence of extreme component moves; useful complements, not replacements.
- **Breakevens:** market compensation for inflation plus risk and liquidity effects.
- **Surveys/models:** useful independent checks but can differ by population and assumptions.

Official does not mean “the one true personal inflation rate.” CPI and PCE answer defined statistical questions, while an individual household has different spending weights.

### 5.4 “Shadow” measures: do not mix three different ideas

1. **Shadow policy rate:** a model estimate of the policy stance near the effective lower bound. It can become negative to summarize the effects of forward guidance and asset purchases. The [Atlanta Fed's Wu–Xia series](https://www.atlantafed.org/research-and-data/data/wu-xia-shadow-federal-funds-rate) is a prominent example. Updates were suspended after March 2022 because, away from the lower bound, the model-implied rate is generally close to the effective federal-funds rate.
2. **Model-estimated term premium or neutral rate:** another latent quantity, but not a shadow policy rate. Models can disagree and histories may be revised.
3. **Private alternative inflation series sometimes called “shadow inflation”:** these are not government statistics or shadow policy rates. Evaluate their published weights, substitution assumptions, quality adjustments, housing treatment, revision policy, and replicability before use. Compare them with [BLS methods](https://www.bls.gov/opub/hom/cpi/) and real-time vintages in [ALFRED](https://alfred.stlouisfed.org/).

Never splice these concepts into one series without clear labeling.

## 6. Equities and related assets

### 6.1 Two competing equity channels

- **Discount-rate channel:** higher risk-free real rates raise the cost of capital and lower the present value of distant cash flows.
- **Cash-flow channel:** rates may rise because expected growth, employment, and profits are stronger.

That is why “rates up, stocks down” is not a law. A policy surprise is more likely to isolate the discount-rate effect than a gradual rise driven by better growth.

### 6.2 Style and sector sensitivity

- Long-duration growth companies are typically more sensitive to real yields.
- Banks may benefit from a steeper curve and better asset yields, but rapid hikes can create deposit flight, securities losses, credit deterioration, and funding stress.
- Utilities, real estate, and other bond-like sectors are often rate-sensitive.
- Commodity producers depend on both discount rates and the underlying commodity cycle.
- Highly leveraged firms are sensitive to refinancing rates and credit spreads, not only Treasury yields.

### 6.3 Housing and credit

Mortgage rates can remain high after Fed cuts if long Treasury yields, MBS spreads, or rate volatility stay elevated. Conversely, markets may lower mortgage rates before the first cut if expected easing is already priced.

Track [Freddie Mac's Primary Mortgage Market Survey](https://www.freddiemac.com/pmms), bank loan standards in the Fed's [Senior Loan Officer Opinion Survey](https://www.federalreserve.gov/data/sloos.htm), and household credit at the [New York Fed](https://www.newyorkfed.org/microeconomics/hhdc).

## 7. Gold and silver

### 7.1 Gold transmission channels

1. **Real-yield/opportunity-cost channel:** gold pays no coupon. Rising real yields make Treasury inflation protection more attractive; falling real yields reduce that opportunity cost.
2. **Dollar channel:** because gold is commonly quoted in dollars, dollar appreciation tends to weigh on the dollar gold price, all else equal.
3. **Inflation and credibility channel:** persistent inflation, fiscal-monetary credibility concerns, or unanchored expectations can increase demand for gold. Merely high current inflation is insufficient if policy pushes real yields sharply higher.
4. **Risk and liquidity channel:** geopolitical or financial stress may lift safe-haven demand. In a dash for cash, gold can initially fall as investors sell liquid assets, then recover as liquidity support expands.
5. **Official-sector channel:** central-bank reserve allocation and purchases can be material and need not respond to U.S. real yields on the same horizon as private investors.
6. **Physical and positioning channels:** mine supply, recycling, jewelry demand, ETF flows, futures positioning, lease rates, and financing conditions matter.

A more useful empirical specification than a two-variable correlation is:

```text
Δln(GoldUSD)t = α
             + β1 Δ(10y real yield)t
             + β2 Δln(broad dollar)t
             + β3 Δ(breakeven inflation)t
             + β4 Δ(risk measure)t
             + β5 official/ETF-flow measure(t)
             + εt
```

Expected signs are often (β1<0), (β2<0), and (β4>0), but estimates are sample- and regime-dependent.

### 7.2 Why inflation alone does not explain gold

Suppose nominal yields rise from 3% to 6% while expected inflation rises from 2% to 3%. The approximate real yield rises from 1% to 3%, increasing gold's opportunity cost even though inflation is higher. Conversely, inflation can fall while gold rises if nominal yields fall even faster, the dollar weakens, or crisis demand increases.

### 7.3 Silver transmission channels

Silver inherits gold's real-yield, dollar, and monetary-demand channels, but also depends on industrial production, electronics, solar demand, substitution, mine by-product supply, recycling, and inventories. Consequences:

- In reflationary growth, silver may outperform gold as both monetary and industrial demand rise.
- In recession or acute deleveraging, silver may underperform because industrial expectations fall and market liquidity is thinner.
- The gold–silver ratio often rises in risk-off or deflationary conditions and falls in strong cyclical/metals rallies, but it has no fixed fair value.

### 7.4 Data cautions for metals

- Benchmark spot prices, futures settlements, ETF net asset values, and retail coin prices are different data.
- Futures prices include financing, storage, convenience yield, and contract-specific delivery terms.
- “Paper” positioning should not be treated as physical demand without reconciliation.
- Central-bank gold data can be delayed or revised; reported official holdings and estimated purchases are different series.

## 8. Additional connected relationships

### 8.1 Natural rate and policy stance

```text
Real policy stance gap ≈ ex-ante real policy rate − neutral real rate (r*)
```

Positive suggests restraint and negative suggests accommodation, but (r^*) is unobservable and model-dependent. Use estimates as a range, not a precise switch.

### 8.2 Taylor-rule benchmark

One textbook form is:

```text
i = r* + π + a(π − π*) + b(output gap)
```

where (i) is the nominal policy rate, (π) inflation, (π^*) the target, and (a,b) response coefficients. A Taylor rule is a benchmark, not the Fed's mechanical operating rule.

### 8.3 Quantity equation

```text
M × V = P × Y
```

Money times velocity equals the price level times real output by accounting identity. It does not by itself identify causation; velocity and money demand can change substantially.

### 8.4 Bank margins and deposit beta

```text
Net interest margin = net interest income / average earning assets
Deposit beta = change in deposit rate / change in policy or benchmark rate
```

Rising rates can initially lift asset yields faster than deposit costs, then compress margins as deposits reprice or leave. Unrealized fixed-income losses also grow when yields rise.

### 8.5 Government finance and term premium

```text
Approximate interest expense = average effective debt rate × debt stock
```

Actual expense reprices gradually according to maturity, inflation-linked debt, and new borrowing. Larger expected issuance can raise term premia, but the effect depends on demand, maturity composition, Fed holdings, regulation, and the macro outlook.

### 8.6 Financial-conditions feedback

Equities, credit spreads, mortgage rates, the dollar, and volatility form financial conditions. If markets ease aggressively in anticipation of cuts, that easing can support demand and alter the later policy path. Causality therefore runs both ways.

## 9. Historical evolution by year and period

### 1913 — Federal Reserve Act

The Federal Reserve System was created. Early implementation relied on discount rates, reserve requirements, and gold-standard constraints rather than today's explicit federal-funds target range.

### 1933–1934 — Departure from domestic gold convertibility and gold revaluation

The United States suspended domestic gold convertibility and changed the statutory gold price. Interest-rate policy was no longer required to defend domestic convertibility in the same way, though international arrangements and gold remained important.

### 1942–1951 — Treasury yield pegs

During and after World War II, the Fed supported caps on Treasury yields to facilitate government finance. Inflation pressure exposed the conflict between debt-management support and price stability.

### 1951 — Treasury–Federal Reserve Accord

The Accord ended the wartime commitment to peg government-security yields and restored greater monetary-policy independence. See the Fed's study, [“Targeting the Yield Curve: The Experience of the Federal Reserve, 1942–51”](https://www.federalreserve.gov/monetarypolicy/files/FOMC20030618memo01.pdf).

### 1971 — Closing of the gold window

The United States ended official dollar-to-gold convertibility for foreign monetary authorities. Gold increasingly traded as a market-priced asset rather than the anchor of Bretton Woods parity.

### 1979–1982 — Volcker reserve-targeting period

The Fed emphasized nonborrowed-reserve procedures to constrain money and credit growth. The federal-funds rate became highly volatile, nominal yields reached very high levels, inflation later declined, and real rates rose. The procedure was discontinued in 1982.

### 1987–1993 — Growing focus on the funds rate

As relationships between monetary aggregates and economic activity became less stable, policy increasingly centered on an interest-rate objective, though the intended target was not yet announced immediately.

### 1994 — Immediate announcement of policy actions

The FOMC began announcing its federal-funds-rate decisions after meetings. This made the target more transparent and shifted market attention toward the expected path conveyed by statements and later communications.

### 2001–2003 — Recession, easing, and low-rate concerns

The Fed cut the policy rate substantially after the technology bust, recession, and 2001 shocks. The period sharpened debate about deflation risk, housing credit, and how long low policy rates affect leverage and asset prices.

### 2004–2006 — “Measured pace” tightening

The FOMC raised the funds-rate target in a long sequence of quarter-point steps. Long yields rose less than some expected, illustrating that long rates depend on global saving, inflation credibility, and term premia as well as the current policy rate.

### 2007–2008 — Financial crisis and the effective lower bound

The Fed cut rates rapidly, introduced liquidity facilities, and in December 2008 adopted a 0%–0.25% target range. Distress caused private credit spreads to widen even as Treasury and policy rates fell.

### October 2008 — Interest on reserve balances

Congress accelerated authority for the Fed to pay interest on reserves. This allowed control of overnight rates even with abundant reserves and ultimately became central to the floor-style implementation framework. See the Fed's [IORB FAQ](https://www.federalreserve.gov/monetarypolicy/iorb-faqs.htm).

### 2008–2014 — Large-scale asset purchases

With the policy rate near zero, the Fed used Treasury and agency-MBS purchases plus forward guidance to lower longer-term rates and ease financial conditions. Shadow policy rates are most relevant in periods like this because the observed rate cannot summarize unconventional accommodation.

### 2013 — Taper tantrum

Expectations of slower asset purchases raised longer-term yields before any increase in the policy rate. This is a clear example of communication and term-premium effects moving market rates independently of the current target.

### 2015 — Liftoff

The FOMC raised its target range for the first time since 2006, using IORB and overnight reverse repos to lift money-market rates while reserves remained abundant.

### 2017–2019 — Balance-sheet normalization and repo stress

The Fed reduced securities holdings under runoff caps. In September 2019, repo rates spiked amid reserve distribution, Treasury settlement, tax-payment, and balance-sheet constraints. The Fed added reserves and repo operations, illustrating that market plumbing can move overnight secured rates without a change in the desired macro stance.

### 2020 — Pandemic shock

The FOMC returned the target to 0%–0.25%, restarted large-scale purchases, and created emergency facilities. Treasury yields and equities initially fell in the dash for liquidity; subsequent policy support, fiscal measures, and reopening expectations altered the path of bonds, equities, the dollar, and metals.

### 2021 — Inflation and expected tightening

Inflation rose and markets began bringing forward the expected rate path. Breakevens, real yields, nominal yields, and equities did not move in lockstep because growth, inflation persistence, and policy expectations changed at different times.

### 2022 — Rapid tightening and QT

The Fed raised the target range rapidly and began balance-sheet runoff. Real yields increased sharply, pressuring long-duration bonds and rate-sensitive equities. Dollar strength and higher real opportunity costs were major headwinds for dollar-priced metals during parts of the year, despite high inflation.

### 2023 — Restrictive policy and regional-bank stress

Policy rates rose further. Rapid prior tightening exposed duration losses and funding vulnerabilities at some banks. Emergency liquidity could address financial stability while the target rate remained focused on inflation—a reminder that liquidity policy and monetary stance are related but not identical.

### 2024–2025 — Disinflation, easing expectations, and path repricing

Markets repeatedly repriced the timing and scale of cuts as inflation and labor data changed. This period illustrates why the two-year yield and futures-implied path can move before, and sometimes more than, the current policy rate.

### 2026 — Current ample-reserves framework

As of September 20, the FOMC target is 3.75%–4.00%, IORB is 3.90%, the standing repo rate is 4.00%, the ON RRP offering rate is 3.75%, and the primary credit rate is 4.00%. The Fed continues to implement policy with administered rates, open-market operations as needed, and an ample-reserves framework. These settings must be refreshed after each FOMC decision.

## 10. Data-source and verification directory

### 10.1 Federal Reserve policy and money markets

| Item | Primary source | Useful series or note |
|---|---|---|
| FOMC decisions, minutes, projections | [Federal Reserve FOMC calendars](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm) | Read both statement and implementation note |
| Policy tools and operations | [Federal Reserve policy tools](https://www.federalreserve.gov/monetarypolicy/policytools.htm) | IORB, discount window, reserve requirements, OMOs |
| EFFR, OBFR, SOFR, TGCR, BGCR | [New York Fed reference rates](https://www.newyorkfed.org/markets/reference-rates) | Official methodology, transaction volumes, percentiles |
| Daily EFFR | [FRED: DFF](https://fred.stlouisfed.org/series/DFF) | Percent, daily |
| IORB | [FRED: IORB](https://fred.stlouisfed.org/series/IORB) | Administered rate |
| SOFR | [FRED: SOFR](https://fred.stlouisfed.org/series/SOFR) | Secured overnight rate |
| Fed assets and reserves | [H.4.1](https://www.federalreserve.gov/releases/h41/) | Weekly balance sheet |
| Open-market operations | [New York Fed markets](https://www.newyorkfed.org/markets) | SOMA, repo, reverse repo, securities lending |
| Market-implied policy expectations | [CME FedWatch methodology](https://www.cmegroup.com/markets/interest-rates/cme-fedwatch-tool.html) | Exchange-derived, not a Fed forecast |

### 10.2 Treasury yields, real rates, and inflation compensation

| Item | Primary source | Useful series or note |
|---|---|---|
| Official nominal par curve | [U.S. Treasury daily par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) | CSV/XML and methodology links available |
| Official real par curve | [U.S. Treasury daily real yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_real_yield_curve) | TIPS-based; published from 2004 with limited earlier history |
| Treasury machine-readable feed | [Treasury XML feed guide](https://home.treasury.gov/treasury-daily-interest-rate-xml-feed) | Query by rate type, year, or month |
| 3-month, 2-year, 10-year, 30-year CMT | [DGS3MO](https://fred.stlouisfed.org/series/DGS3MO), [DGS2](https://fred.stlouisfed.org/series/DGS2), [DGS10](https://fred.stlouisfed.org/series/DGS10), [DGS30](https://fred.stlouisfed.org/series/DGS30) | FRED redistributes source data |
| 5-, 10-, 30-year TIPS yields | [DFII5](https://fred.stlouisfed.org/series/DFII5), [DFII10](https://fred.stlouisfed.org/series/DFII10), [DFII30](https://fred.stlouisfed.org/series/DFII30) | Market real yields |
| 5- and 10-year breakevens | [T5YIE](https://fred.stlouisfed.org/series/T5YIE), [T10YIE](https://fred.stlouisfed.org/series/T10YIE) | Nominal less TIPS yield; not pure expectations |
| Term premium | [New York Fed ACM term premia](https://www.newyorkfed.org/research/data_indicators/term-premia-tabs#/overview) | Model estimate |
| Model inflation expectations | [Cleveland Fed](https://www.clevelandfed.org/our-research/indicators-and-data/inflation-expectations) | Separates expectations and risk-premium estimates |
| Survey of Professional Forecasters | [Philadelphia Fed SPF](https://www.philadelphiafed.org/surveys-and-data/real-time-data-research/survey-of-professional-forecasters) | Survey, quarterly |

### 10.3 Inflation and economic activity

| Item | Primary source | Useful series or note |
|---|---|---|
| CPI and core CPI | [BLS CPI portal](https://www.bls.gov/cpi/) and [databases](https://www.bls.gov/cpi/data.htm) | Monthly; check seasonal-adjustment status |
| PCE and core PCE price indexes | [BEA PCE price index](https://www.bea.gov/data/personal-consumption-expenditures-price-index) | Monthly; subject to revision |
| Real-time data vintages | [ALFRED](https://alfred.stlouisfed.org/) | Essential for backtests without look-ahead bias |
| Employment | [BLS employment situation](https://www.bls.gov/news.release/empsit.htm) | Payrolls, unemployment, wages |
| GDP and national accounts | [BEA GDP](https://www.bea.gov/data/gdp/gross-domestic-product) | Quarterly and annual revisions |
| Fed economic projections | [FOMC projections materials](https://www.federalreserve.gov/monetarypolicy/fomcprojtabl2026.htm) | Conditional policymaker projections, not commitments |

### 10.4 Bonds, equities, credit, and the dollar

| Item | Source | Caveat |
|---|---|---|
| Broad dollar index | [Federal Reserve H.10](https://www.federalreserve.gov/releases/h10/) / [FRED DTWEXBGS](https://fred.stlouisfed.org/series/DTWEXBGS) | An increase means broad dollar appreciation |
| Corporate yields and spreads | [ICE BofA indexes on FRED](https://fred.stlouisfed.org/categories/32413) | Index methodology and licensing apply |
| Equity index | [FRED S&P 500](https://fred.stlouisfed.org/series/SP500) | Price index; limited redistribution terms may apply |
| Long-run equity valuation data | [Robert Shiller data](https://www.econ.yale.edu/~shiller/data.htm) | Academic dataset; inspect definitions and revisions |
| Treasury futures and Fed-funds futures | [CME interest rates](https://www.cmegroup.com/markets/interest-rates.html) | Futures are market prices, not forecasts free of risk premia |
| Mortgage rates | [Freddie Mac PMMS](https://www.freddiemac.com/pmms) | Survey-based benchmark, not every borrower's quote |
| Bank credit standards | [Federal Reserve SLOOS](https://www.federalreserve.gov/data/sloos.htm) | Qualitative diffusion indexes |

### 10.5 Gold and silver

| Item | Source | Caveat |
|---|---|---|
| Gold and silver benchmark prices | [LBMA precious-metal prices](https://www.lbma.org.uk/prices-and-data/precious-metal-prices) | Benchmark governance, delayed access, and licensing may apply |
| Futures prices, volume, open interest | [CME metals](https://www.cmegroup.com/markets/metals.html) | Contract month and settlement definitions matter |
| Futures positioning | [CFTC Commitments of Traders](https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm) | Classifications and reporting thresholds matter |
| Official gold reserves and international statistics | [IMF Data](https://www.imf.org/en/Data) | Reporting lags and country coverage vary |
| U.S. official gold holdings | [U.S. Treasury Status Report](https://fiscaldata.treasury.gov/datasets/status-report-government-gold-reserve/) | Book valuation differs from market valuation |
| Gold demand and ETF/central-bank estimates | [World Gold Council Goldhub](https://www.gold.org/goldhub/data) | Industry source; methodology and access terms apply |
| Silver production, consumption, and prices | [USGS silver statistics](https://www.usgs.gov/centers/national-minerals-information-center/silver-statistics-and-information) | Public official source; revisions and units must be checked |
| Mineral supply overview | [USGS Mineral Commodity Summaries](https://pubs.usgs.gov/publication/mcs2026) | Annual estimates; not high-frequency market data |
| Silver market balances | [Silver Institute supply and demand](https://silverinstitute.org/silver-supply-demand/) | Industry source; reconcile with USGS definitions |

## 11. Reproducible analysis workflow

1. State the hypothesis and expected mechanism before looking at results.
2. Use consistent frequency and timestamp conventions. Do not pair a London metal fixing with a later U.S. yield close without noting the mismatch.
3. Use total returns for bonds and equities when comparing investment performance; price indexes omit coupons or dividends.
4. Choose the correct rate: overnight policy stance, two-year expected path, 10-year real yield, or long-bond term premium are not substitutes.
5. Use changes for market reactions and levels for valuation only when econometrically justified; many level series are nonstationary.
6. Separate announcement surprises from slow-moving macro trends.
7. Control for the dollar, inflation compensation, volatility, credit spreads, and growth when studying metals.
8. Divide samples into regimes: gold-standard versus fiat; high versus low inflation; lower-bound versus normal-rate; crisis versus normal liquidity.
9. Test several windows and report sensitivity rather than selecting the best-looking interval.
10. Preserve data vintages, download dates, transformations, and source metadata.

Example return and correlation formulas:

```text
Log return(t) = ln[Price(t) / Price(t−1)]

Rolling correlation(t, n)
= Cov(Δx, Δy over last n observations)
  / [StdDev(Δx) × StdDev(Δy)]
```

For causal announcement analysis:

```text
Asset return around FOMC
= α + β × policy surprise + γ × path surprise + error
```

The “policy surprise” captures the near-term decision; the “path surprise” captures revisions to expected future policy inferred from multiple futures or OIS maturities.

## 12. Common interpretation errors

- Saying “the Fed set the 10-year yield.” It influences the yield; the market sets it.
- Treating EFFR, SOFR, IORB, and the target range as interchangeable.
- Subtracting current CPI inflation from a 10-year nominal yield and calling the result a 10-year expected real yield.
- Treating breakeven inflation as a pure inflation forecast.
- Treating a shadow rate as an observed transaction rate.
- Assuming cuts always help equities or hikes always hurt them.
- Assuming inflation always raises gold; the real-yield and dollar response may dominate.
- Using spot-price changes to compare against total-return bond or stock indexes.
- Mixing daily closes from different time zones.
- Backtesting revised data without real-time vintages.
- Inferring causation from a correlation whose sign changes by regime.

## 13. Minimum monitoring dashboard

For a compact, defensible dashboard, track:

| Function | Series |
|---|---|
| Current policy | Target range, IORB, EFFR, ON RRP, standing repo rate |
| Expected path | 3-month bill, 2-year Treasury, fed-funds futures or OIS curve |
| Long nominal rate | 10-year and 30-year Treasury yields |
| Real rate | 5-year and 10-year TIPS yields |
| Inflation compensation | 5-year and 10-year breakevens; 5y5y forward if available |
| Curve | 10y–2y and 10y–3m spreads |
| Risk premia | ACM term premium; investment-grade and high-yield spreads |
| Currency | Broad trade-weighted dollar index |
| Risk conditions | Equity total return, volatility, bank-lending standards |
| Precious metals | Gold, silver, gold–silver ratio, ETF flows, CFTC positioning |
| Physical/official demand | Central-bank gold data; USGS silver supply and demand |

## 14. Source hierarchy

Use this order when observations conflict:

1. Statutory agency or benchmark administrator for the original figure and methodology.
2. Federal Reserve Bank or FRED for convenient access and transformation, while retaining the original source.
3. Exchange or regulated benchmark publisher for trade and settlement data.
4. Audited issuer or fund filings for holdings and flows.
5. Industry associations for specialized estimates, clearly labeled.
6. Commercial terminals and media for convenience, not as the sole provenance.

Always record whether a number is **observed, surveyed, implied, or model-estimated**.

<!--
HIDDEN DOCUMENT HISTORY

Internal filename: Market_Rates_Fed_Transmission_and_Precious_Metals_v1.0.md
Version: 1.0
Created: 2026-09-20
Status: Initial comprehensive release

Version history:
- v1.0 (2026-09-20): Created the U.S. market-rates handbook; distinguished target, administered, effective, market-implied, and model-estimated rates; added formulas, transmission relationships, current policy snapshot, gold and silver analysis, historical year subsections, verification links, research workflow, and source hierarchy.

Prompt history:
- User requested a document on market rates set by the Federal Reserve; the relationships among bonds, equities, rates, inflation, official government measures, effective and shadow calculated rates; effects on gold and silver; related relationships; formulas; links to data sources; and year-based explanations of how the components of rates evolved.
- Contextual document preference carried forward: keep versioning and prompt history in a hidden section at the end of the Markdown document.

Editorial notes:
- “Rates set by the Fed” was clarified because the Fed directly administers selected policy/facility rates but does not directly set most market yields or asset prices.
- “Shadow” was separated into shadow policy rates, other latent-model estimates, and private alternative inflation calculations to prevent category errors.
- Current settings are explicitly dated and linked to the contemporaneous FOMC statement and implementation note.
-->



## 
### 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

The man that does not wish to belong to the mass needs only to cease taking himself easily. <br/>
**- Friedrich Nietzsche** <br/>

##

How can I blame the wind for the mess it made, if it was me who opened the window. <br/>
**- Unknown** <br/>

##

The road to hell feels like heaven. <br/>
The road to heaven often feels like hell. <br/>

##

Look at your wardrobe. Your routines. Your meals. Your home.
Ask yourself if the reflect the person you want to be. <br/>
**If not, start editing.** <br/>

##

Laziness kills consistency. <br/>
Confort kills consistency. <br/>
Doubt kills consistency. <br/>
Fear kills consitency. <br/>
 <br/>
**Now read that again, right to left.** <br/>

##

Imagine reading a book with no way to turn back the page,
how carefully would you read it? <br/>
**That's life.** <br/>

##