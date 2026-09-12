# World Market Economics Modeling Platform Architecture

## 1. Purpose

This architecture connects human needs, country resources and capabilities, economic production, capital, psychology, political relationships, geopolitical disruption, and economic change across the hierarchy:

**Planet → Countries → Markets within countries → Sectors within markets → Individual businesses**

The platform supports named economic models, linked industry/job/product classifications, integrated economic statements, shared factual and calculation definitions at every hierarchy level, GICS market-activity analysis, historical evidence archives, scenario comparison, and traceable explanations of how changes affect specific populations and businesses. It is a proposed architecture, not an implemented forecasting system.

Three structures work together:

1. **Economic hierarchy:** where activities occur and how results are organized.
2. **Needs and dependency network:** what people require and which services, sectors, businesses, and international relationships support those requirements.
3. **ANT cycle:** how a defined economic system creates capacity, grows, stabilizes, experiences strain, adjusts, exits, or reorganizes without a predetermined duration.

**Evidence and assumptions are state. Model outputs are derived state. Dashboards and reports are projections.**

Human need, market demand, and profitable production are distinct. People can need a service but lack purchasing power; a profitable sector can fail to provide adequate access. Economic health therefore includes essential-service continuity and distribution alongside output, productivity, and financial performance.

### Reading and Using This Architecture

The first implementation should answer one traceable question: **How does a disruption to an essential service affect provider finances, sector activity, and household access in a defined country?** Expansion to multiple countries and world accounts follows once the local accounts and dependencies reconcile. A complementary market-data delivery track in Section 30 establishes dated ticker/GICS reference data, public disclosures, daily activity, and historical replay before adding intraday or forecasting capabilities.

| Reader question | Start here | Expected result |
|:---|:---|:---|
| What does the platform represent? | Sections 2–3 and 7 | Entities, needs, service coverage, and boundaries |
| How are economic changes interpreted? | Sections 4–6 and 13–15 | Explicit mechanisms, competing interpretations, and ANT limits |
| How do resources and international events propagate? | Sections 8–12 | Dependencies, buffers, event assumptions, and recovery paths |
| How do classifications and evidence connect? | Sections 16–18 | Measure-specific mappings, source coverage, and indicator definitions |
| How do the accounts reconcile? | Section 19 | Business-to-world statements with explicit perimeters |
| What must be built and accepted first? | Sections 20–24 | Data contracts, execution behavior, and delivery gates |
| Which sectors and tickers show activity, and what was known at the time? | Sections 26–30 | Indicator timing, official forms, institutional entities, activity screens, and archive operations |
| What does each factual or calculated item mean, and how does it aggregate? | Sections 31–33 | Shared definitions, level-specific measure sets, valuation/economic formulas, and worked calculations |

The architecture proposes capabilities. Reference links identify supporting frameworks and data sources; they do not establish that data have been acquired, mappings approved, models calibrated, or a current economic assessment completed. Numerical examples are constructed illustrations. Implementation acceptance and economic-model validation are separate decisions.

## 2. Economic Entities and Relationships

| Level | Main responsibilities |
|:---|:---|
| Planet | Global resources, production, trade, financial systems, ecological constraints, and systemic exposure |
| Country | Resources and capabilities, institutions, population, fiscal and monetary position, external balances, strategic dependencies, and continuity |
| Market | Defined products, services, assets, buyers, sellers, geography, and trading arrangements |
| Sector | Related activities, capacity, technology, input dependencies, employment, and competition |
| Business | Operations, productive assets, contracts, cash flows, investment, debt, and workforce |

Use stable identities and effective-dated relationships. Corporate groups, legal entities, and operating establishments must not be counted as independent production when they represent the same activity. Multinational activities are allocated by geography and activity under explicit consolidation rules.

Countries are the requested navigation tier; customs territories, trade blocs, and currency areas are additional linked entities. Their boundaries need not match countries. Localities and properties are supporting dimensions, particularly for housing, water, climate exposure, and infrastructure.

Households, lenders, governments, central banks, public-service providers, and opinion cohorts are supporting actors. Businesses remain the lowest operating tier; supporting actors do not disappear merely because they do not fit that tier.

A market for a business's securities is separate from the market for its output. A business can have falling profits while meeting essential needs, or rising asset prices while productive capacity deteriorates.

Map local activity classifications to a common classification such as ISIC using explicit concordances. The UN describes ISIC as an international reference for productive activities; the functional sector names below are architectural groupings, not claimed official ISIC codes. [UNSD classifications](https://unstats.un.org/unsd/classifications/unsdclassifications).

### 2.1 Navigation Hierarchy and Aggregation Boundaries

Every node also exposes a bound measure set: factual-item definitions, calculation definitions, resulting values and evidence. Sections 31–33 define this shared mechanism for world, country, market, sector and company levels. The hierarchy is a navigation structure over linked dimensions. It is not a rule that every business belongs to exactly one market or that all displayed branches can be summed. A provider can serve several markets, a market can contain several activities, and a multinational can operate in several countries.

Every aggregate must declare its statistical unit, resident geography, activity classification, institutional sector where relevant, period, measure, and consolidation policy. Use a disjoint partition for additive totals; use overlapping memberships for discovery and dependency analysis. Market membership alone supplies no allocation weight.

For example, a hypothetical establishment with output of 100 may serve both a municipal-water market and an industrial-water market. If supported output allocations are 70 and 30, the market views total 100. Assigning 100 to both is permitted only as a labeled overlapping exposure view, never as an additive production total. Those output weights do not establish employment or asset allocations.

Keep ownership, operating location, tax residence, statistical residence, customer location, and listing venue as distinct relationships. A country dashboard selects the relevant relationship for each measure. The world view aggregates compatible country perimeters once; it does not sum every node displayed in the navigation tree.

## 3. Survival Needs: Corrected Economic Interpretation

### 3.1 Urgency Is Not Elasticity

The supplied 18-item list establishes the needs to represent. Its numbering is retained for traceability, but it is not a universal medical priority ranking. Severe bleeding, lack of oxygen, exposure, and illness can overlap; the most urgent condition depends on the situation.

The model separates four concepts:

- **Physiological criticality:** consequences of a need going unmet.
- **Service interruption tolerance:** how long a particular population and operating context can tolerate a service shortfall.
- **Economic elasticity:** how purchases or supply respond to prices, income, substitutes, and time.
- **Access:** whether a service is physically available, affordable, usable, and allocated to the people who need it.

Elasticity is a property of a defined market response, not an immutable label attached to a survival need. Necessities can have limited short-run substitution while quantities purchased still fall because households cannot afford them. Supply elasticity is measured separately. [OpenStax, elasticity and pricing](https://openstax.org/books/principles-economics-2e/pages/5-3-elasticity-and-pricing).

The architecture does not use fixed time-to-death values as economic thresholds. Oxygen deprivation and catastrophic bleeding can cause harm within minutes; heat and cold depend strongly on exposure. Dehydration and undernutrition depend on health, conditions, and remaining resources. Sleep deficiency has documented health and performance effects, but the reviewed sources do not establish a general human deadline for death from total sleep deprivation. See the linked health references in the table and source register.

### 3.2 Needs-to-Sectors Relevance Matrix

“Immediate,” “acute,” and “cumulative” describe possible risk patterns rather than clinical countdowns. Sector mappings and indicators are proposed architecture choices.

| ID | Need from supplied list | Risk interpretation | Direct and enabling sectors | Useful economic or continuity indicators |
|:---:|:---|:---|:---|:---|
| 1 | Oxygen / breathable air | Immediate when breathing or oxygen delivery is compromised | Environmental services, ventilation equipment, health care, medical gases, electricity | Air quality, functioning ventilation, clinical oxygen availability, backup power |
| 2 | Protection from extreme heat | Acute and exposure-dependent | Electricity, cooling equipment, construction, housing, water, public health | Cooling access, indoor conditions, outages, equipment maintenance |
| 3 | Protection from extreme cold | Acute and exposure-dependent | Heating energy, utilities, clothing, construction, housing, emergency services | Heating access, fuel availability, insulation, outages |
| 4 | Circulatory blood volume / no catastrophic bleeding | Immediate when severe bleeding occurs | Emergency medicine, hospitals, blood services, medical supplies, transport | Response capacity, blood inventories, surgical availability, supply continuity |
| 5 | Water / hydration | Acute or cumulative depending on loss and access | Water collection and treatment, distribution, utilities, chemicals, logistics | Safe water delivered, interruptions, treatment inputs, affordability |
| 6 | Sleep | Health, cognition, safety, and productivity impairment | Housing, occupational scheduling, transport operations, health care, noise control | Rest opportunity, fatigue-related disruption, shift patterns, housing conditions |
| 7 | Food / caloric intake | Progressive nutritional harm; no uniform fatal deadline | Agriculture, fisheries, food processing, fertilizer, energy, storage, transport, retail | Adequate diet access, stocks, yields, spoilage, delivered food prices |
| 8 | Basic shelter | Protection depends on climate, safety, and condition | Construction, housing, materials, utilities, repair services | Habitable units, displacement, repair capacity, housing cost burden |
| 9 | Protection from violence / self-defense capacity | Immediate risk under threat; no fixed timeline | Public safety, emergency response, protective services, safe infrastructure | Exposure to violence, response access, business interruption, safe mobility |
| 10 | Sanitation | Infection and contamination risk depends on conditions | Sewerage, waste collection, treatment, water, chemicals, maintenance | Treatment continuity, collection coverage, contamination incidents |
| 11 | Medical care access | Can be immediate or cumulative depending on condition | Health care, pharmaceuticals, diagnostics, medical devices, insurance/payment services | Essential treatment access, medicine availability, staffing, affordability |
| 12 | Transportation | Enabling service; may become immediately critical | Freight, passenger transport, ports, warehousing, fuel, infrastructure | Delivery lead time, route availability, emergency transport, freight capacity |
| 13 | Trade / exchange systems | Enabling access to goods and services | Wholesale, retail, payments, trade finance, customs, logistics | Transaction completion, inventories, payment access, border delays |
| 14 | Work / economic production | Supports goods, services, income, and maintenance | All productive activities, including unpaid and public provision | Output, employment, maintenance capacity, productive time, income access |
| 15 | Social cooperation | Supports coordination, trust, and mutual assistance | Community organizations, cooperatives, public services, workplace institutions | Coordination capacity, mutual-aid access, trust, disruption of collective services |
| 16 | Governance / law | Supports institutions and continuity of access | Public administration, courts, regulation, emergency management | Administrative continuity, contract enforcement, service delivery, policy implementation |
| 17 | Education / knowledge | Supports skills, adaptation, and safe operations | Education, training, research, technical and professional services | Skill availability, training access, technical capability, repair knowledge |
| 18 | Communication systems | Enables coordination and warning; can be acutely critical | Telecommunications, broadcasting, digital services, electricity, equipment | Coverage, outage duration, alert reach, communications redundancy |

Medical grounding: [oxygen deprivation](https://medlineplus.gov/ency/article/001435.htm), [heat illness](https://www.cdc.gov/niosh/heat-stress/about/illnesses.html), [hypothermia](https://www.cdc.gov/winter-weather/prevention/index.html), [life-threatening bleeding](https://www.redcross.org/take-a-class/resources/learn-first-aid/bleeding-life-threatening-external), [dehydration](https://medlineplus.gov/ency/article/000982.htm), [sleep deficiency](https://www.nhlbi.nih.gov/health/sleep-deprivation/health-effects), and [malnutrition](https://www.who.int/news-room/fact-sheets/detail/malnutrition). WHO links unsafe water and sanitation with preventable disease. [WHO drinking-water](https://www.who.int/news-room/fact-sheets/detail/drinking-water).

Breathable ambient air is not equivalent to purchased medical oxygen. Safety is broader than purchases of defensive equipment. Social cooperation and governance are institutional capacities, not single commodities. These distinctions prevent category errors in economic models.

### 3.3 Service Coverage and Dependency Mapping

Use the chain:

**Need → Required service → Delivering activity → Sector → Business or public provider → Inputs → Domestic or foreign suppliers → Transport, payment, and institutional dependencies**

Mappings are many-to-many. Electricity supports cooling, water pumps, food storage, communications, and medical care. Loss of one enabling service may affect several needs; those impacts must not be added as if they were independent people or independent losses.

For each need, location, and population cohort, record minimum service requirement, delivered usable quantity, quality, affordability, spare capacity, inventory, substitutes, backup resources, restoration lead time, and uncertainty. Requirements must be sourced or explicitly assumed for the scenario.

A proposed quantity-based indicator is:

`Service coverage = usable service delivered / context-specific minimum required service`

Use compatible units and periods. A value below one denotes a modeled shortfall, not a medical mortality estimate. Access distribution and quality remain separate. The ratio is not appropriate for all institutional needs; governance and cooperation need multidimensional measures.

Prioritization uses severity, exposed population, time to service failure, substitution, restoration time, and cascading dependencies. Any combined priority score exposes weights and sensitivity. Avoid ranking sectors by profit or market capitalization as a proxy for human importance.

## 4. ANT: A Combined Economic Transition Cycle

### 4.1 Definition

**ANT Cycle** is the project name for the proposed synthesis in this document. It is not presented as an established theory, an attributed theory of any one author, or a fixed-length forecasting clock.

The requested creation, growth, stagnation, death, reset, and adjustment are retained. The pattern is improved by adding **maturity/stability** and **contraction/distress**, making death optional, and treating adjustment as a process available throughout the cycle.

**Creation → Growth → Maturity / Stability → Stagnation / Strain → Contraction / Distress → Reset / Reorganization → Creation or renewed Growth**

**Death / Exit** is a possible branch from failure, not a required step before recovery. **Adjustment** can occur within or between all states. A system may remain stable, recover, skip stages after a shock, or exit permanently. Reset does not guarantee successful renewal.

This improvement is consistent with treating economic transitions as variable-duration phenomena rather than mechanical calendars. NBER dates expansions and contractions using observed activity; it does not prescribe a universal duration. The adaptive-cycle literature adds growth, conservation, release, and reorganization as a useful comparison, but its application here is an architectural analogy. [NBER cycle dating](https://www.nber.org/research/business-cycle-dating); [Resilience Alliance adaptive cycle](https://resalliance.org/adaptive-cycle).

### 4.2 State Definitions

| ANT state | Meaning | Candidate evidence | Possible next paths |
|:---|:---|:---|:---|
| Creation | New organization, productive capability, market arrangement, or institutional form is established | Entry, experimentation, new capacity, early adoption, initial service delivery | Growth, stabilization, early exit |
| Growth | Activity or capability expands sustainably or unsustainably | Output, adoption, employment, investment, expanding access | Maturity, adjustment, overheating or shock-driven distress |
| Maturity / stability | Established activity remains viable without needing rapid expansion | Reliable services, replacement investment, stable productivity and balance sheets | Continued stability, renewed growth, stagnation, distress |
| Stagnation / strain | Persistent weak adaptation or accumulating constraints | Weak productivity, unmet replacement needs, excess capacity, concentration, deteriorating access | Adjustment, recovery, continued stagnation, contraction |
| Contraction / distress | Activity, financing, or service capability deteriorates materially | Falling output, losses, deleveraging, defaults, outages, closures | Stabilization, reorganization, exit |
| Death / exit | A specified entity or arrangement ceases the activity being modeled | Liquidation, permanent closure, discontinued technology or institutional arrangement | Terminal for that identity; successor activity may be created separately |
| Reset / reorganization | Resources, contracts, institutions, or production are reorganized | Debt restructuring, new ownership, changed technology, restored access, new rules | Creation, growth, stability, further distress, failed reset |

Zero output growth alone is not stagnation; a mature essential utility can be healthy while demand is stable. Inflation-driven nominal growth is not necessarily real expansion. A firm's exit is not the death of its market or its customers' need.

At planet level, ANT describes the configuration of the economic system. Death must not mean the planet or humanity ceases to exist. At country level, a recession is not the death of a country. Every exit label specifies the exact organization, activity, or institutional arrangement that ended.

### 4.3 Transition Map

```mermaid
flowchart LR
    C[Creation] --> G[Growth]
    G --> M[Maturity or stability]
    M --> S[Stagnation or strain]
    S --> D[Contraction or distress]
    D --> R[Reset or reorganization]
    R --> C
    R --> G
    D --> X[Death or exit]
    X -. Successor activity only .-> R
    S --> A[Adjustment]
    D --> A
    M --> A
    G --> A
    A --> G
    A --> M
    A --> D
    M --> M
```

The diagram shows common paths, not every permitted transition. Creation and reorganization also involve adjustment. Exogenous shocks may move any active state into distress; failed adjustment can worsen conditions. A permanently exited identity is not silently resurrected under the same record.

### 4.4 Adjustment Mechanisms

| Adjustment | What changes | Examples of observable consequences |
|:---|:---|:---|
| Productive | Technology, capacity, maintenance, substitution | Productivity, reliability, input intensity |
| Financial | Debt, maturity, ownership, liquidity | Servicing burden, investment, defaults |
| Institutional | Governance, competition, regulation, administration | Entry, enforcement, service access |
| Trade and diplomatic | Suppliers, routes, agreements, cooperation | Landed costs, delivery reliability, market access |
| Behavioral | Expectations, spending, saving, risk-taking | Orders, flows, hiring, pricing |
| Distributional | Resource allocation, transfers, service provision | Affordability, unmet needs, cohort outcomes |

An adjustment is an action or process; its effectiveness is an outcome to evaluate. Recovery in asset prices alone does not establish recovery in essential-service access or productive capacity.

## 5. How the Referenced Frameworks Inform ANT

The mapping below is this architecture's interpretation. It preserves disagreement and does not imply that the authors proposed the same cycle or that their evidence has equal strength.

| Framework | Contribution to ANT | Boundaries and limitations |
|:---|:---|:---|
| John Bagot Glubb | Pioneering and expansion inform creation/growth; later institutional and social strain informs stagnation and reorganization scenarios | Historical analogy, subjective classifications, ambiguous start/end dates; no national expiration date |
| Ray Dalio: world order | Changing relative power, internal order, and external relationships inform institutional transitions and reset | Country-level context needs explicit pathways to markets and businesses |
| Ray Dalio: long-term debt | Credit expansion, servicing pressure, deleveraging, and policy responses inform growth, distress, and adjustment | Debt mechanism is separate from geopolitical interpretation; currency and borrower structure matter |
| Samuel Benner | Historical commodity price upswings, downturns, and turning-point claims provide comparator signals | Calendar schedules remain confined to the original comparator; they do not set ANT duration |
| Robert Brenner | Capacity competition and profitability pressure inform strain, stagnation, contraction, and productive adjustment | Structural mechanism, not a fixed-period cycle; distinct from Samuel Benner |
| Kondratiev / Kondratieff | Long movements in economic series inform exploratory expansion and downswing contexts | Few independent observations; wave existence, timing, and interpretation require tests |
| Financial and real-estate cycles | Credit, property prices, construction, occupancy, and refinancing inform overlapping growth/distress/reorganization | Local property types and financing structures differ; no mandatory 18-year clock |
| Adaptive-cycle literature | Growth, conservation, release, and reorganization help distinguish stability from strain and reset from destruction | Additional conceptual comparison, not proof of an economic law |
| Shiller: narrative economics | Spread of stories informs expectations, behavioral amplification, and adjustment across all states | Narrative influence is a mechanism to test, not a fixed sequence of emotions |

Glubb's historical sequence and acknowledged dating ambiguity are documented in [*The Fate of Empires and Search for Survival*](https://people.uncw.edu/kozloffm/glubb.pdf). Dalio's source framework appears in [*The Changing World Order*, charts and tables](https://www.economicprinciples.org/DalioChangingWorldOrderCharts.pdf) and [*How the Economic Machine Works*](https://www.economicprinciples.org/how-the-economic-machine-works).

Benner's original work addresses commodity price predictions, including pig iron, hogs, corn, and provisions. A modern securities application is a separate hypothesis. [Benner, Library of Congress edition](https://www.loc.gov/resource/gdcmassbookdig.bennersprophecie01benn/?st=gallery).

Brenner's argument links manufacturing competition, overcapacity, and profitability. The model must test that mechanism rather than invent a periodic Brenner clock. [Brenner, *The World Economy at the Turn of the Millennium*](https://www.tandfonline.com/doi/abs/10.1080/09692290010013828).

Long-wave analysis should compare cyclic interpretations with trends and structural breaks. Later technology-wave theories must not be silently attributed to the original author. [Kondratieff, *The Long Waves in Economic Life*](https://dl.icdst.org/pdfs/files3/69723f24bbd925871f6abd315185823a.pdf).

The joint behavior of credit and property prices is supported as a subject of financial-cycle analysis by [Drehmann, Borio, and Tsatsaronis, BIS Working Paper 380](https://www.bis.org/publications/working-paper-380-characterising-financial-cycle-dont-lose-sight-medium-term). That evidence does not establish that every property market shares the same phases or duration.

## 6. ANT Estimation, Nested Cycles, and Pattern Checks

### 6.1 A Common Language, Not One Global Phase

Keep a state assessment for each relevant country, market, sector, business, and underlying cycle family. A sector can expand while its country contracts; a business may exit while its market grows. Slow world-order dynamics, debt conditions, local property cycles, inventory cycles, and fast opinion changes coexist.

The combined ANT result contains the underlying assessments, their evidence, and their relationships. Do not average state labels into one planetary score or treat agreement among correlated theories as independent confirmation.

Each assessment records scope, target variable, information cutoff, observation frequency, estimated state, supporting and contradictory indicators, time in state, applicable regime, and uncertainty. `Unclassified`, `InsufficientEvidence`, and `NotApplicable` are valid outputs.

### 6.2 Transition Logic

Start with transparent, market-specific rules. If data support a statistical model, use an approach that permits variable time in state, such as a duration-aware state-transition model. Transition likelihood depends on conditions, shocks, decisions, and duration evidence; it does not become certain simply because a calendar interval has elapsed.

Useful state dimensions include real demand, productive capacity, utilization, margins, servicing burden, essential-service coverage, concentration, innovation, institutional effectiveness, trade exposure, and expectations. Select indicators appropriate to the modeled activity; no single list is mandatory everywhere.

Rules must define thresholds, persistence requirements, missing-data behavior, and evidence that would reverse a classification. Distinguish a temporary fluctuation from a persistent transition. Probabilities are shown only when supported and evaluated; qualitative assessments are not disguised as calibrated probabilities.

### 6.3 Pattern Improvements and Checks

| Potential modeling error | Required correction |
|:---|:---|
| Every system must grow or die | Include viable maturity and long-lived stability |
| Every downturn ends in death | Allow adjustment, stabilization, and reorganization without exit |
| Reset guarantees recovery | Allow unsuccessful reset and persistent distress |
| All cycles have a shared period | Preserve each mechanism and estimate durations independently |
| Historical author labels are interchangeable | Keep native framework definitions and explicit mappings |
| Essential demand guarantees sector resilience | Model affordability, input failures, financing, and rationing |
| Sentiment always leads activity | Test lead/lag, reverse causality, and common shocks |
| A country phase determines every market | Model exposure pathways and local conditions |
| Looking backward proves forecasting skill | Use information available at the historical decision date |

These are conceptual pattern checks, not an empirical validation of ANT. Empirical acceptance requires historical cases, non-cycle baselines, out-of-sample tests, and failure records. Benchmark expansion/contraction classifications against appropriate chronologies without claiming they validate creation, exit, or world-order classifications. [NBER dating procedures](https://www.nber.org/research/business-cycle-dating/business-cycle-dating-procedure-frequently-asked-questions).

## 7. Essential Needs Across ANT States

| ANT condition | Needs and sector interpretation | Questions to test |
|:---|:---|:---|
| Creation | New providers or infrastructure may fill unmet needs | Does new capacity reach underserved cohorts? |
| Growth | Service access can improve while dependence and leverage accumulate | Are access gains robust to financing and supplier shocks? |
| Maturity | Stable provision may be a successful outcome | Is maintenance sufficient and replacement capacity available? |
| Stagnation | Maintenance, skills, affordability, or competition may deteriorate | Is unmet need increasing despite stable aggregate output? |
| Contraction | Income loss and operational disruption may restrict access | Which cohorts and dependencies fail first? |
| Death / exit | A provider can disappear while demand remains essential | Can another provider assume service before continuity is lost? |
| Reset | Production and institutions are reorganized | Are services restored, and who bears transition costs? |
| Adjustment | Substitution and coordination change exposure | Does the response improve access or merely move risk elsewhere? |

Track physical service availability, financial viability, and household access separately. Inelastic short-run demand can coexist with unaffordable prices and unmet needs. A financially distressed essential provider can need continuity arrangements even when another supplier will eventually replace it.

## 8. Country Relationships, Trade Agreements, and Economic Power

### 8.1 Relationship Network

Represent country and customs-territory relationships as directed, time-dependent links. A bilateral relationship can simultaneously contain trade cooperation, security competition, investment dependence, and political disagreement.

| Relationship | Required representation | Economic pathway |
|:---|:---|:---|
| Trade agreement | Parties, status, legal coverage, implementation dates, product/service scope | Market access, tariffs, standards, compliance |
| Diplomatic or security relationship | Specific arrangement, event, evidence, scope, and effective period | Expected disruption, cooperation, transport and supply security |
| Supplier/customer dependence | Products, quantities, concentration, alternatives, lead times | Exposure to shortages or lost demand |
| Financial relationship | Claims, liabilities, investment, currency, maturity, settlement | Credit availability, refinancing, capital flows |
| Restrictions and controls | Applicable authority, covered goods/entities, effective dates, exceptions | Availability, compliance, routing, costs |
| Infrastructure connection | Routes, ports, pipelines, grids, cables, capacity, outages | Physical continuity and bottlenecks |

Do not compress all relationships into an unexplained friend/enemy score. Multilateral agreements are agreement entities with participant links, not duplicated bilateral contracts.

### 8.2 Trade Agreement Contract

Each agreement record stores its official text, annexes, parties and customs territories, signature date, ratification status, provisional application, entry into force, phase-in schedule, amendments, withdrawal, and termination where applicable. A signed agreement is not automatically operational.

Coverage includes products and services, tariff schedules, quotas, rules of origin, cumulation, certification, standards, procurement, investment, digital trade, and dispute mechanisms where present. Missing provisions remain unknown rather than defaulting to unrestricted access.

Use WTO records as a discovery and metadata source for notified agreements, and check the treaty text and relevant official customs or government notices for the modeled transaction and date. [WTO RTA dataset](https://data.wto.org/dataset/ext_rta); [WTO RTA database guide](https://rtais.wto.org/UserGuide/User%20Guide_Eng.pdf).

Origin qualification determines whether a product can obtain a preference; simple shipment from a partner is not sufficient. [WTO rules of origin](https://www.wto.org/english/tratop_e/roi_e/roi_e.htm).

### 8.3 Transaction-Level Transmission

Resolve product classification, origin, destination, shipment date, agreement eligibility, applied tariff, quotas, documentation, and restrictions. Distinguish the applicable tariff from a bound ceiling, taxes, transport charges, and insurance. Do not stack competing preferential agreements automatically.

Model a scenario through:

**Agreement or policy change → Eligibility and border conditions → Landed cost or delivery time → Supplier and customer decisions → Sector capacity and prices → Business cash flows → Household access → ANT transition evidence**

Price pass-through, exchange-rate response, supplier switching, trade creation, trade diversion, and retaliation are modeled responses, not automatic consequences. Announcements may affect expectations before implementation; legal and behavioral timing are separate.

Use input-output and value-added evidence to investigate indirect dependencies, while recognizing aggregation and substitution limits. OECD's ICIO and TiVA resources describe production and cross-border linkages. [OECD input-output tables](https://www.oecd.org/en/data/datasets/input-output-tables.html); [OECD trade in value added](https://www.oecd.org/en/topics/sub-issues/trade-in-value-added.html).

### 8.4 Concentration and Bargaining Power

Measure concentration for a defined product, geography, and supplier or buyer set. Add switching costs, spare capacity, financing dependence, contract terms, common ownership, and route bottlenecks. A large share alone does not measure all dimensions of power.

Assess essential-service dependencies by critical input as well as monetary trade value. Low-cost treatment chemicals or electronic components can constrain high-value services. An agreement may improve diversification or concentrate dependence; the outcome is an empirical question.

## 9. Country Resource and Capability Models

### 9.1 Country Model Contract

Every country model includes a resource-and-capability account linked to its population, essential needs, sectors, businesses, institutions, and international relationships. A country model is not adequately described by GDP, debt, and market prices alone.

The account distinguishes **endowment, economically recoverable supply, productive capability, delivered availability, and accessible service**. Resource ownership does not establish that the country can process, finance, transport, or use the resource. Conversely, a country with limited deposits may hold substantial processing, logistics, technical, or financial capability.

The World Bank's wealth framework distinguishes natural capital, produced capital, human capital, and net foreign assets. This architecture uses that distinction as a starting point and adds operational access and dependency relationships. [World Bank, The Changing Wealth of Nations](https://www.worldbank.org/en/publication/the-changing-wealth-of-nations).

Each country model requires:

| Account | Questions answered |
|:---|:---|
| Resource inventory | What exists, in what form, quality, location, quantity, and condition? |
| Production and conversion | What can be extracted, grown, generated, refined, manufactured, repaired, or recycled? |
| Access and control | Who owns, operates, finances, contracts for, regulates, or physically controls it? |
| Domestic use | Which sectors, essential services, and population cohorts depend on it? |
| External position | What is imported or exported, through which counterparties, agreements, and routes? |
| Fiscal and financial exposure | How do prices, production, and trade affect revenue, foreign exchange, debt, and investment? |
| Resilience and adaptation | What buffers, substitutes, spare capacity, repair capability, and cooperative arrangements exist? |
| Sustainability | What depletion, regeneration, water, land, environmental, and maintenance constraints apply? |

Apply this common contract to each country while allowing different data coverage and locally appropriate indicators. Missing information remains explicit; the platform must not infer a resource profile from national stereotypes or extrapolate one country's technical coefficients to all others.

### 9.2 Resource and Capability Taxonomy

| Resource or capability | Required distinctions | Strategic economic relevance |
|:---|:---|:---|
| Freshwater | Surface water, groundwater, storage, seasonal flows, treatment, distribution, shared basins | Drinking water, agriculture, health, power, industry |
| Food and agricultural capacity | Land suitability, soils, crops, fisheries, seeds, fertilizer, irrigation, processing, storage | Nutrition, employment, food prices, import exposure |
| Energy | Fuel stocks, production, generation, refining, dispatchable capacity, grid delivery, storage | Heat, cooling, transport, water pumping, industrial continuity |
| Minerals and materials | Geological resources, reserves, grade, recoverability, mine output, refining, components, recycling | Infrastructure, equipment, manufacturing, energy systems |
| Ecosystems and renewable natural capital | Forests, soil condition, fisheries, watershed and coastal services | Long-run production, protection, regeneration, livelihoods |
| Geography and connectivity | Market access, usable land, trade corridors, ports, pipelines, grids, communications | Delivered costs, access to markets, continuity of flows |
| Industrial capacity | Installed versus operating capacity, tooling, feedstocks, maintenance, spare parts | Conversion of resources into usable goods and repair services |
| Human capability | Skills, workforce health, technical knowledge, education, research | Operation, innovation, maintenance, institutional continuity |
| Financial capability | Usable liquidity, financing access, fiscal capacity, external assets, payment systems | Purchasing imports, sustaining firms, supporting recovery |
| Institutional capability | Administration, contract execution, coordination, service provision, public trust | Reliable access, adjustment, cooperation, continuity |

Keep these categories separate rather than adding physical tonnes, financial balances, and institutional scores into a single inventory. Financial measures of human capital do not represent the intrinsic value of people.

USGS resource and reserve classifications distinguish geological potential from reserves under specified conditions. A reserve estimate is not an immediately available stockpile or a permanent physical constant. [USGS, Mineral Commodity Summaries](https://www.usgs.gov/centers/national-minerals-information-center/mineral-commodity-summaries). FAO country and basin information provides a basis for water-resource context, with observation age and seasonal/local limitations retained. [FAO AQUASTAT country profiles](https://www.fao.org/aquastat/en/countries-and-basins/country-profiles/index.html).

### 9.3 Resource Record and Supply Chain

Each record identifies resource/product, form and grade, unit, geography, observation period, source confidence, quantity category, owner/operator, access rights, physical control, production capacity, operating output, processing requirements, inventories, committed flows, and dependent uses.

Separate legal title, contractual entitlement, actual control, and physical delivery. Disputed territorial or ownership claims retain their attribution and uncertainty. A change in observed control does not automatically resolve sovereignty or legal ownership.

Map the complete chain:

**Endowment → Extraction or production → Processing → Components or usable product → Storage → Transport → Distribution → Essential service or business use**

Attach energy, water, labor, finance, permits, technology, maintenance, and imported-input requirements to each stage. Represent conversion yields, losses, grades, and lead times explicitly. Avoid double counting ore, refined material, and the product made from it as independent supplies.

Maintain a physical balance for each compatible product and period:

`Closing inventory = opening inventory + domestic output + imports + recovered supply - domestic use - exports - losses`

Transformation inputs and outputs belong in their respective product accounts. Deliveries are constrained by actual bottlenecks and committed uses; nominal spare capacity is not available if power, labor, feedstock, or transport is missing. Correlated failures are modeled jointly rather than multiplying independent reliability assumptions.

### 9.4 Resource Dynamics and Economic Feedback

Model depletion, regeneration, seasonal variability, new discovery, technical change, recycling, maintenance, investment lead times, and environmental constraints. Changes in commercial recoverability can alter reserve estimates without creating or destroying the underlying geology.

Link resource receipts and input costs to business margins, fiscal revenue, foreign-exchange earnings, import purchasing power, debt service, and real household income. Test concentration of public revenue and exports rather than assuming resource abundance guarantees prosperity.

Resource-price increases can benefit an exporter while worsening domestic affordability or the position of importing partners. The net result requires ownership, taxation, contracts, production response, and household distribution. Spending export receipts on additional financial assets is distinct from improving productive or essential-service capacity.

## 10. Strategic Resource Value and Country Resilience

### 10.1 Strategic Value Is Conditional

Strategic value is the importance of a resource or capability to a specified country, service, relationship, and scenario over a defined horizon. It is not synonymous with market price, geological rarity, export revenue, or military usefulness.

Assess three distinct perspectives:

- **Domestic criticality:** consequences if usable access is lost.
- **External dependence and bargaining position:** how counterparties depend on the country and how the country depends on them.
- **Recovery and adaptation value:** contribution to restoring services or replacing constrained supply.

Use a profile rather than an unexplained universal ranking:

| Dimension | Indicators or questions |
|:---|:---|
| Essentiality | Which of the 18 needs and productive functions depend on the resource? |
| Substitutability | Are alternatives technically qualified, affordable, and available in time? |
| Supply concentration | How concentrated are suppliers, operators, processing stages, and routes? |
| Deliverability | What limits conversion into usable supply at the required place and time? |
| Time sensitivity | How quickly do stock cover and service buffers run out? |
| External exposure | What shares depend on foreign production, processing, finance, or transit? |
| Economic exposure | What output, jobs, fiscal receipts, and foreign-exchange flows rely on it? |
| Sustainability | Can supply persist without unacceptable depletion or degradation? |
| Adaptability | What can maintenance, substitution, recycling, investment, or cooperation restore? |

IEA critical-mineral analysis distinguishes mining and refining concentration and considers substitution and supply vulnerabilities. This motivates stage-specific assessment rather than equating deposits with usable strategic supply. [IEA, Global Critical Minerals Outlook](https://www.iea.org/reports/global-critical-minerals-outlook-2026/executive-summary).

If users request a composite index, expose purpose, normalization, weights, uncertainty, correlations, and sensitivity. Define country-specific criticality thresholds before applying the index. Different profiles may be incomparable; do not force a league table where evidence cannot support one.

### 10.2 Continuity Indicators

Useful measures include source diversity, qualified replacement lead time, effective spare capacity, emergency service coverage, import dependence, usable inventory, fiscal dependence, and restoration cost. Always state denominators and treatment of re-exports, processing, and committed supply.

For a short-run scenario with roughly constant rates:

`Buffer time = usable inventory / positive net drawdown rate`

The net drawdown rate is withdrawals minus reliable replenishment, in consistent units per period. If it is zero or negative, this simple calculation does not predict stockout; report that condition rather than a misleading finite deadline. Use simulation when rates, allocations, or disruptions change. Account for spoilage, minimum operating inventories, and physically inaccessible stocks.

Compare buffer time with qualified replacement and restoration lead times. This identifies a potential continuity gap, not a medical survival deadline or a guaranteed interruption date.

Domestic self-sufficiency is not automatically resilient if production shares one vulnerable dependency. Multiple foreign suppliers are not diversified if they use the same refinery, financing channel, or transit corridor. Cooperative access and reciprocal dependence can contribute to resilience; neither an alliance nor a signed agreement guarantees delivery.

### 10.3 Country Comparisons Without Invented Data

| Illustrative profile | What the model must test |
|:---|:---|
| Resource exporter with narrow revenue base | Price sensitivity, fiscal dependence, domestic access, investment and processing constraints |
| Processing and manufacturing hub | Feedstock access, energy/water reliability, technical capacity, customer concentration |
| Import-dependent service economy | Foreign-exchange capacity, diversified contracts, logistics, inventories, essential-service buffers |
| Agricultural producer under water stress | Seasonal yields, irrigation, input imports, soil condition, nutrition access |
| Transit economy | Trade and service revenue, route reliability, alternative routes, political relationships |
| Conflict-affected economy | Delivered service continuity, displacement, maintenance, fiscal capacity, recovery feasibility |

These are templates for named country models, not assignments of current countries to fixed categories. A country may fit several profiles simultaneously.

## 11. Geopolitical Events, Regional Conflict, and War

### 11.1 Event Contract

Represent geopolitical events separately from ANT states. A conflict can alter transition conditions without being an inevitable result of any cycle. Resource value can be one explanatory factor; it does not by itself prove the cause of a conflict.

Each event record contains actors, event type, location and geographic uncertainty, event time, publication time, duration or ongoing status, source provenance, confidence, observed impacts, and links to related events. Separate observed facts, disputed reports, interpretations, and hypothetical scenarios. Corrected reports preserve the earlier information available to historical runs.

Track diplomatic deterioration or improvement, policy restrictions, regional violence, interstate conflict, disruption of trade, mobilization, ceasefires, negotiated settlements, and reconstruction. Escalation, continuation, containment, de-escalation, and recurrence are branches, not a mandatory ladder.

Use declared dataset definitions when coding organized violence. Research categories do not automatically determine a legal classification, territorial status, or severity of civilian economic effects. [UCDP datasets and codebooks](https://ucdp.uu.se/downloads/).

### 11.2 Transmission Channels

| Channel | Country effect | Sector, business, and household effect |
|:---|:---|:---|
| Physical disruption | Lower usable production and infrastructure capacity | Outages, lost output, delays, repair needs |
| Trade and transport | Reduced access, rerouting, higher costs, disrupted insurance | Input shortages, changed markets, inventory depletion |
| Labor and displacement | Changed population location, skills, participation, and public-service demand | Staffing losses, household income disruption, pressure on host services |
| Finance and currency | Capital flows, payment disruption, refinancing pressure, exchange-rate change | Working-capital constraints, debt-service burden, affordability |
| Fiscal allocation | Changed revenues, expenditure priorities, borrowing, transfers | Maintenance funding, procurement, crowding pressures, service access |
| Governance and trust | Administrative disruption, policy uncertainty, coordination changes | Contract execution, compliance, cooperation, investment |
| Psychology and information | Fear, uncertainty, confidence changes, contested narratives | Precautionary purchases, delayed decisions, deposit or investment flows |
| Environment and health | Contamination and damaged productive or service environments | Reduced usable land/water, treatment demand, long recovery lags |

Distinguish immediate damage from cumulative loss of maintenance, inputs, finance, and skilled workers. ICRC reporting describes how protracted conflict can progressively undermine electricity, water, and sanitation services. [ICRC, Urban Services during Protracted Armed Conflict](https://www.icrc.org/en/document/urban-services-protracted-conflict-report).

Propagate indirect effects to trading partners and host communities, including those outside the conflict region. Commodity-market fragmentation can affect countries differently according to production and consumption positions. [IMF, Geoeconomic Fragmentation and Commodity Markets](https://www.imf.org/en/publications/wp/issues/2023/09/28/geoeconomic-fragmentation-and-commodity-markets-539614).

Measure human consequences and distribution separately from spending or output. Increased procurement or reconstruction expenditure does not offset loss of life, displacement, destroyed wealth, or deteriorating essential-service access in a welfare account.

### 11.3 Scenario Branches and Recovery

Each scenario specifies affected geography, duration range, disruption mechanisms, policy assumptions, partner responses, resource availability, and recovery constraints. Probabilities require a stated estimation basis; otherwise report conditional outcomes without invented likelihoods.

Recovery depends on security conditions, usable infrastructure, skilled labor, finance, access to inputs, public administration, and return or resettlement conditions. A ceasefire does not instantly restore supply, and reconstruction spending does not guarantee restored capacity. Include renewed disruption and failed recovery branches.

Compare baseline, disruption without adjustment, and feasible adjustment cases. Options include diversified procurement, maintenance, recycling, substitute inputs, reserve release, financing support, and cooperation. State implementation time, cost, distributional effects, and constraints. Analyze continuity and resilience rather than presuming that dependence should be eliminated at any cost.

## 12. Existential Exposure and System Continuity

### 12.1 Define the Object at Risk

This architecture uses existential exposure only with an explicit object and threshold. It separates threats to businesses, essential-service systems, countries, and humanity; they are not interchangeable levels of the same score.

| Scope | Meaning in the model | Appropriate outputs |
|:---|:---|:---|
| Business or activity | Permanent loss of operational viability | Exit, successor arrangements, unmet service responsibility |
| Population service system | Prolonged inability to maintain defined essential services | Unserved population, service gaps, restoration feasibility |
| National continuity | Severe threat to functioning institutions, basic provisioning, or the continuity of a political-economic arrangement | Separate institutional, territorial, provisioning, and financial assessments |
| Global catastrophe | Multi-region disruption with widespread severe consequences | Conditional cross-country service and recovery scenarios |
| Global existential risk | A scenario threatening humanity's survival or long-term continuation | Explicit scope, specialist assumptions, deep uncertainty, limits of economic inference |

National crisis, government replacement, or territorial change is not automatically population extinction. A catastrophic event is not automatically existential. Severe financial losses alone do not establish either label.

### 12.2 Cascading and Compound Stress

Represent combinations such as conflict plus harvest loss, prolonged energy disruption plus water-service failure, or financial interruption plus import dependence. Record joint assumptions; do not sum standalone losses or multiply independent probabilities when events share causes and dependencies.

UNDRR emphasizes cascading and systemic risk across interconnected systems. This supports testing dependencies and recovery constraints rather than limiting the model to direct losses. [UNDRR, GAR: Our World at Risk](https://www.undrr.org/gar/gar2022-our-world-risk-gar).

Track thresholds for minimum service coverage, institutional operation, available repair resources, and restoration time. These are explicit scenario criteria, not universal forecasts of collapse. Report reversibility, affected cohorts, spatial extent, and uncertainty separately.

Nuclear escalation may be included as a high-level conditional catastrophe scenario. Any estimates of health, environmental, food-system, or recovery consequences require appropriate specialist evidence and declared assumptions. ICRC documents the severe humanitarian consequences and response limitations associated with nuclear-weapons use. [ICRC, Humanitarian Impacts and Risks of Use of Nuclear Weapons](https://www.icrc.org/en/document/humanitarian-impacts-and-risks-use-nuclear-weapons). Inclusion does not imply that every use has an extinction outcome or that an ordinary economic model can estimate such an outcome reliably.

### 12.3 Deep Uncertainty and Model Boundaries

Separate uncertainty about occurrence, scale, propagation, behavior, and recovery. Compare robustness across plausible scenarios; do not collapse deep uncertainty into a precise expected monetary loss.

When institutions, prices, logistics, or settlement systems cease functioning, ordinary market-clearing and price-response assumptions may no longer apply. Flag the boundary and switch only to an explicitly defined continuity model. Allow unknown outcomes and inability to estimate. The platform must not extrapolate normal-time relationships into a claimed quantitative prediction of societal survival.

## 13. Integration with ANT, Needs, and Country Decisions

Resources and conflict modify the evidence used to assess ANT, not its duration or mandatory sequence.

| ANT condition | Resource and geopolitical interpretation |
|:---|:---|
| Creation | New supply capability, processing, agreements, or service arrangements become usable |
| Growth | Productive use expands; dependence, depletion, or concentration may accumulate |
| Maturity / stability | Replacement investment and cooperation sustain reliable service |
| Stagnation / strain | Deteriorating capability, weak diversification, scarcity, or political friction constrains adaptation |
| Contraction / distress | Production loss, disrupted trade, financing pressure, or conflict reduces usable access |
| Death / exit | A specified provider or arrangement ends; resource existence and human need can persist |
| Reset / reorganization | Production, contracts, ownership, trade links, or institutions are rebuilt |
| Adjustment | Maintenance, substitution, diversification, and coordination change exposure at any stage |

The linked execution path is:

**Country resource position → Strategic service dependence → Event or scenario → Production, trade, finance, and opinion effects → Delivered availability → Business and household outcomes → ANT assessment → Adjustment comparison**

A country dashboard shows the resource profile, critical supply chains, fiscal and currency exposure, geopolitical event assumptions, service coverage by cohort, recovery gaps, and ANT evidence. Avoid one opaque national-strength or collapse score.

### Illustrative Cross-Country Scenario

Use fictional Country A, Country B, and Country C to avoid implying current country facts. A supplies an input, B processes it, and C uses the processed product in an essential service. These roles may overlap in a real economy.

1. Establish product balances, processing requirements, ownership, contract rights, and delivered supply.
2. Record agreements, routes, payments, alternative qualified suppliers, and common dependencies.
3. Apply a regional-conflict scenario that disrupts processing or transit for a stated range of time.
4. Estimate inventory drawdown, usable substitute capacity, costs, and financing constraints in each country.
5. Trace service-access effects by cohort in C and employment/fiscal effects in A and B.
6. Test opinion-driven behavior separately from observed shortages and legal restrictions.
7. Compare alternative supply, reserve release, maintenance, cooperation, and recovery assumptions.
8. Report distinct country, sector, and business ANT assessments without treating the conflict as a universal reset.

### Acceptance Criteria for Each Country Model

- Resource quantities distinguish endowment, reserves, output, stocks, and accessible deliveries.
- Processing, energy, water, labor, finance, and route dependencies constrain supply consistently.
- Strategic value has a stated perspective, horizon, evidence, and uncertainty.
- Reported ownership, observed control, and legal claims are separate.
- Conflict scenarios include indirect, cumulative, cross-border, and distributional consequences.
- Existential labels specify the object at risk, thresholds, and limits of inference.
- Adjustments have feasible lead times and do not assume immediate substitution or recovery.
- Linked flows, stock balances, cohort counts, and financial effects reconcile without double counting.
- Historical tests retain source availability, reporting uncertainty, and alternative explanations.
- Country comparisons disclose unequal coverage rather than filling gaps with unsupported estimates.

## 14. Capital, Debt, Currency, and Real Estate

Distinguish financial funding from productive assets. Capital assessment covers quantity, allocation, access, cost, productivity, leverage, maturity, liquidity, currency mismatch, and concentration.

Borrower and creditor records should support governments, households, financial institutions, and nonfinancial businesses. Reconcile gross and consolidated exposures. Track servicing capacity, collateral, fixed or floating rates, refinancing dates, and settlement constraints.

Scenarios examine tightening, restructuring, defaults, inflation, transfers, and investment changes. More capital is not automatically beneficial: the model asks what it finances, who receives it, and whether service capability and productive output improve.

Real-estate analysis separates locations and property types. Inputs include rents, vacancies, affordability, household formation, permits, completions, construction costs, financing terms, and refinancing exposure. Housing is both an asset market and a shelter service; asset appreciation can coincide with worse shelter access.

Model collateral-credit feedback, construction lags, lender losses, buyer expectations, and supplier orders. No fixed real-estate duration is imposed. Debt, property, and capacity cycles may reinforce or offset each other within ANT.

## 15. Psychology and Public Opinion by Market

Represent beliefs, attention, expressed opinion, intentions, and observed behavior separately. Relevant cohorts include customers, workers, managers, depositors, lenders, retail investors, institutional investors, and the wider public.

Every observation identifies target market or business, cohort, geography, topic, information date, expected horizon, and measurement method. Record level, change, disagreement, intensity, persistence, and credibility when supported. Missing opinion evidence is not neutral sentiment.

| Opinion or expectation | Target market | Candidate transmission | Evidence of actual behavior |
|:---|:---|:---|:---|
| Fear of shortages | Food, fuel, water supplies | Precautionary purchases or hoarding | Orders, inventories, household purchases |
| Confidence in future income | Housing and durable goods | Advance or delay commitments | Applications, transactions, cancellations |
| Trust in a bank | Deposits and funding | Withdrawals or movement of balances | Deposit flows, funding mix |
| Belief in a new technology | Capital markets and equipment | Valuation and investment changes | Flows, capital expenditure, adoption |
| Views of a trade partner or policy | Imported products and export sectors | Substitution, boycott, expectations of policy change | Sales mix, procurement, implemented policy |
| Trust in institutions | Essential public services | Cooperation and response to disruptions | Participation and service continuity |

These are hypotheses to test, not automatic effects. Shiller's work motivates examining economically relevant stories; it does not establish a single mood sequence shared by markets. [Shiller, *Narrative Economics*](https://www.nber.org/papers/w23075).

The mechanism is:

**Condition or event → Information exposure → Belief change → Decision → Orders or flows → Prices, services, and business conditions → Revised beliefs**

Distinguish public concern about a trade agreement from its actual implementation. Sentiment can amplify distress or support recovery, but market responses depend on resources, institutions, financing, and feasible alternatives.

Surveys require sampling, question wording, weights, cohort coverage, and methodology records. Public social-media expression is not automatically representative public opinion. Text classification requires evaluated language handling, reproducible feature extraction, and linked evidence. Survey collection changes can affect comparability. [University of Michigan technical documentation](https://data.sca.isr.umich.edu/technical-docs.php).

Compare models with and without sentiment using identical other assumptions. Test reverse causality, common shocks, lead/lag choices, and incremental predictive value. Economic correlation alone does not establish a causal psychological mechanism.

## 16. Classification Bridge: Companies, Activities, Jobs, and Trade

### 16.1 Classify the Object Before Mapping It

The platform connects classifications without assuming they describe the same object. GICS provides a company-centered investment view; NAICS and ISIC describe productive activity; occupational classifications describe work; product classifications describe what is traded or used.

| Object | Native classification | Required link |
|:---|:---|:---|
| Company or issuer | GICS sector, industry group, industry, sub-industry | Company identity, principal activity, establishments and business segments |
| Establishment or productive activity | NAICS; ISIC; national systems such as NACE | Location, activity, output, employment, and parent company |
| Job or worker role | SOC or ISCO | Employing establishment's activity; occupation; hours and worker/job distinction |
| Merchandise import/export | HS, national tariff/export codes; SITC or BEC for analytical views | Product-to-producing-activity concordance; reporter, partner, flow, and use |
| Services import/export | EBOPS and relevant service-product categories | Service-to-activity mapping with explicit allocation assumptions |
| Output or intermediate input | CPC or national product classifications | Supply-and-use tables linking products to industries |
| Institutional account | Corporations, government, households, NPISH and relevant subsectors | Resident institutional unit, instrument, transaction, and counterparty |

MSCI assigns each company one classification at each GICS tier based on its principal business activity. That is different from allocating its operations across activities. [MSCI GICS methodology and structure](https://www.msci.com/indexes/index-resources/gics). NAICS is an establishment-based system; detailed national codes require their jurisdiction and edition. [US Census NAICS](https://www.census.gov/naics/). International activity and product concordances should use the applicable UN tables. [UNSD economic classifications](https://unstats.un.org/unsd/classifications/Econ).

Retain two parallel company views: its official GICS assignment, where available, and its estimated operational exposure by activity. An inferred exposure is not an official GICS reclassification. Do not assign all jobs or foreign production to the parent's headquarters or stock-exchange location.

### 16.2 GICS-to-NAICS Reference Crosswalk

This is an **indicative, many-to-many reference table**, not an official equivalence or exhaustive machine-ready concordance. Codes refer to the US NAICS manual linked below. “Selected” means that only relevant detailed activities map to that row; assignment requires company/activity evidence. Every row is provisional until evaluated at the needed detail.

| GICS code and sector | Illustrative NAICS anchors | Allocation boundary to resolve |
|:---|:---|:---|
| 10 Energy | 211, selected 2121 and 2131, 3241, 486 | Distinguish extraction, processing, equipment/services, transport, and electricity |
| 15 Materials | 2122–2123, 322, selected 325, 327, 331 | Split pharmaceuticals, household products, and finished industrial goods |
| 20 Industrials | 23, selected 332–336, 42, 48–49, 54, 56 | Split consumer manufacturing, technology, energy transport, and specialist distribution |
| 25 Consumer Discretionary | Selected 313–316, 3361–3363, 337, 339, 44–45, 61, 71–72 | Split staples, media, health activities, and public/nonmarket provision |
| 30 Consumer Staples | Selected 11, 311–312, 3256, 424, 44–45 | Food, household products, and relevant distribution; not all agriculture or retail |
| 35 Health Care | 3254, selected 3345 and 3391, 621–623, 524114 | Split devices, services, insurers, research, and social assistance |
| 40 Financials | Selected 52 | Distinguish banks, insurers, capital markets, payments, and mortgage REITs |
| 45 Information Technology | Selected 334, 5132, 5182, 5415 | Split medical electronics, entertainment software, media, and telecom |
| 50 Communication Services | Selected 512–513, 516–517, 519290, 5418 | Split media, gaming, advertising and telecom from other software/infrastructure services |
| 55 Utilities | Selected 221 | Distinguish utility provision from equipment, construction, and fuel extraction |
| 60 Real Estate | Selected 531 | Property operations and equity REITs differ from construction and mortgage finance |

Reference definitions: [MSCI GICS sector definitions](https://www.msci.com/www/product-documentation/gics-sector-definitions/0164092548) and [US Census NAICS manual](https://www.census.gov/naics/reference_files_tools/2022_NAICS_Manual.pdf). The proposed allocation boundaries are architectural judgments, not an official crosswalk supplied by either organization.

Examples needing particular care include diversified manufacturers, retail groups, payment processors, biotechnology research, health insurers, streaming businesses, game publishers, and REIT structures. Use detailed definitions and reported operations rather than matching names or treating a broad code as exclusive to one GICS sector.

NAICS 92 public administration has no general GICS equivalent. Public education, unpaid care, household production within statistical boundaries, nonprofits, and informal activity require explicit representation even when no listed-company analogue exists. Preserve `OutsideGICSScope`, `Unmapped`, `Ambiguous`, and `Unavailable` separately. These residuals must remain in national totals where applicable.

### 16.3 Granular Concordance Contract

Every mapping edge records source and target system, code, jurisdiction, effective period, definition source, relationship type, allocation basis, weight, confidence, reviewer status, and unresolved residual. Relationship types include exact for the specified scope, partial overlap, broader/narrower, and inferred allocation.

Operational targets may reach six-digit NAICS, GICS sub-industries, HS six-digit or national product detail, and detailed occupations only when evidence supports that precision. A code with many digits is not proof of a precise mapping.

For an additive measure, define weights specific to measure, period, geography, and scope:

`Target amount = sum(source amount × applicable allocation weight)`

Weights are nonnegative, and target weights plus explicit residual sum to one for each source allocation. Revenue weights cannot silently allocate employment, value added, assets, or imported inputs. Multiple mappings must not reproduce the full source amount in every target. Validate weighted totals against original totals.

For rates, margins, productivity, prices, and indexes, map compatible numerators/denominators or follow the index methodology; do not sum ratios. A reverse crosswalk is not automatically the inverse of the forward weights.

### 16.4 Jobs and Trade Linkage

Jobs require both occupation and employing activity. A programmer at a bank is not automatically an Information Technology-sector job. Industry-occupation matrices provide the appropriate bridge; projections must remain distinct from observed employment. [BLS industry and occupational data](https://www.bls.gov/emp/data/occupational-data.htm).

Merchandise trade follows **HS/product → producing activity → sector view**, with exporter/importer identity as a separate dimension. A wholesaler's exports are not necessarily wholesale production, and imported goods do not identify the domestic sector using them. Link destination use through supply-and-use evidence. US trade concordances illustrate the product-to-activity bridge. [Census trade concordances](https://www.census.gov/foreign-trade/data/dataproducts/concordance).

Services trade follows **EBOPS/service → possible supplying activities → allocated sector view**. Travel spending can span accommodation, transport, retail, and other activities. Balanced datasets include estimation and reconciliation that must remain distinguishable from reported values. [OECD–WTO balanced trade statistics](https://www.oecd.org/en/data/datasets/oecd-balanced-trade-statistics.html).

Retain domestic exports versus re-exports, goods versus services, origin versus consignment, valuation basis, and changes of ownership versus border movement. Partner asymmetries and product-use uncertainty stay visible. Use value-added trade estimates to complement gross flows, not add them to gross exports.

## 17. International Economic Statistics Reference Catalog

This catalog identifies established sources for building the platform. It does not claim complete, equally current coverage for every country, indicator, or sector. Cadence is indicative; publication lags and available detail must be read from each series. Many international organizations republish national statistics, so two portals can contain the same underlying observation.

| Source and direct link | Statistics used to describe activity or conditions | Typical grain/cadence | Main use and limitation |
|:---|:---|:---|:---|
| [UN national accounts](https://unstats.un.org/unsd/snaama/index) | GDP, value added, consumption, investment, national income | Country/activity; mainly annual | Country/world production anchor; limited high-frequency detail |
| [World Bank WDI](https://datatopics.worldbank.org/world-development-indicators/) | Output, prices, trade, population, access, development | Country; mostly annual | Broad comparison; indicator sources and years differ |
| [IMF datasets](https://data.imf.org/datasets) | Prices, monetary/financial indicators, external accounts, fiscal statistics | Country/institution; monthly to annual | Macro context; choose series explicitly and separate forecasts |
| [IMF balance of payments](https://data.imf.org/Datasets/BOP) | External goods/services, income, transfers, financial transactions | Country/transaction; quarterly or annual | External flow accounts; not cash receipts/payments |
| [IMF government finance](https://data.imf.org/Datasets/QGFS) | Revenue, expense, financing, assets/liabilities | Government subsector; quarterly and annual | Fiscal accounts; central government is not total economy |
| [IMF government cash statement](https://data.imf.org/en/Datasets/GFS_SSUC) | Sources and uses of government cash | Government; reporting-dependent | Liquidity view; country coverage and perimeter vary |
| [OECD nonfinancial accounts](https://www.oecd.org/en/data/datasets/gdp-and-non-financial-accounts.html) | Production, income, consumption, saving | Country and institutional sector; quarterly/annual | Integrated income accounts; coverage uneven globally |
| [OECD financial accounts](https://www.oecd.org/en/data/datasets/financial-accounts-and-balance-sheets.html) | Assets, liabilities, financing, net worth | Institutional sector/instrument; quarterly/annual | Balance-sheet reconciliation; valuation and coverage matter |
| [BIS statistics](https://www.bis.org/statistics) | Credit, banking, securities, debt service, property prices, exchange rates | Country/sector/instrument; varying | Financial exposure; some measures include estimation |
| [ILOSTAT](https://ilostat.ilo.org/data/) | Employment, unemployment, hours, earnings, informality | Activity/occupation/cohort; varying | Labor contribution and access; persons, jobs, and modeled estimates differ |
| [UN Comtrade](https://comtradeplus.un.org/TradeFlow/NIC) | Merchandise trade values and quantities | Reporter/partner/product; monthly/annual | Goods flows; mirror-data and classification differences |
| [OECD–WTO BaTIS](https://www.oecd.org/en/data/datasets/oecd-balanced-trade-statistics.html) | Bilateral services trade by category | Country pair/service; annual | Services coverage; estimates and balancing are explicit |
| [OECD input-output](https://www.oecd.org/en/data/datasets/input-output-tables.html) and [TiVA](https://www.oecd.org/en/topics/sub-issues/trade-in-value-added.html) | Production networks and embodied value added | Country/activity; annual benchmarks | Indirect dependencies; coefficients can lag current conditions |
| [UNIDO industrial production](https://stat.unido.org/data/table?dataset=iip) | Industrial production indexes | Country/industry; monthly or quarterly | Manufacturing momentum; an index is not revenue or total welfare |
| [FAOSTAT](https://www.fao.org/faostat/en/) | Agricultural output, inputs, trade, prices, food indicators | Country/product; mostly annual, some monthly | Food/resource accounts; local access needs additional data |
| [IEA energy data](https://www.iea.org/data-and-statistics/data-tools/energy-statistics-data-browser) | Supply, transformation, consumption, energy balances | Country/fuel; mostly annual, selected faster series | Energy dependency; detailed access conditions vary |
| [USGS minerals](https://www.usgs.gov/centers/national-minerals-information-center/mineral-commodity-summaries) | Mineral production, trade, reserves and related measures | Country/commodity; annual | Resource context; estimates are not immediately deliverable supply |
| [World Bank wealth accounts](https://www.worldbank.org/en/publication/the-changing-wealth-of-nations) | Produced, natural and human capital; external asset position | Country/asset; periodic | Sustainability companion; asset boundaries differ from core accounts |
| [World Bank PIP](https://pip.worldbank.org/home) | Poverty, income/consumption distribution | Country/household survey | Distribution; survey years and concepts differ |
| [UNDP human development](https://hdr.undp.org/data-center) | Health, education, income and inequality measures | Country; annual reporting | Outcome dashboard; index changes can conceal component differences |
| [WHO data](https://data.who.int/) | Population health and service-related indicators | Country/indicator; varying | Needs outcomes; not a real-time service continuity monitor |
| [OECD business confidence](https://www.oecd.org/en/data/indicators/business-confidence-index-bci.html) | Survey-based production/orders/stocks expectations | Country; typically monthly | Expectations; scope does not cover every sector or population |
| [Eurostat national accounts](https://ec.europa.eu/eurostat/web/national-accounts) | Regional harmonized output, income and related accounts | European country/activity; quarterly/annual | Regional detail; not worldwide coverage |
| [BEA economic accounts](https://www.bea.gov/data/economic-accounts), [Federal Reserve Z.1](https://www.federalreserve.gov/releases/z1/), [Census NAICS](https://www.census.gov/naics/) and [BLS](https://www.bls.gov/emp/data/occupational-data.htm) | US industry, production, financial, and labor detail | Multiple linked statistical units | Detailed implementation example; do not assume other countries match it |

Use the previously linked WTO agreement, UCDP conflict, FAO water, and opinion sources alongside this catalog. Country statistical offices, central banks, customs authorities, business registers, and public-service operators remain primary inputs where international aggregates are insufficient.

### Series-Level Metadata and Comparability

Each selected series stores publisher, originating producer, dataset/series ID, query or download location, definition, unit, geography, classification, reference period, release time, seasonal adjustment, price basis, valuation, coverage, revision status, and access terms. Distinguish actual, provisional, estimated, interpolated, nowcast, forecast, and scenario values.

Maintain separate comparable panels rather than pretending one universal panel exists at maximum detail. Compare periods and economic boundaries consistently. Use local currency for local accounts; use declared exchange-rate conventions for financial aggregation and appropriate purchasing-power comparisons for real living standards. PPP conversions do not measure capacity to pay foreign-currency debt.

The newer SNA and BPM standards do not imply every published country series already follows them. Store each series' actual accounting basis and bridge differences explicitly. [UN SNA standard and implementation resources](https://unstats.un.org/unsd/nationalaccount/sna2025.asp); [IMF BPM resources](https://www.imf.org/en/data/statistics/bpm).

## 18. Improvements to Measuring Effective Economic Status

“Effective status” means the economy's demonstrated ability to produce, distribute, finance, maintain, and restore useful services. Report activity, balance-sheet resilience, household access, strategic dependence, and adaptability separately; GDP or equity prices alone cannot supply that assessment.

The following are proposed improvements, not claims that the measures are absent everywhere. Some exist locally or intermittently and need broader coverage or harmonization.

| Priority | Improvement or additional statistic | Proposed definition or output | Collection route and key limitation |
|:---|:---|:---|:---|
| 1 | Classification coverage | Share of each measure mapped, ambiguous, and outside scope | Concordance audit; avoid implying estimated detail is observed |
| 1 | Essential-service access gaps | Population below defined service level, by need/location/cohort | Operator and household data; minimums need context and quality checks |
| 1 | Essential-budget pressure | Cost of a defined local needs basket relative to disposable resources | Prices and household surveys; distinguish renters/owners and local conditions |
| 1 | Business liquidity distribution | Share of firms unable to meet near-term commitments under stated scenarios | Confidential accounts/surveys; aggregate ratios conceal distressed tails |
| 1 | Debt maturity and currency exposure | Scheduled service and refinancing by borrower, maturity, and currency | Supervisory and financial data; private debt gaps remain explicit |
| 1 | Usable buffer and replacement time | Qualified stock cover compared with restoration/substitution lead time | Providers and supply-chain surveys; inaccessible stock excluded |
| 1 | Statistical timeliness and reliability | Age, revisions, coverage, and uncertainty per dashboard measure | Publication history; stale data are not current observations |
| 2 | Maintenance and capital adequacy | Required versus completed replacement/maintenance, with service outcomes | Operator/asset surveys; distinguish accounting depreciation from maintenance need |
| 2 | Job quality and labor use | Hours, real pay, underemployment, stability, skill mismatch, informality | Labor and employer surveys; persons and jobs not interchangeable |
| 2 | Small/private/unlisted activity | Output, payroll, births/deaths, investment and liquidity outside listed firms | Registers, surveys, tax records where authorized; coverage adjustments needed |
| 2 | Common dependency concentration | Exposure to shared processors, routes, ownership, or financing channels | Supplier networks plus official input-output data; avoid double counting |
| 2 | Domestic value captured | Local value added, income retained, taxes and investment associated with trade | Linked enterprise/trade accounts; profits booked locally may differ from activity |
| 2 | Household resilience distribution | Liquid resources, arrears and needs coverage under shocks | Household finance surveys; averages conceal access gaps |
| 2 | Opinion-to-action gap | Difference between stated intentions and observed actions by cohort | Matched aggregate surveys/behavior; privacy and causal limits |
| 3 | Natural-capital maintenance | Depletion/degradation, replenishment and service consequences | Environmental accounts; monetary and physical measures kept distinct |
| 3 | Unpaid care and adaptive capability | Time devoted to care, learning, repair, and community support | Time-use and skills surveys; satellite accounts rather than silent GDP additions |
| 3 | Recovery performance | Actual service restoration versus planned time and cost | Event and operator records; account for severity and recurrence |
| 3 | High-frequency activity signals | Payments, freight, electricity, orders and vacancy indicators | Authorized aggregates; deflate, classify, and benchmark before use as nowcasts |

For every proposed statistic define its decision use, numerator/denominator, population, frequency, source, uncertainty, collection burden, and validation test. Use representative, privacy-preserving aggregates. New digital data should supplement benchmarks rather than automatically replace surveys or national accounts.

Connect these measures to ANT through explicit state evidence: growth with deteriorating service access, stable output with adequate maintenance, or asset appreciation with worsening liquidity must be distinguishable. Retain conflicting signals instead of forcing one economic-health score.

## 19. Integrated Statements from Business to Planet

### 19.1 Common Questions, Different Accounting Boundaries

Use the familiar business statement package as the presentation pattern: performance over a period, assets and obligations at a date, financing/liquidity movements, and changes in equity or net worth. These are distinct statements in business reporting. [SEC financial statement guide](https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide).

At higher levels, translate the questions into national-account concepts rather than rename a country as a company. A country is not its government; GDP is not sales or profit; wages are both business expenses and household income. The country's industry view and institutional-sector view are separate dimensions that must reconcile.

| Statement question | Business | Sector / market | Country | World |
|:---|:---|:---|:---|:---|
| What activity and income occurred? | Sales, costs, earnings | Output, intermediate use, value added, compensation, surplus | Production, national income, distribution, consumption and saving | World value added, income, consumption and saving |
| What is owned and owed? | Assets, liabilities, equity | Asset/liability positions with intra-group claims identified | Nonfinancial assets, financial claims/obligations, national net worth | Consolidated positions, productive/natural assets and gross exposure network |
| How was activity financed? | Operating, investing and financing cash flows | Cash evidence where available plus capital/financial accounts | Capital account, financial account, external accounts; government cash separately | Cross-country financial-flow matrix and global investment/saving reconciliation |
| Why did wealth change? | Retained earnings, contributions, distributions, other changes | Saving, investment, revaluation, other changes | Changes in net worth with valuation and volume effects | Global stock-flow reconciliation and coverage residuals |
| Can useful activity continue? | Liquidity, maintenance, supply and staffing | Capacity, dependencies, access and business distribution | Essential services, institutions, external finance and resources | Cross-border dependencies, ecological and recovery constraints |

The SNA supplies the integrated national-account framework; financial and nonfinancial accounts must remain linked. [UN System of National Accounts](https://unstats.un.org/unsd/nationalaccount/sna2025.asp). The US integrated macroeconomic accounts provide an operational example linking production, income, financing, asset changes, and net worth. [Federal Reserve integrated accounts](https://www.federalreserve.gov/releases/z1/current/z1_tables_description.pdf).

### 19.2 Business Example: Three Statements That Reconcile

Illustrative units only; this is not a company's filing. Assume no currency effects, revaluations, disposals, or noncash financing. Cash interest and taxes equal the period expenses. Net operating working assets increase by 3; debt increases by 5 and dividends are 3.

| Simplified income statement | Amount |
|:---|---:|
| Revenue | 100 |
| Purchased intermediate goods/services | (40) |
| Employee compensation | (30) |
| Depreciation | (5) |
| Operating profit | 25 |
| Interest | (3) |
| Income tax | (4) |
| Net income | 18 |

| Cash-flow illustration | Amount |
|:---|---:|
| Net income | 18 |
| Add depreciation | 5 |
| Increase in net operating working assets | (3) |
| Operating cash flow | 20 |
| Capital expenditure | (12) |
| Investing cash flow | (12) |
| New borrowing less repayments | 5 |
| Dividends | (3) |
| Financing cash flow | 2 |
| Net cash increase | 10 |
| Opening / closing cash | 10 / 20 |

| Simplified balance sheet | Opening | Closing |
|:---|---:|---:|
| Cash | 10 | 20 |
| Net operating working assets | 20 | 23 |
| Net property/equipment | 70 | 77 |
| Total net assets before debt | 100 | 120 |
| Debt | 40 | 45 |
| Equity | 60 | 75 |

For readability, operating working assets are net of operating liabilities; a full balance sheet displays both sides gross. Equity reconciles as 60 + 18 − 3 = 75; equipment reconciles as 70 + 12 − 5 = 77. The cash-flow classifications are illustrative; preserve the applicable accounting policy for actual filings. [IAS 7](https://www.ifrs.org/issued-standards/list-of-standards/ias-7-statement-of-cash-flows/).

The business's simplified value added before depreciation is 100 − 40 = 60. It consists of compensation 30 plus gross operating surplus 30 under these assumptions; it is not net income 18. Statistical accounts may require further valuation and production-boundary adjustments.

### 19.3 Aggregating Businesses into Sectors and Markets

Use establishments and activity allocations for production and employment; use institutional units for financing and ownership. Show both gross transactions and a clearly defined consolidated view. Do not allocate a group's complete balance sheet to each operating segment.

If an upstream business produces inputs worth 40 with no purchased intermediates and the example business produces final output of 100 using those inputs, combined gross output is 140, intermediate use is 40, and value added is 100. Summing sales as though it were GDP would overstate production contributed by the two businesses. This toy chain excludes taxes, imports, and other activities.

At each sector/market level, report output and value added, labor and hours, operating surplus, investment, assets/liabilities, financing and cash coverage where known, and essential-service contribution. Preserve within-sector flows for network analysis; eliminate them only in the specified consolidation view.

Financial-sector output requires its own statistical treatment. Loan issuance is not output, bank interest receipts are not simply ordinary sales, and insurance premiums are not all insurance service output. Public/nonmarket production and household enterprises require their appropriate statistical treatment rather than listed-company proxies.

### 19.4 Country Income and Capital Statements

Maintain both activity accounts and the institutional accounts of nonfinancial corporations, financial corporations, general government, households, and nonprofit institutions serving households. Include residents' relevant activity irrespective of listing status, and treat nonresident activity through the external accounts.

An implementation should calculate and reconcile:

1. **Production:** output minus intermediate consumption equals gross value added; product taxes less subsidies bridge to GDP at market prices.
2. **Primary income:** GDP plus net primary income from abroad gives gross national income.
3. **Disposable income:** add net current transfers from abroad; subtract final consumption to obtain gross saving.
4. **Capital use:** gross saving plus net capital transfers less gross capital formation and net acquisitions of nonproduced nonfinancial assets gives net lending/borrowing.
5. **Financial counterpart:** net acquisition of financial assets less net incurrence of liabilities gives the financial-account measure of net lending/borrowing.

Show discrepancies between the capital and financial measures; do not silently force them to agree. The two routes are described in [OECD net lending/borrowing methodology](https://www.oecd.org/en/data/indicators/net-lendingborrowing-by-sector.html). Gross-versus-net measures must apply the declared accounting framework consistently, including consumption of fixed capital and applicable resource-depletion treatment.

National consumption is not a business operating expense, and national saving is not corporate profit. Taxes and transfers often redistribute income inside the country; they must not be added again as newly produced output.

### 19.5 Country Flow-of-Funds and Liquidity Statements

Use a financial account by instrument and counterparty for the total economy, alongside external transactions and international investment positions. Balance-of-payments accounts are generally accrual-based; the current-account balance is not operating cash flow and the financial account is not a change in a national cash drawer. [IMF balance-of-payments framework](https://www.imf.org/en/data/statistics/bpm).

Show currency and deposits, debt securities, loans, equity, relevant insurance/pension positions, derivatives, trade credit, and other instruments under the applicable definitions. Keep gross financing, refinancing needs, liquid buffers, and net lending separate. Debt issuance finances activity but is not income; principal repayment is not a production expense.

Provide a **liquidity companion** only where actual cash evidence exists: government sources/uses of cash, business-sector cash aggregates, household liquidity, banking liquidity, and usable external reserves. These are different perimeters and cannot simply be summed. Government cash reporting has an explicit sources-and-uses framework. [IMF government cash methodology](https://www.elibrary.imf.org/display/book/9781498343763/ch004.xml).

For a specified cash-reporting perimeter:

`Closing cash = opening cash + cash receipts - cash payments + separately identified valuation/other adjustments`

The total-economy report must label which items are observed cash, accrual flows, estimates, or unavailable. National income and credit totals cannot manufacture a missing cash-flow statement.

### 19.6 Country Balance Sheet and Changes in Net Worth

Report produced and recognized nonproduced nonfinancial assets, financial assets, liabilities, and net worth under the declared asset boundary. Eliminate matched resident-to-resident claims only for a consolidated national view; retain them in the gross institutional matrix to show leverage and exposure. Separate sovereign-government debt from total resident liabilities.

For every stock account:

`Closing stock = opening stock + transactions + revaluations + other volume changes`

At national level, changes in net worth include saving and capital transfers, holding gains/losses, and other asset changes. Disaster destruction or discovery/reclassification of resources must not be mislabeled as cash spending or ordinary income.

Maintain human-capital, ecosystem-service, and broader wealth measures in linked supplementary accounts where they lie outside the core accounting boundary. Do not add overlapping capitalized income estimates to the same assets again. [OECD financial accounts and balance sheets](https://www.oecd.org/en/data/datasets/financial-accounts-and-balance-sheets.html); [World Bank wealth accounts](https://www.worldbank.org/en/publication/the-changing-wealth-of-nations).

### 19.7 Illustrative Country Reconciliation

This is a separate hypothetical economy, not a scaling of the business example. Assume no product-tax complications, capital transfers, nonproduced-asset transactions, resource depletion, valuation changes, or other volume changes. Use a consolidated national perimeter; financial positions below are external.

| Income and capital account | Amount |
|:---|---:|
| GDP | 100 |
| Net primary income from abroad | 2 |
| Gross national income | 102 |
| Net current transfers from abroad | 1 |
| Gross national disposable income | 103 |
| Final consumption | (80) |
| Gross saving | 23 |
| Gross capital formation | (25) |
| Net lending / borrowing | −2 |

Net exports are −5, so expenditure GDP is 80 + 25 − 5 = 100. The external current balance is −5 + 2 + 1 = −2. Net external financial-asset acquisition of 3 and liability incurrence of 5 also give −2.

| Balance-sheet reconciliation | Opening | Change | Closing |
|:---|---:|---:|---:|
| Nonfinancial assets | 200 | 25 investment − 5 depreciation = 20 | 220 |
| External financial assets | 50 | 3 | 53 |
| External liabilities | 70 | 5 | 75 |
| National net worth | 180 | 18 | 198 |

Net saving is 23 − 5 = 18, matching the increase in net worth under these assumptions. None of these numbers establishes national cash receipts, available government funds, or household access without additional evidence.

### 19.8 World-Level Statements

Aggregate country accounts with consistent geography, residency, time, valuation, and currency conversion. Include territories and relevant international organizations without overlap. Keep estimates for missing coverage separate from observed data.

For a fully covered and reconciled world perimeter, cross-border exports/imports and counterpart income/transfers offset; external balances have no outside economy against which to accumulate. World net lending/borrowing should reconcile toward zero, and world saving and investment should reconcile under the full capital-account definitions. Published asymmetries are statistical discrepancies, not evidence of trade with an external planetary counterparty.

World output is the sum of compatible value added, not corporate revenue plus exports. Do not sum country-and-region aggregates together. Chain-linked volume measures may not be additive; use an explicit aggregation method for real growth. Market-exchange-rate and PPP totals answer different questions.

A consolidated world balance sheet eliminates matched financial claims and counterpart liabilities, including cross-border ownership claims where applicable. Retain instruments without a corresponding liability, such as monetary gold, according to the accounting standard. Real productive assets do not disappear when financing claims are consolidated.

Keep a separate gross exposure matrix: netting a lender's asset against a borrower's liability does not remove default, maturity, currency, or distributional risk. A hypothetical country's net borrowing of 2 has counterpart net lending of 2 elsewhere in a reconciled example; gross borrowing and lending can be much larger.

There is no single world bank account or universal corporate-style world cash-flow statement. Report global transactions, saving, investment, financing networks, liquidity distribution, and reconciliation residuals. Money creation is not itself production or net world wealth creation; distinguish financial claims from the services and assets they finance.

### 19.9 Reporting Package and Acceptance Checks

Every hierarchy level presents: activity/income statement, balance sheet, capital and financing statement, available cash/liquidity companion, changes in net worth, needs/resource outcomes, and reconciliation notes. Country/world presentations disclose any unavailable statement instead of filling it with unsupported proxies.

Acceptance checks include:

- Additive mapping totals reconcile with source totals and an explicit residual.
- Companies, establishments, occupations, and traded products retain their distinct identities.
- Industry and institutional-sector views are not added together as separate economies.
- Gross output, value added, income, cash flows, and financing are not conflated.
- Business and national worked examples balance arithmetically.
- Assets/liabilities reconcile through transactions, valuations, and other changes.
- Domestic and cross-border counterparty eliminations use matching perimeters.
- Government statements remain separate from country statements.
- World totals avoid duplicate regional aggregates and disclose global discrepancies.
- Better financial performance does not automatically override deteriorating essential-service or distributional outcomes.

## 20. Model Contract and Evidence

Every named model defines purpose, scope, target variables, model families, inputs, transformations, assumptions, equations or rules, output meaning, applicability, uncertainty, and evaluation criteria. Classification mappings, measurement-specific allocation weights, statistical-unit boundaries, institutional counterparties, accounting perimeters, and consolidation rules are explicit model inputs.

Each model pins the applicable measure definitions, factual producers, calculation dependencies and node bindings from Sections 31–33. Each model exposes behavior to describe itself, validate inputs, normalize quantities, build context, execute, explain results, and evaluate performance. Domain logic is independent of storage vendors and presentation frameworks.

Inputs identify units, currencies, nominal or real basis, reference period, geography, classifications, and aggregation rules. Distinguish observations, accounting identities, estimates, behavioral assumptions, and scenario choices.

Every observation retains source, reference period, publication time, ingestion time, vintage, quality flags, and transformations. Historical analysis uses information available at its declared cutoff. Later reconstructions are labeled separately.

Maintain separate data objects for needs, services, providers, cohorts, economic entities, products, country resource accounts, conversion stages, strategic resource assessments, geopolitical events, continuity thresholds, trade agreements, dependency links, cycle assessments, transition events, model specifications, scenarios, run manifests, outputs, and evaluations. Agreement and opinion evidence must be traceable to the same degree as financial data.

### 20.1 Minimum Executable Data Contracts

The following are proposed implementation requirements. Each record has a stable identifier and schema version; corrections preserve prior evidence and the lineage of derived results.

| Record | Minimum content | Rejection or qualification rule |
|:---|:---|:---|
| Observation | Series/source ID, value or missing status, unit, period, geography, statistical unit, publication time, vintage, and accounting basis | Missing is not zero; incompatible units or boundaries cannot enter the same total |
| Allocation set | Source observation or scope, target codes, measure, period, geography, weights, residual, mapping release, and evidence | Reject negative weights or totals outside declared tolerance; retain unmapped residual |
| Account line | Perimeter, statement, account/instrument, counterparty where known, stock date or flow period, valuation, amount, and source lineage | Reject stock/flow mixing; qualify unmatched counterparties and source discrepancies |
| Shared measure definition | Stable identity, name, purpose, meaning, units, grain, time/accounting basis, applicability and aggregation contract | A display name alone cannot identify a calculable economic measure |
| Fact/calculation producer | Source/extraction and revision rules, or pinned dependencies/formula, with lineage and quality rules | Source observations and calculated results remain distinct producers |
| Indicator definition | Specialized measure definition with target/horizon, timing, direction and threshold policy | Denominator/status rules follow the definition; thresholds require a stated basis |
| Scenario intervention | Variable, affected entities, onset, duration, units, baseline reference, and assumed mechanism | Reject interventions outside model scope or incompatible with the baseline units |
| Result | Run ID, output definition, scope, value/status, evidence coverage, uncertainty meaning, and diagnostics | A failed check cannot yield an unqualified accepted result |

Store missing-value reasons separately: not collected, unavailable from source, suppressed, not applicable, and failed validation. Store provenance type separately from release status: an estimate can also be provisional. A scenario value remains distinguishable from an observed value even when their numbers match.

### 20.2 Reconciliation and Evidence Gates

Each executable check declares its formula, scope, absolute and relative tolerance where applicable, severity, and diagnostic output. Tolerances follow the scale and precision of inputs; a single global tolerance is insufficient.

- **Contract gate:** identity, dimensions, units, and required dependencies are valid. Violations block the affected calculation.
- **Allocation gate:** each additive source amount equals allocated amounts plus residual within the declared tolerance. Failed allocation blocks that aggregate.
- **Accounting gate:** statement identities and stock-flow bridges produce explicit residuals. Published statistical discrepancies are preserved; implementation arithmetic errors block the affected statement.
- **Evidence gate:** coverage, age, and comparability meet the indicator's declared requirements. Failure produces a qualified result or `InsufficientEvidence` according to the model contract.
- **Interpretation gate:** descriptive, scenario, forecasting, and causal claims have the required evaluation status. Running successfully does not grant predictive or causal validity.

Evaluate gates per output and summarize them at run level. A missing liquidity series need not suppress valid production accounts, but the report must identify the unavailable liquidity conclusion. Never make an account balance by replacing its discrepancy with an unrecorded adjustment.

## 21. Execution and Results

**Select named model → Freeze evidence and scenario → Validate → Normalize → Resolve resources, event assumptions, dependencies, and trade conditions → Execute linked models → Reconcile accounts → Assess needs and ANT transitions → Evaluate uncertainty → Save results → Render reports**

Feedback loops use explicit time steps, stopping conditions, and diagnostics. Mixed-frequency models specify aggregation and interpolation; interpolation does not create evidence. Fast disruptions to essential services may need finer time steps than long-horizon institutional analysis.

Results include:

- Economic estimates and scenario comparisons.
- Classified activity, employment and trade with mapping coverage and residuals.
- Integrated income, balance-sheet, capital, financing and available cash statements.
- Essential-service coverage and cohort access.
- ANT state assessments, underlying cycle states, and transition explanations.
- Trade and political transmission paths.
- Capital, currency, and concentration exposures.
- Sentiment contributions and competing interpretations.
- Uncertainty, sensitivity, missing evidence, and diagnostics.

Execution status is separate from economic condition: `Completed`, `CompletedWithWarnings`, `InvalidInput`, `InsufficientEvidence`, `NotConverged`, `Failed`, or `Cancelled`. A simulated contraction is not a software failure. Scenario ranges are not labeled as calibrated probabilities unless justified.

Reports consume authoritative results rather than independently recomputing them. A reader can trace a reported outcome through assumptions, mechanisms, and evidence to the affected need, sector, business, or country relationship.

## 22. Platform Components

| Component | Responsibility |
|:---|:---|
| Application host | Startup, configuration, access controls, dependency composition |
| Economic registry | Hierarchy, entities, classifications, corporate and geographic relationships |
| Country resources service | Endowments, reserves, production, processing, usable stocks, access, and physical balances |
| Strategic assessment service | Criticality, substitution, dependencies, buffers, and recovery feasibility |
| Geopolitical and continuity service | Events, conflict scenarios, cascading effects, continuity thresholds, and uncertainty |
| Needs and services registry | Needs, minimum service definitions, providers, cohorts, access metrics |
| Evidence platform | Sources, snapshots, provenance, transformations, quality assessment |
| International relationships service | Agreements, policy events, trade conditions, financial and physical links |
| Shared economic domain | Quantities, stocks, flows, balance sheets, exposures, time |
| Measure definition registry | Shared names, purposes, meanings, units, applicability, factual producers, calculation formulas and immutable versions |
| Node measure-set service | World/country/market/sector/company bindings, reusable packages and validated overrides |
| Shared calculation engine | Typed dependency execution, aggregation, status propagation, reconciliation and explainable results |
| Classification and concordance service | Company/activity/job/product mappings, allocation weights, coverage and residuals |
| Statistical catalog service | Series discovery, source metadata, observation status, comparability, and publication history |
| Integrated accounts service | Activity, capital, financial and balance-sheet accounts; cash companions and reconciliations |
| Model registry | Named models, theory definitions, fixed specifications, applicability |
| Cycle and ANT engine | Native cycle assessments, common state mapping, transitions, adjustment paths |
| Opinion and expectations service | Cohort-specific observations and reproducible derived features |
| Scenario workspace | Baselines, interventions, alternative assumptions, comparisons |
| Execution service | Scheduling, coupling, feedback, reconciliation, diagnostics |
| Evaluation service | Benchmarks, historical testing, robustness, counterevidence |
| Infrastructure | Persistence, external adapters, export, backup, recovery |
| Market evidence and source registry | Form editions, source availability, capture schedules, data entitlements and archive policies |
| Security and institutional registry | Dated identifiers, listings, corporate actions, GICS assignments, manager/fund/owner relationships |
| Market activity service | Ticker and sector measures, leading/current/trailing context, disclosure windows, coverage and flags |
| Historical archive and replay | Immutable originals, revisions, as-of snapshots, backup and reproducibility |
| Presentation and reporting | Navigation, dashboards, evidence inspection, explanations, comparison |

Begin as a modular application. Expensive models may execute in separate workers while retaining the same contracts. Modules depend on domain abstractions; the host connects implementations. UI code does not contain economic equations.

## 23. Integrated Scenario: Water Continuity and Trade Disruption

This is an illustrative workflow, not a claim about any current country or agreement.

1. Select a country and local water market, treatment providers, electricity suppliers, and households.
2. Map safe-water delivery to power, treatment inputs, pumps, labor, payment systems, and logistics.
3. Identify foreign suppliers, concentration, substitute sources, stock cover, and replenishment time.
4. Apply a scenario that changes agreement eligibility, border delay, or an input restriction.
5. Resolve effective dates and eligible products; keep speculative future policy separate.
6. Estimate inventory drawdown, delivered costs, provider finances, and service coverage.
7. Test whether public concern changes household purchases, trust, or provider responses.
8. Assess cohorts by affordability and access rather than national average supply alone.
9. Compare adjustment through alternative suppliers, working capital, technical substitution, or cooperation.
10. Report whether the provider remains stable, enters strain/distress, reorganizes, or exits; preserve the separate state of the wider market.

Evaluate the time needed to restore usable service against available buffers. Provider financial recovery and restoration of safe service are distinct outputs. No mortality count is inferred from a generic survival timer.

## 24. Validation and Implementation Priorities

### Validation

- Check all 18 needs and their sector/provider links, including public and unpaid provision.
- Verify the GICS–NAICS reference bridge without treating partial mappings as official equivalences.
- Reconcile classifications, measure-specific allocations, counterparty flows, and all integrated statements.
- Track statistical coverage, reporting lags, observed versus estimated status, and missing accounts.
- Verify units, stock-flow consistency, consolidation, and population overlap.
- Test service shortfalls, supplier substitution, restoration delays, and cascading failures.
- Check trade rules against applicable official documents and scenario dates.
- Validate country resource balances, usable delivery, common dependencies, and strategic-value assumptions.
- Test conflict cascades, displacement-related cohort changes, continuity boundaries, and feasible recovery.
- Compare native cycle assessments with ANT mappings; preserve disagreement.
- Use point-in-time historical evaluation, walk-forward tests, and simple non-cycle baselines.
- Test sensitivity to thresholds, durations, filters, starting dates, and structural breaks.
- Report false transitions, missed transitions, unknown states, and failed resets.
- Test opinion measurement and incremental predictive value by cohort and market.
- Distinguish conceptual plausibility, accounting consistency, predictive performance, and causal evidence.

ANT has no empirical validation supplied by this document. Its first implementation must test whether the shared transition language adds explanatory or predictive value beyond the underlying models. Historical analogies with few independent episodes remain scenario lenses with explicit limits.

### Implementation Sequence

Deliver the first essential-service case through the gates below before expanding geographic or model coverage. Each gate produces a reviewable artifact; passing a software gate does not validate an economic theory.

| Gate | Deliverable | Acceptance evidence |
|:---|:---|:---|
| 1. Scope and definitions | One country, one service market, provider/establishment identities, affected cohorts, and statement perimeters | Approved scope record; all 18 needs retained in the taxonomy, with the selected service links detailed |
| 2. Evidence and classification | Source series registry, frozen snapshot, activity/job/product mappings needed for the case | Publication cutoffs reproduced; allocations plus residuals equal source totals; missing coverage visible |
| 3. Baseline accounts | Provider statements and compatible activity/country context | Business arithmetic reconciles; national-account bridges and source discrepancies are explicit; no claim of complete national reconstruction from sampled firms |
| 4. Service dependencies | Physical stocks/flows, input requirements, delivery capacity, affordability, and household access | Usable supply and demand balance; shared dependencies and cohort overlap identified |
| 5. Scenario execution | Baseline and one disruption with recovery alternatives | Pinned run manifests; explicit time steps, stopping conditions, and sensitivity to key assumptions |
| 6. Interpretation and evaluation | Native model results, optional ANT assessment, and benchmark comparison | Unknown states supported; historical tests use available vintages; unvalidated scenario outputs remain labeled |
| 7. Reporting and reproducibility | Statements, access outcomes, evidence trace, and comparison report | A reader can trace each result to its inputs; repeat execution agrees within declared numerical tolerance |
| 8. Expansion | Additional countries, markets, geopolitical mechanisms, and opinion models | Cross-border accounts reconcile; added models demonstrate their contribution; compatible world aggregation avoids duplicate activity |

### First Demonstration: Definition of Done

Use the water-continuity scenario in Section 23. A synthetic dataset is acceptable for testing mechanics if every output is labeled synthetic; an empirical demonstration additionally requires sourced evidence with documented coverage.

The demonstration delivers a baseline and a disruption run, provider income/balance-sheet/cash statements where supported, an activity allocation with residuals, an input-stock timeline, service access by defined cohort, and a reconciliation report. Country statistics supply context at their published coverage; they are not inferred by scaling the provider sample.

Demonstrate four failure cases: a missing input remains unavailable rather than zero; duplicate market membership cannot inflate output; an allocation that exceeds its source fails validation; and evidence published after the historical cutoff cannot enter that run. Show that identical pinned inputs reproduce results within declared numerical tolerance and that a changed assumption creates a separately identifiable scenario revision.

The initial report states what changed, which mechanism produced the change, who is affected, what evidence is missing, and which conclusions remain uncertain. Wider coverage, detailed geopolitical scenarios, sentiment features, and forecasting claims advance only with their own evidence and evaluation.

## 25. Architectural Invariants

1. Every economic entity, need, service, agreement, and model has a stable identity.
2. Survival criticality, service interruption tolerance, and economic elasticity are distinct.
3. Needs persist when providers exit; provider survival is not the same as human welfare.
4. Essential services require access and quality measures as well as quantities and prices.
5. ANT is a proposed common transition language, not a universal clock.
6. Stability is allowed; death and reset are optional and reset can fail.
7. Adjustment is possible across stages and is not presumed successful.
8. Each native cycle remains identifiable with its source, assumptions, and limits.
9. Political ties, legal agreements, physical flows, and expectations are separate linked objects.
10. Trade effects require product, origin, destination, date, and mechanism where applicable.
11. Public opinion is scoped to populations and targets; behavior is checked separately.
12. Evidence, assumptions, estimates, and uncertainty remain traceable through every report.
13. Resource endowment, control, processing capability, delivered availability, and service access are distinct.
14. Strategic value is conditional on country, use, scenario, and time horizon.
15. Conflict is an event process, not an inevitable ANT stage or automatic consequence of resource value.
16. Existential exposure names the object at risk and does not equate institutional change with extinction.
17. Companies, productive activities, jobs, products, and institutional sectors retain distinct classifications.
18. Every allocation preserves additive source totals or reports the residual; inferred mappings are labeled.
19. GDP, earnings, saving, financing, and cash are different quantities with explicit reconciliation.
20. Country accounts include all resident institutional sectors, not only government or listed businesses.
21. World consolidation removes matched claims without concealing gross exposures and statistical discrepancies.
22. Indicator timing names its target and horizon; economic timing and disclosure delay are separate.
23. A ticker is a dated listing identifier, and a historical GICS assignment cannot be replaced silently by today's classification.
24. Reported positions, proposed transactions, executed trades, and inferred activity remain distinct.
25. Institutional role, beneficial ownership, investment discretion, and custody cannot be treated as interchangeable.
26. Historical results pin public availability, acquisition history, revisions, source rights, and calculation versions.
27. Unavailable or delayed disclosures are not evidence of zero market activity.
28. Every factual and calculated item has a stable definition with name, purpose, meaning, scope, unit, time basis and evidence lineage.
29. Every hierarchy node binds its own applicable measure set; parent calculations are never inferred from navigation membership alone.
30. Prices, stocks, flows, ratios, categories and populations each follow explicit aggregation rules.
31. Published observations, reconstructed calculations, allocated estimates and model interpretations retain separate producer identities.
32. A valuation or economic category is a versioned calculation with visible assumptions, not an unexplained factual label.

## 26. GICS Market Intelligence and Indicator Timing

### 26.1 Purpose and Coverage

Add a market-intelligence layer that answers: **Which securities and GICS sectors show unusual trading, new ownership disclosures, or changing economic conditions, and what information was available when that conclusion was drawn?** This complements the real-economy and essential-service models; securities-market activity is not itself production, household welfare, or proof of a profitable opportunity.

Use **GICS sector → industry group → industry → sub-industry → issuer → security → exchange listing** for securities navigation. GICS has four classification tiers and assigns a company according to its principal activity. Store the official classification from an authorized source separately from estimated operating exposures. [MSCI GICS framework](https://www.msci.com/indexes/index-resources/gics).

The initial disclosure adapters below are US-focused because SEC filings and US official financial disclosures provide a concrete starting point. The registry and archive support other jurisdictions, currencies, trading calendars, and local forms. A US-listed security can represent a foreign issuer; a US filing can describe a foreign manager. Neither listing venue nor filing jurisdiction determines the geography of economic production.

Keep three clocks: **economic/trade time**, **public availability time**, and **platform acquisition time**. Also preserve reporting-period end, filing acceptance, amendment, and classification effective dates. A filing published today about a trade last month is new information today about historical activity.

### 26.2 Leading, Current, and Trailing Are Target-Specific

“Current” means **coincident**; “trailing” means **lagging**. Classify the relationship to a named target, such as next-quarter sector output, next-year earnings, or today's liquidity. Separately classify the disclosure delay. A coincident measure can be published late, and an old transaction can become a newly available candidate forecasting feature.

| Class | Meaning | Required interpretation |
|:---|:---|:---|
| Leading | May change before the specified target | Store expected horizon, mechanism, historical evaluation, and failure conditions |
| Current / coincident | Describes conditions during the target period | Show the actual observation period and release delay; current-period does not mean real-time |
| Trailing / lagging | Confirms developments after they occur | Useful for validation and accumulated damage; do not backdate public knowledge |
| Mixed / undetermined | Timing changes by sector, regime, transformation, or target | Preserve uncertainty instead of forcing every variable into one permanent bucket |

The Conference Board's leading, coincident, and lagging indexes provide a traditional business-cycle reference. Their classification does not establish that a component forecasts an individual stock. The table below is a proposed platform catalog, not a replication of a proprietary index. [Conference Board business-cycle indicators](https://www.conference-board.org/topics/us-leading-indicators/).

### 26.3 Traditional Economic and Market Indicator Catalog

Defaults below refer to economic activity unless a different target is named. “Candidate” means a proposed relationship requiring evaluation. Preserve original series definitions, seasonal adjustment, release schedules, revisions, and permitted use.

| Indicator | Default timing / target | Typical observation frequency | Source and application |
|:---|:---|:---|:---|
| Equity index prices and sector relative returns | Leading candidate for future activity; current market valuation | Intraday/daily | Market feeds in Section 27.4; prices incorporate expectations and discount rates, not a direct GDP forecast |
| Treasury yield-curve slope | Leading candidate for future broad activity | Daily/monthly model input | [New York Fed yield-curve research](https://www.newyorkfed.org/research/capital_markets/ycfaq.html); pin maturities and horizon |
| Credit spreads and financing conditions | Leading candidate for future investment/default stress; current funding conditions | Daily/weekly | Bond prices from TRACE plus a compatible benchmark; liquidity and credit effects require separation |
| Bank lending standards and demand | Leading candidate for subsequent credit/activity | Quarterly | [Federal Reserve SLOOS](https://www.federalreserve.gov/data/sloos.htm); survey changes concern a stated preceding period |
| Initial unemployment claims | Leading candidate for employment/activity deterioration | Weekly | [DOL claims release](https://www.dol.gov/ui/data.pdf); invert direction when building expansion measures |
| Manufacturing workweek | Leading candidate for manufacturing employment/output | Monthly | [BLS CES](https://www.bls.gov/ces/); distinguish hours from headcount |
| Manufacturers' new orders, including capital goods | Leading candidate for subsequent production/capital spending | Monthly | [Census M3](https://www.census.gov/manufacturing/m3/index.html); cancellations, prices, and aircraft volatility matter |
| Building permits | Leading candidate for construction | Monthly | [Census Building Permits Survey](https://www.census.gov/construction/bps/index.html); a permit is not a completed project |
| Business/consumer expectations | Leading candidate for spending or orders | Survey-dependent | Conference Board and publisher-specific surveys; opinions remain separate from observed behavior |
| Corporate guidance and analyst estimate revisions | Leading candidate for future earnings | Event/daily | Issuer releases, 8-K/6-K, and licensed consensus history; retain estimates as known before an earnings release |
| Industrial production and capacity utilization | Current / coincident activity | Monthly | [Federal Reserve G.17](https://www.federalreserve.gov/releases/g17/); map native activities through Section 16 |
| Nonfarm payrolls | Current / coincident broad activity | Monthly | [BLS CES](https://www.bls.gov/ces/); revisions and turning-point delays remain visible |
| Real personal income excluding transfers | Current / coincident income capacity | Monthly | [BEA personal income](https://www.bea.gov/data/income-saving/personal-income); use an explicit real-price conversion |
| Manufacturing/trade sales and retail sales | Current / coincident sales | Monthly | [Census retail](https://www.census.gov/retail/index.html) and [manufacturing/trade](https://www.census.gov/mtis/index.html); nominal sales need deflation for volume comparisons |
| GDP / gross value added | Current-period accounting aggregate; trailing public confirmation | Quarterly/annual | [BEA GDP](https://www.bea.gov/data/gdp/gross-domestic-product); preserve advance, revised, and benchmark vintages |
| Energy production, deliveries, and inventories | Current physical conditions; leading candidate for shortages/margins | Weekly/monthly | [EIA petroleum reports](https://www.eia.gov/petroleum/supply/weekly/); inventory surprises and inventory levels are separate features |
| Unemployment duration | Trailing labor-market damage | Monthly | [BLS Current Population Survey](https://www.bls.gov/cps/); duration differs from claims and payroll employment |
| Inventory-to-sales ratios | Trailing adjustment indicator; sometimes leading stress candidate | Monthly | [Census inventories/sales](https://www.census.gov/mtis/index.html); high stocks can reflect deliberate buffering or weak demand |
| Realized unit labor cost growth | Trailing cost pressure | Quarterly | [BLS productivity and costs](https://www.bls.gov/productivity/); estimates revise with output/hours |
| CPI / services inflation | Current price change; often trailing demand pressure | Monthly | [BLS CPI](https://www.bls.gov/cpi/); supply shocks can change timing; never force all inflation into one lag rule |
| Delinquencies, charge-offs, realized defaults | Trailing credit damage | Quarterly/event | [Federal Reserve bank loan performance](https://www.federalreserve.gov/releases/chargeoff/); use borrower and instrument scope |
| Reported revenue, EPS, margins, operating cash flow | Trailing business performance | Quarterly/annual | Forms 10-Q, 10-K, and foreign equivalents; distinguish reporting period from announcement date |
| Trailing P/E, price/book, EV/EBITDA and cash-flow yield | Current valuation using trailing accounting inputs | Daily price / periodic fundamentals | Match security price, share count, debt/cash and earnings vintages; identify negative or undefined denominators rather than rank them mechanically |
| Forward P/E and expected dividend yield | Current valuation using forward estimates | Daily/event | Preserve the consensus or issuer-estimate vintage and forecast period; an estimate-based ratio is not proof of a leading relationship |
| Dividend declarations, payments and buyback authorizations | Event/current information; payments and completed repurchases are realized activity | Event/quarterly | Issuer announcements and filings; declared, authorized and executed amounts remain separate |
| Moving averages, MACD, trailing volatility | Trailing transformations of price history | Daily/intraday | Versioned calculations over archived prices; they may be candidate future-return features but contain no future evidence |
| RSI, momentum, breadth, advance/decline, new highs/lows | Current or trailing market state; leading candidates only after testing | Daily/intraday | Define universe and lookback; avoid assigning an inherent predictive label |
| Volume, turnover, spread, depth, auction imbalance | Current trading/liquidity conditions | Intraday/daily | Licensed trades/quotes; order imbalance is not an identified institution's order |
| Implied volatility, option skew, term structure | Current market pricing of future risk | Intraday/daily | OPRA/exchange inputs and versioned option model; not a directional forecast or physical probability |
| Short interest, disclosed holdings, COT positioning | Trailing disclosed position snapshots | Source-dependent | Forms/reports below; useful for positioning, with separate publication and observation dates |

Every indicator definition stores `TargetId`, `TargetHorizon`, `TimingClass`, `TimingBasis`, transformation, expected sign, applicable GICS nodes, evaluation window, and validation status. A second field, `InformationDelayClass`, records live, delayed, end-of-day, periodic, or unknown availability. Shared macro conditions attach to several sectors as explanatory inputs; they are not duplicated and summed as sector production.

### 26.4 All-Sector GICS Monitoring Matrix

All eleven sectors receive the common price/volume, insider, official-disclosure, holdings, and evidence-coverage panels. The differentiated signals below are **proposed sector hypotheses**, to be refined at industry and sub-industry level. Company operating disclosures supply metrics not available in official statistics; absent evidence remains absent.

| GICS | Sector | US sector ETF reference | Leading candidates for operating conditions | Current operating evidence | Trailing confirmation |
|:---|:---|:---|:---|:---|:---|
| 10 | Energy | XLE | Drilling/capital plans, futures curves, expected demand | Production, refinery runs, inventories, realized commodity prices | Reported cash flow, reserve revisions, impairments |
| 15 | Materials | XLB | New industrial orders, construction demand, forward commodity spreads | Shipments, utilization, input/output prices | Margins, inventory write-downs, credit losses |
| 20 | Industrials | XLI | Capital-goods orders, backlogs, transport bookings | Output, freight, hours, delivery performance | Earnings, canceled backlog, restructuring costs |
| 25 | Consumer Discretionary | XLY | Consumer expectations, credit availability, housing permits | Unit sales, retail volumes, travel demand | Margins, arrears, markdowns, store closures |
| 30 | Consumer Staples | XLP | Order books, input-cost outlook, household budget pressure | Food/household sales volumes and price mix | Operating margins, inventory adjustments, cash conversion |
| 35 | Health Care | XLV | Trial/regulatory milestones, device orders, reimbursement plans | Service use, prescriptions, enrollment where published | Revenue, claims costs, realized research write-offs |
| 40 | Financials | XLF | Yield curve, lending standards, credit spreads | Loan/deposit trends, funding rates, issuance/trading | Charge-offs, provisions, capital and liquidity ratios |
| 45 | Information Technology | XLK | Semiconductor/equipment orders, bookings, capital plans | Shipments, utilization, reported recurring activity | Revenue, margins, cash flow, inventory obsolescence |
| 50 | Communication Services | XLC | Advertising commitments, subscriber pipeline, content plans | Advertising demand, traffic, subscribers, churn | Earnings, realized monetization, content impairments |
| 55 | Utilities | XLU | Weather/load outlook, capacity plans, rate-case decisions | Generation, load, outages, delivered fuel cost | Allowed/realized returns, collections, maintenance outcomes |
| 60 | Real Estate | XLRE | Leasing inquiries, financing terms, permits, refinance schedule | Occupancy, new leases, rents, transactions | Net operating income, disclosed FFO, arrears, valuation losses |

ETF symbols are reference instruments from the issuer's [Select Sector SPDR suite](https://www.ssga.com/us/en/individual/capabilities/equities/sector-investing/select-sector-etfs). They represent S&P 500 sector exposure, not all US companies, global GICS sectors, or the real economy. Keep ETF turnover separate from constituent turnover; ETF holdings-based exposure is not the ETF sponsor's own GICS sector. These symbols are not a claim of unusual activity today.

GICS membership is effective-dated. Save both the historical composition used at the observation date and any explicitly restated view under a later taxonomy. Preserve delisted issuers, ticker changes, mergers, spin-offs, dual listings, ADR ratios, and share-class distinctions to avoid survivorship and classification look-ahead bias.

## 27. Disclosure Forms, Market Feeds, and Source Availability

### 27.1 Public Issuer, Insider, and Institutional Filings

The tables link **blank forms/instructions** and **repositories of submitted records** separately. A form specification is not an activity dataset. SEC submissions are generally discovered through [EDGAR search](https://www.sec.gov/edgar/search/), filing indexes, and submission histories; the [SEC forms index](https://www.sec.gov/submit-filings/forms-index) provides the authoritative form catalog. Preserve the actual form edition and filing type, including amendments.

Timing describes a general reporting pattern, not a universal compliance calculator. Eligibility, filer category, holidays, exemptions, amendments, and later rule changes must be resolved by a versioned source-rule registry. All transaction and holdings disclosures below are historical evidence when published; any predictive use is a separately tested hypothesis.

| Form / official specification | Filed by and origin | Information captured | Timing and analytical limits |
|:---|:---|:---|:---|
| [Form 3](https://www.sec.gov/files/form3.pdf), 3/A | Covered insiders → SEC/EDGAR | Initial beneficial holdings, issuer, insider role, direct/indirect interest | Generally within 10 days of becoming subject, with registration-related exceptions; not evidence of a new purchase |
| [Form 4](https://www.sec.gov/files/form4.pdf), 4/A | Covered insiders → SEC/EDGAR | Changes in holdings, dates, transaction codes, amounts/prices, derivative terms, plan flag, footnotes | Generally within two business days; separates acquisitions/dispositions from discretionary buying/selling |
| [Form 5](https://www.sec.gov/files/form5.pdf), 5/A | Covered insiders → SEC/EDGAR | Certain exempt or previously unreported transactions | Generally within 45 days after issuer fiscal year-end; transactions can be substantially older |
| [Form 144](https://www.sec.gov/files/form144.pdf), 144/A | Sellers subject to applicable Rule 144 notice requirements → SEC/EDGAR | Proposed sale, broker, securities and intended amount | Notice of a proposed sale; do not count it as an executed sale or add it to a matched Form 4 sale |
| [Schedule 13D](https://www.ecfr.gov/current/title-17/chapter-II/part-240/subject-group-ECFRb8a264d3a4d1c48/section-240.13d-101), SC 13D/A | Beneficial owners meeting applicable ownership requirements → SEC/EDGAR | More-than-5% ownership disclosures, purpose, funding, agreements, relevant transactions | Initial filing generally five business days after trigger; material-change amendments generally two business days |
| [Schedule 13G](https://www.ecfr.gov/current/title-17/chapter-II/part-240/subject-group-ECFRb8a264d3a4d1c48/section-240.13d-102), SC 13G/A | Eligible qualified institutions, passive investors, exempt investors → SEC/EDGAR | Beneficial ownership and voting/dispositive authority | Deadlines depend on filer category and trigger; not a universal quarterly trade report |
| [Form 13F](https://www.sec.gov/files/form13f.pdf): 13F-HR, 13F-NT and amendments | Institutional investment managers meeting the applicable $100 million Section 13(f) securities threshold → SEC/EDGAR | Quarter-end reportable holdings, discretion, other managers, voting authority, put/call designation where applicable | Generally 45 days after quarter-end. No full trade ledger, short book, or complete portfolio; notice filings are not additional holdings tables |
| [Form N-PORT](https://www.sec.gov/files/formn-port.pdf), public NPORT-P and amendments | Covered registered funds → SEC/EDGAR | Portfolio holdings, exposures, fund identifiers and reported risk fields | Public fiscal-quarter observations under the baseline described below; confidential fields and unpublished months cannot be inferred |
| [Form N-MFP](https://www.sec.gov/files/formn-mfp.pdf) and applicable versioned submission types | Money market funds → SEC/EDGAR | Monthly portfolios, liquidity and fund information | Monthly retrospective reporting; money-market instruments need asset-class/issuer mapping, not forced equity tickers |
| [Form N-CSR](https://www.sec.gov/files/formn-csr.pdf) | Registered management investment companies → SEC/EDGAR | Shareholder-report financial information and portfolio context | Annual/semiannual reporting context; overlapping N-PORT positions are not additional assets |
| [Form N-CEN](https://www.sec.gov/files/formn-cen.pdf) | Registered funds → SEC/EDGAR | Annual census, organization and service-provider information | Annual structural context, not daily fund trading |
| [Form N-PX](https://www.sec.gov/files/formn-px.pdf) | Registered funds and covered institutional managers → SEC/EDGAR | Proxy votes; covered managers report say-on-pay votes | Annual governance activity; voting is not a transaction and scopes differ by filer |
| [Form ADV](https://www.sec.gov/files/formadv.pdf), Parts 1/2 and amendments | Investment advisers → IARD; public [IAPD](https://adviserinfo.sec.gov/) | Adviser identity, regulatory assets, clients, affiliations, private funds, strategies | Annual updates and applicable amendments; establishes manager context, not a security-level trade tape |
| [Form 10-K](https://www.sec.gov/files/form10-k.pdf) and [10-Q](https://www.sec.gov/files/form10-q.pdf) | Domestic reporting issuers → SEC/EDGAR | Financial statements, segment data, risk, issuer repurchases and related disclosures | Annual/quarterly, lagging performance; fiscal calendars and amendments matter |
| [Form 8-K](https://www.sec.gov/files/form8-k.pdf) | Domestic reporting issuers → SEC/EDGAR | Material events, earnings releases, financing, agreements, governance changes | Many items generally four business days, with exceptions; split historical results from forward guidance |
| [Form 20-F](https://www.sec.gov/files/form20-f.pdf) and [6-K](https://www.sec.gov/files/form6-k.pdf) | Foreign private issuers → SEC/EDGAR | Annual and furnished issuer information | Different reporting regime; preserve home-market disclosure and first-publication timestamps |
| DEF 14A / Schedule 14A; [EDGAR proxy filings](https://www.sec.gov/edgar/search/) | Issuers/soliciting persons → SEC/EDGAR | Ownership tables, governance, compensation, voting proposals | Meeting-related disclosure; holdings may have a different as-of date from filing |
| [S-1](https://www.sec.gov/files/forms-1.pdf), [S-3](https://www.sec.gov/files/forms-3.pdf), [F-1](https://www.sec.gov/files/formf-1.pdf), [F-3](https://www.sec.gov/files/formf-3.pdf); 424B prospectuses, Schedule TO and 14D-9 via [SEC forms catalog](https://www.sec.gov/submit-filings/forms-index) | Issuers, offerors and targets → SEC/EDGAR | Offerings, resale registrations, tender terms and responses | Registration/authorization is not proof of completed issuance, sale, or buyback |
| [Form D](https://www.sec.gov/files/formd.pdf) | Issuers relying on applicable exempt offerings → SEC/EDGAR | Offering notice, issuer, related persons and amounts | Private-capital context; not a comprehensive private-fund portfolio or investor roster |
| [Form ATS-N](https://www.sec.gov/files/formats-n.pdf) | NMS stock ATS operators → SEC/EDGAR | Venue operations, conflicts, subscriber interactions | Explains execution venue; does not identify the ultimate investors behind every trade |

For Schedule 13G, the rules distinguish passive investors from qualified institutional and exempt investors; initial and amendment thresholds differ. Store the governing category and rule rather than infer lateness from a single deadline. [SEC beneficial-ownership modernization rule](https://www.sec.gov/files/rules/final/2023/33-11253.pdf).

Form 13F comparisons require the same security class, comparable shares, consistent reporting discretion, amendments, and manager-family deduplication. A value increase can come from price appreciation. A share increase can include corporate actions or mandate transfers. Use **reported position change**, not **confirmed purchases**. Review confidential-treatment gaps and the official eligible-securities universe. [SEC Form 13F FAQ](https://www.sec.gov/rules-regulations/staff-guidance/division-investment-management-frequently-asked-questions/frequently-asked-questions-about-form-13f).

For Form 4, preserve the original code and footnotes. P/S can include private transactions as well as open-market transactions; an acquisition flag alone does not establish a cash purchase. Separate grants, exercises, tax withholding, gifts, and plan-based transactions. Keep derivatives separate from underlying-share delivery and remove joint-reporter duplication only when the evidence supports it. [Form 4 instructions](https://www.sec.gov/files/form4.pdf).

### 27.2 Government Officials and Government Market Operations

“Government trading disclosures” contains two distinct populations: officials' personal financial disclosures and government institutions' own market operations. An official's household investment is not a sovereign investment, procurement award, or national import/export transaction.

| Form / report | Origin and official access | Useful fields and timing | Limits |
|:---|:---|:---|:---|
| House Periodic Transaction Report (PTR), amendments | [House Ethics forms](https://ethics.house.gov/forms/); filed records at [Clerk financial disclosures](https://disclosures-clerk.house.gov/FinancialDisclosure) | Reportable security, purchase/sale/exchange, transaction date, owner and value band; generally 30 days after notice, no later than 45 days after transaction | Bands are not exact dollars; exceptions and covered-person rules apply |
| House annual financial disclosure | Same House forms and Clerk repository | Holdings, income and interests; annual/other applicable filing events | Snapshot with valuation ranges; not a complete transaction ledger |
| Senate PTR and financial disclosure report | [Senate Ethics financial disclosure](https://www.ethics.senate.gov/public/index.cfm/financialdisclosure); [public search](https://efdsearch.senate.gov/search/home/) | Covered transactions and ownership context; reportable transactions above $1,000; preserve dates and amounts as disclosed | Personal/spouse/dependent ownership and exceptions matter; public availability is separate from filing |
| OGE Form 278-T | [OGE form and instructions](https://oge.gov/web/278eGuide.nsf/Form_278-T); [downloadable form page](https://www.oge.gov/Web/OGE.nsf/Resources/OGE%2BForm%2B278-T%2B%28February%2B2024%2BExcel%2Bversion%29) | Executive-branch covered periodic transactions; generally within 30 days of notice and at most 45 days of transaction | Request/release workflow may add delay; no negative report required when there is no reportable transaction |
| OGE Form 278e; OGE Form 201 access request | [OGE public disclosure guide](https://www.oge.gov/Web/278eGuide.nsf); [public access resources](https://www.oge.gov/web/OGE.nsf/accessdocs_disclosure-faq?OpenForm=&Seq=298) | Annual/new-entrant/termination interests; Form 201 requests access rather than reporting trades | Public records are not automatically licensed for every reuse |
| Judicial Form AO 10 / AO 10T | [Judiciary filing instructions](https://www.uscourts.gov/sites/default/files/2025-03/judiciary-financial-disclosure-filing-instructions.pdf); [judicial financial disclosures](https://pub.jefs.uscourts.gov/) | Annual financial and covered periodic transaction reports | Covered population, redactions, release timing, and report-specific access terms apply |
| Treasury TIC Form SLT and related TIC surveys | [US Treasury SLT form/instructions](https://home.treasury.gov/data/treasury-international-capital-tic-system-home-page/tic-forms-instructions/tic-slt-form-and-instructions) | Cross-border securities positions, purchases/sales and valuation information under the form's definitions | Published aggregates are not named foreign investors' ticker-level trades; respondent microdata are not a public feed |
| Primary Dealer Statistics; underlying dealer reporting forms | [New York Fed primary dealer sources](https://www.newyorkfed.org/markets/primarydealers) | Published aggregate positions, transactions, financing and fails | Named dealer membership does not make each dealer's position public |
| Central-bank portfolio and transaction releases | [New York Fed market data](https://www.newyorkfed.org/markets/data-hub/) | Official operation results and available holdings/transaction histories | Keep policy operations separate from officials' personal transactions; scope and disclosure lags differ |

Government disclosure adapters store `OwnerType`, original asset description, transaction type, lower/upper amount bounds, open-ended-band flag, original currency, reported date precision, publication date, amendment lineage, and security-match confidence. Unresolved asset names go to review; never invent a ticker. Do not infer exact shares or execution prices from value bands.

Configure allowed retrieval, retention, analysis, and redistribution per source. US public financial-disclosure records carry restrictions on certain uses, including commercial uses with a statutory news/media exception; OGE explains its access and use conditions. Preserve the applicable terms for each branch and source before enabling a downstream product. This is a source-access requirement, not a claim that all public documents are open data. [OGE public availability and use restrictions](https://www2.oge.gov/web/278eGuide.nsf/For_Ethics_Officials?OpenForm=&Seq=1).

### 27.3 Other Institutional Reports and Nonpublic Boundaries

| Form / report | Origin and form/data links | Coverage and use |
|:---|:---|:---|
| Form 5500, Schedule H/I and applicable investment schedules | DOL/IRS/PBGC: [form resources](https://www.dol.gov/agencies/ebsa/key-topics/reporting-and-filing/form-5500), [public datasets](https://www.dol.gov/agencies/ebsa/about-ebsa/our-activities/public-disclosure/foia/form-5500-datasets) | Annual covered employee-benefit plans; not all public pensions and not a daily trade ledger; distinguish plan sponsor from plan assets |
| Insurance statutory statements: Schedule D, DA, DB and applicable BA detail | State insurance regulators / NAIC: [investment schedules](https://content.naic.org/prod_serv_idp_sched_d.htm), [statement changes and instructions](https://content.naic.org/cmte_e_app_blanks_related_adopted_mods.htm) | Insurer securities, short-term investments and derivatives; detailed data can require licensing; preserve statement edition |
| FFIEC 031/041/051 Call Reports | Banking regulators: [current forms](https://www.fdic.gov/bank-financial-reports/current-quarter-call-report-forms-instructions-and-related-materials), [CDR data](https://cdr.ffiec.gov/CDR) | Quarterly bank balance sheets, income and portfolio categories; usually not individual ticker trade records |
| CFTC COT, disaggregated COT and Traders in Financial Futures reports | [CFTC reports and explanations](https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm) | Weekly aggregate positions, generally Tuesday observations published Friday; trader categories depend on report family, not GICS |
| CFTC Form 40 and large-trader reporting | [CFTC reporting program and forms](https://www.cftc.gov/IndustryOversight/MarketSurveillance/LargeTraderReportingProgram/index.htm) | Regulatory identification/position inputs; public COT aggregates do not reveal individual accounts |
| SEC Form PF | [Form PF](https://www.sec.gov/files/formpf.pdf), [reporting framework](https://www.sec.gov/rules-regulations/2026/08/s7-22-22), [public aggregate statistics](https://www.sec.gov/data-research/statistics-data-visualizations/private-fund-statistics) | Confidential private-fund regulatory reports; ingest public aggregates, not presumed fund-level PF records |
| SEC Form 13H | [Form and instructions](https://www.sec.gov/files/form13h.pdf) | Confidential large-trader identification; not a public list of who traded each stock |
| Rule 605 / 606 reports | SEC framework; published by reporting firms/venues: [execution and routing disclosure resources](https://www.sec.gov/about/divisions-offices/division-trading-markets/broker-dealers/disclosure-order-execution-order-routing-information) | Public execution-quality and routing summaries; customer-specific information is not a general public feed |
| Fund sponsor holdings, creations/redemptions, NAV and shares outstanding | Official fund websites; [ICI ETF issuance statistics](https://www.ici.org/research/statistics/etfs/weekly-estimated-etf-net-issuance) for aggregate context | Fund-level availability varies; secondary-market ETF volume is not net issuance, and ICI categories are not automatically GICS |

Do not design a public-investor-identity feed from CAT records, exchange surveillance data, confidential regulatory positions, or customer-specific broker reports. Only an explicitly authorized dataset with its own access contract could populate that separate capability.

### 27.4 Daily Trading and Market-Activity Sources

Daily activity normally comes from feeds or published reports, **not a universal investor filing form**. Specify venue coverage and message semantics before combining sources.

| Feed / report and origin | Information and cadence | Required distinction |
|:---|:---|:---|
| [CTA data files](https://www.ctaplan.com/files) and [UTP Plan](https://www.utpplan.com/); authorized distributors | Consolidated equity trades/quotes, session summaries, corrections; intraday/EOD per product | A consolidated print and its exchange-feed copy are one event, not two trades |
| [NYSE Daily TAQ](https://www.nyse.com/data-products/catalog/daily-taq) | Historical consolidated US equity trades/quotes and associated reference/admin data, previous trading day | Licensed historical product; distinguish it from single-exchange proprietary TAQ products |
| [OPRA](https://www.opraplan.com/) | Listed-options trades and quotes | Contract, expiration, strike, put/call, multiplier and underlying required; transaction direction and beneficial owner may be unknown |
| [OCC daily volume and open interest](https://www.theocc.com/market-data/market-data-reports/volume-and-open-interest/daily-volume) | Published derivatives volume and position totals | Volume is a flow; open interest is a stock. Contracts are not shares or dollar exposure |
| [CME volume/open interest](https://www.cmegroup.com/market-data/volume-open-interest.html) | Futures/options volume and open interest; daily reports | Separate preliminary/final figures and contract rolls; commodity exposure does not equal a GICS equity sector |
| [FINRA OTC transparency](https://www.finra.org/filing-reporting/otc-transparency) | Delayed ATS/non-ATS activity by security and venue/firm | Venue/intermediary identity is not ultimate investor identity; use actual publication schedule |
| [FINRA short-sale volume](https://www.finra.org/finra-data/browse-catalog/short-sale-volume) | Daily off-exchange reported short-sale volume | Not consolidated all-market volume and not short interest; use a denominator with the same coverage |
| [FINRA short-interest explanation](https://syndication.finra.org/content/short-interest-what-it-what-it-not) and applicable exchange datasets | Twice-monthly position snapshots, published after observation | Do not accumulate daily short volume to estimate outstanding shorts |
| [FINRA TRACE](https://www.finra.org/filing-reporting/trace) | Eligible fixed-income transaction information | Public dissemination, size caps and delays differ by product; no inference of undisclosed customer identity |
| [MSRB EMMA](https://www.msrb.org/Electronic-Municipal-Market-Access-EMMA-Website) | Municipal disclosures and transaction prices | Municipal issuers/use of proceeds need their own mapping; do not force a municipal bond into an equity GICS assignment |
| [SEC fails-to-deliver data](https://www.sec.gov/data-research/sec-markets-data/fails-deliver-data) | Published settlement-fail balances | Outstanding fails are not daily new short sales or proof of an identified actor's misconduct |

Public prices and trading volume can identify **where activity is occurring**. Public ownership reports can identify **who disclosed a position or transaction** within their reporting scope. Their combination does not reconstruct all institutional trades or prove that an institution caused a price move.

### 27.5 Rule Changes and International Extensions

As reviewed for this revision on 2026-09-12, the SEC delayed the 2024 N-PORT amendments' compliance dates to November 17, 2027 for larger fund groups and May 18, 2028 for smaller groups. A 2026 proposal would change those provisions again. Model the applicable regime explicitly; do not assume a live monthly public holdings feed for every fund. [SEC delay order](https://www.sec.gov/files/rules/final/2025/ic-35538.pdf), [2026 proposal](https://www.sec.gov/rules-regulations/2026/02/s7-2026-05). The baseline public data are the third fiscal-month observations; use the applicable form instructions for confidential fields and filing mechanics.

The SEC's December 2025 order provides Form SHO relief until January 2, 2028 and moves securities-loan reporting/dissemination dates to September 28, 2028 and March 29, 2029 respectively. These are planned source adapters, not assumed current public datasets; eventual SHO public data are aggregated, not manager-identified short books. Recheck subsequent orders before activation. [SEC order 34-104303](https://www.sec.gov/files/rules/exorders/2025/34-104303.pdf).

For global expansion, add jurisdiction-specific disclosure contracts rather than translate every filing into a US form. Initial official source anchors include Canada's [SEDI insider reporting](https://sedi.ca/sedi/SVTWelcome?locale=en_ca&pageName=splashPage), the UK's [TR-1 major-holdings form](https://www.fca.org.uk/markets/primary-markets/forms) and [National Storage Mechanism](https://www.fca.org.uk/markets/primary-markets/regulatory-disclosures/national-storage-mechanism), and Hong Kong's [Disclosure of Interests forms and repository](https://www2.hkexnews.hk/Shareholding-Disclosures/Disclosure-of-Interests?sc_lang=en). These are initial adapters, not complete worldwide disclosure coverage. Map local issuer/security identifiers to the shared registry and preserve local thresholds, time zones, language, form versions, and rights.

## 28. Institutional Market Entities and Relationship Registry

### 28.1 Classify the Actor Separately from Its Investments

An institution's **market role**, **legal entity**, **managed vehicle**, and **own GICS classification** are separate dimensions. A manager operating in Financials can hold assets across all eleven sectors. Sector activity is assigned from the security's issuer or documented underlying exposure, not the manager's industry.

The taxonomy below is intended to cover the main institutional roles comprehensively. It is not a claim to enumerate every firm, fund, pension plan, or sovereign vehicle worldwide. A maintained registry built from official populations and filings supplies the named entities; include inactive entities and changes over time. One institution may have multiple roles, so the categories are not additive counts of independent capital.

### 28.2 Asset Owners and Sources of Capital

| ID | Entity class | Relevant activity and available evidence |
|:---|:---|:---|
| AO01 | Public defined-benefit pension funds and retirement systems | Listed/private assets, bonds and external mandates; fund reports and applicable ownership filings |
| AO02 | Corporate/private defined-benefit pension plans | Liability-driven investment, pooled funds and mandates; Form 5500 where applicable |
| AO03 | Defined-contribution plans and retirement trusts | Participant-directed and pooled investment allocations; plan and underlying-fund disclosures |
| AO04 | Social-security reserve funds and national retirement funds | Long-horizon public capital; statutory and portfolio reports |
| AO05 | Sovereign wealth, stabilization and future-generation funds | Public/private/global investment; national disclosures, official reports, applicable SEC holdings filings |
| AO06 | Central banks and official reserve managers | Reserve portfolios, monetary operations and collateral; central-bank releases |
| AO07 | Treasury investment pools, municipalities and public cash managers | Cash, bills and other permitted investments; public accounts and pool reports |
| AO08 | Life insurers and annuity providers | Liability-matched bonds, loans, equities and alternatives; statutory investment schedules |
| AO09 | Property/casualty, health and specialty insurers | Reserve investment and liquidity portfolios; statutory statements |
| AO10 | Reinsurers and insurance-linked capital vehicles | Reinsurance investment portfolios and collateral; statutory/fund reports |
| AO11 | University and other institutional endowments | Public/private allocations and outsourced mandates; annual reports and filings where required |
| AO12 | Charitable foundations, religious funds and nonprofit investment pools | Grant-supporting portfolios and reserves; relevant public accounts and fund reports |
| AO13 | Single-family offices and family investment companies | Direct and externally managed assets; disclosure often limited; applicable beneficial-ownership/13F filings |
| AO14 | Corporate treasury and strategic investment accounts | Liquidity portfolios, strategic stakes and buybacks; corporate and ownership filings |
| AO15 | Multilateral institutions and development-finance institutions | Liquidity investment, project finance, guarantees and direct equity; institutional reports |

### 28.3 Investment Managers and Vehicles

Keep a fund vehicle distinct from its adviser, general partner, sponsor, trustee, and beneficial investors. Strategies can change without changing legal identity.

| ID | Entity class | Relevant activity and available evidence |
|:---|:---|:---|
| MV01 | Active asset managers and registered investment advisers | Security selection and discretionary mandates; ADV, 13F and fund filings where applicable |
| MV02 | Index managers and quantitative/systematic managers | Rebalancing, factor and systematic allocations; portfolio and mandate disclosures |
| MV03 | Mutual funds / open-end investment companies | Subscriptions, redemptions and portfolios; N-PORT/N-CSR and sponsor data |
| MV04 | Exchange-traded funds and other exchange-traded products | Secondary trading plus primary creations/redemptions; fund holdings, shares, NAV and prospectuses |
| MV05 | Money market funds | Short-term funding and liquidity investment; N-MFP and sponsor reports |
| MV06 | Closed-end, interval and tender-offer funds | Listed or periodic-liquidity portfolios; applicable fund reports and tender documents |
| MV07 | Unit investment trusts and collective/common investment trusts | Pooled portfolios under different legal regimes; trustee and applicable public reports |
| MV08 | Hedge funds | Long/short, macro, relative-value, event-driven and multi-strategy portfolios; public holdings only where required; PF is confidential |
| MV09 | Private-equity and buyout funds | Control investments, exits and financing; disclosed transactions, ADV/Form D and issuer filings |
| MV10 | Venture-capital and growth-equity funds | Private rounds, strategic funding and exits; coverage is partial |
| MV11 | Private-credit, direct-lending and distressed-debt funds | Loan origination, restructurings and credit investment; public/private reporting boundaries |
| MV12 | Business development companies | Investment-company lending/equity activity; issuer financial and portfolio schedules |
| MV13 | Real-estate and infrastructure funds | Direct assets, operating vehicles and securities; fund and issuer reports |
| MV14 | REITs, mortgage REITs and real-estate operating investment vehicles | Property or mortgage investment and financing; assign actual GICS treatment rather than treating all REITs identically |
| MV15 | Commodity pools, CPOs and CTAs | Commodity/futures strategies; NFA/CFTC registration and public aggregate reports |
| MV16 | Fund-of-funds and multi-manager platforms | Allocations to other funds; require look-through boundaries to avoid counting both fund units and underlying capital twice |
| MV17 | Separately managed accounts, outsourced CIOs and fiduciary managers | Owner-specific mandates; manager/owner relationships and disclosure scope |
| MV18 | Multi-family offices, private banks and wealth managers | Advisory/discretionary management for multiple clients; role-specific public records |
| MV19 | Securitization SPVs, CLOs and structured-credit vehicles | Pools, tranches, collateral and waterfall exposure; trustee/issuer reporting as available |
| MV20 | Activist investors and special-situation investment vehicles | Governance campaigns, concentrated positions, tenders; 13D and proxy/tender documents |

### 28.4 Intermediaries, Liquidity Providers, and Infrastructure

These entities help explain market activity, but not all are investment decision-makers or beneficial owners.

| ID | Entity class | Relevant activity and available evidence |
|:---|:---|:---|
| MI01 | Commercial banks, savings institutions and credit unions | Own-account securities, credit and deposits; regulatory balance-sheet reports |
| MI02 | Investment banks and securities underwriters | Issuance, distribution, advisory and dealer inventory; prospectuses, issuer documents and firm reports |
| MI03 | Agency brokers, introducing brokers and execution brokers | Order routing and execution on behalf of others; registration and public routing reports |
| MI04 | Prime brokers | Financing, margin, custody and execution services; public accounts, with client books generally nonpublic |
| MI05 | Principal trading firms and proprietary trading desks | Own-account risk taking; public identity does not reveal their full positions |
| MI06 | Market makers, designated market makers and wholesalers | Liquidity provision and internalization; venue, OTC and execution-quality data |
| MI07 | Primary dealers and government-securities dealers | Sovereign issuance and secondary/dealer financing; official membership and aggregate statistics |
| MI08 | Swap dealers and security-based swap dealers | OTC derivatives intermediation; registrations and permitted public transaction information |
| MI09 | Futures commission merchants and clearing brokers | Futures execution, margin and clearing; NFA/CFTC records and public financial data |
| MI10 | ETF authorized participants | Creation/redemption interaction with funds; do not infer beneficiary or investor sentiment from intermediary activity |
| MI11 | Custodian banks, nominee holders and trustees | Safekeeping and record ownership; assets under custody are not proprietary holdings |
| MI12 | Securities-lending agents, agent lenders and collateral/repo agents | Loans, collateral, financing and settlement support; contractual or licensed data, otherwise partial |
| MI13 | Exchanges and designated contract markets | Trading venues and market data; venue membership is not beneficial ownership |
| MI14 | ATSs, dark pools, ECNs, MTFs, OTFs and SEFs | Alternative/derivative execution systems under local regimes; public operating disclosures and applicable feeds |
| MI15 | Central counterparties and clearing organizations | Novation, margin and risk management; clearing volumes are not independent investment demand |
| MI16 | Central securities depositories and settlement systems | Recordkeeping and settlement; holdings in nominee form are not ultimate investor identities |
| MI17 | Trade repositories and swap data repositories | Regulatory records and permitted public dissemination; privacy and masking vary |
| MI18 | Transfer agents, registrars, fund administrators and valuation agents | Security/fund records and processing; distinguish operational changes from trades |
| MI19 | Index providers, benchmark administrators and rating agencies | Classification, index changes and credit signals; not necessarily direct investors |
| MI20 | Data vendors, research providers, proxy advisers and investment consultants | Evidence, advice and distribution; preserve provenance and distinguish recommendations from executed activity |

Nonfinancial corporate hedgers and commodity merchants also participate institutionally in futures, FX and physical markets; store them as operating entities with hedging/trading roles. Retail individuals and government officials are separate actor classes even when their orders are executed through institutions. An issuer repurchasing stock is an issuer transaction; its executives' Form 4 transactions are a different population.

### 28.5 Official Populations and Named Examples

| Population to maintain | Authoritative starting point | Registry use and boundary |
|:---|:---|:---|
| US advisers and related private-fund metadata | [SEC ADV data / IAPD](https://www.sec.gov/foia-services/frequently-requested-documents/form-adv-data) | Adviser/CRD and filing history; preserve departed registrations |
| Brokers and securities firms | [FINRA BrokerCheck](https://brokercheck.finra.org/) | Registered identities and affiliations; no comprehensive client holdings |
| Futures, commodity and swap registrants | [NFA BASIC](https://www.nfa.futures.org/basicnet/) | Roles and registration history; disclosure exemptions remain explicit |
| Public managers, funds and issuers filing in the US | [SEC EDGAR access and indexes](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data) | CIK, accession, series/class identifiers and filed names; CIK is not a security identifier |
| Banks | [FFIEC CDR](https://cdr.ffiec.gov/CDR) | Bank identity and financial reports; bank and holding company are separate units |
| Covered employee-benefit plans | [DOL Form 5500 datasets](https://www.dol.gov/agencies/ebsa/about-ebsa/our-activities/public-disclosure/foia/form-5500-datasets) | Plan/sponsor identifiers and filing lineage; not all pension arrangements |
| Insurers | [NAIC investment data](https://content.naic.org/prod_serv_idp_sched_d.htm) and relevant state registers | Insurer legal entities and statement populations; licensing may apply |
| US primary dealers | [New York Fed current/history list](https://www.newyorkfed.org/markets/primarydealers) | Membership with additions, removals and name changes |
| US ATSs and securities exchanges | [SEC ATS list](https://www.sec.gov/foia/frequently-requested-documents/alternative-trading-system-ats-list), [SEC exchange list](https://www.sec.gov/about/divisions-offices/division-trading-markets/national-securities-exchanges) | Operating legal entities, venue IDs and history |
| Sovereign investment institutions | [IFSWF members](https://www.ifswf.org/our-members) plus national official reports | Useful seed population, not every sovereign fund worldwide |
| Cross-border legal entities and relationships | [GLEIF API](https://www.gleif.org/en/lei-data/gleif-api), [Level 2 parent data](https://www.gleif.org/en/lei-data/access-and-use-lei-data/level-2-data-who-owns-whom) | LEI and accounting-consolidation relationships where reported; not a universal ultimate-beneficial-owner register |

Named examples make the registry concrete. These are examples of roles, not rankings or a claim that each has reportable activity in a particular ticker:

- **Asset management:** [BlackRock](https://www.blackrock.com/corporate/about-us/who-we-are/about-blackrock) and [State Street's sector-fund business](https://www.ssga.com/us/en/individual/capabilities/equities/sector-investing/select-sector-etfs). Resolve each actual adviser, registrant and fund rather than use a brand name as the only key.
- **Public investment:** [Norges Bank Investment Management](https://www.nbim.no/en/investments/); IFSWF's directory includes China Investment Corporation, Future Fund, GIC Private Limited, Korea Investment Corporation, Kuwait Investment Authority, Mubadala Investment Company, New Zealand Superannuation Fund, and Qatar Investment Authority. Their mandates and publication coverage differ. [Official IFSWF directory](https://www.ifswf.org/our-members).
- **Dealer entities:** examples on the New York Fed list include BofA Securities, Inc.; Citigroup Global Markets Inc.; Goldman Sachs & Co. LLC; J.P. Morgan Securities LLC; Morgan Stanley & Co. LLC; and UBS Securities LLC. Store the named subsidiary/branch, not merely the parent banking brand. [Official dealer list](https://www.newyorkfed.org/markets/primarydealers).
- **Market infrastructure and data:** NYSE venues, CME markets, OCC, FINRA TRACE and MSRB EMMA appear in the linked market-source catalog. A venue, clearing organization, or reporting utility is not the investor behind its reported activity.

### 28.6 Entity and Position Attribution Contract

Each entity records permanent ID, legal name and aliases, jurisdiction, active dates, role tags, identifiers (CIK, LEI, CRD, RSSD or local equivalents where applicable), parent/affiliate relationships, manager/fund/owner/custodian relationships, source, effective dates, and confidence. Record reporting discretion and beneficial ownership as different relationships.

Each holding links reporting entity, represented manager/vehicle where known, security, position date, amount basis, discretion, voting authority, public availability, filing accession, row identity, and amendment lineage. A single share position may appear through a manager, fund, parent and beneficial-owner disclosure. Preserve all evidence but create a separately defined non-overlapping aggregation perimeter.

Do not add assets under management, assets under custody, fund net assets and beneficial holdings as independent pools of capital. A custodian's nominee position is not automatically its investment. Unknown affiliation remains unknown rather than inferred from a similar name. Human-reviewed identity resolutions create versioned mappings so historical reports can reproduce the prior decision.

## 29. Ticker and Sector Activity Views

### 29.1 The Activity Board

The report follows **country/listing universe → GICS sector → industry group → industry → sub-industry → issuer/security → source event**. Users select an as-of timestamp, trading session, lookback window, market universe, and historical or restated classification basis. An instrument without reliable GICS mapping stays in an explicit unmapped bucket.

| Panel | Ticker-level display | Sector-level display |
|:---|:---|:---|
| Daily price and liquidity | Return, dollar turnover, relative volume, spread, volatility, session and feed delay | Compatible weighted return, turnover share, breadth, concentration and eligible-security coverage |
| Insider disclosures | Newly published transactions by code, role, date, plan flag and amount | Deduplicated disclosed purchase/sale amounts and reporting issuers; separate transaction-date and publication-date windows |
| Government official disclosures | Newly public reports, owner type, asset match, original amount band and transaction date | Counts and amount intervals by sector, with unresolved/unmapped totals |
| Institutional holdings | Most recent disclosed position, prior comparable position, position-date age and manager identity | Reported exposure and comparable position changes for a defined filer population |
| Fund/ETF activity | Holdings date, NAV, shares, reported or estimated issuance/redemption | Exposure allocated from dated holdings; fund-category data kept separate from GICS estimates |
| Options and short positioning | Contract volume, open interest, implied volatility, short-interest date, covered short volume | Separate options/short panels with common denominators and coverage |
| Economic conditions | Relevant leading/current/trailing indicators and release dates | Sector matrix from Section 26; macro inputs shown once as shared context |
| Evidence quality | Last successful source check, unavailable fields, unresolved identifiers and amendments | Coverage by number/value, stale populations, source failures and missing classification |

Every activity row links to the actual filing or data record, not just the publisher homepage. Show the reporting entity only when the source identifies it. A 13F published today belongs in “new disclosures” even though its position is from an earlier quarter; it must not appear as today's executed institutional order.

### 29.2 Defined Measures and Aggregation Rules

The following are proposed calculation contracts, not assertions of predictive performance. All lookbacks and thresholds are model parameters frozen with the run.

| Measure | Definition | Guardrail |
|:---|:---|:---|
| Dollar turnover | Sum of eligible executed price × shares in the selected session | Deduplicate consolidated/direct-feed overlap and process cancels/corrections; close × volume is only a labeled approximation |
| End-of-day relative volume | Today's eligible share volume / mean volume of the prior 20 comparable sessions | Exclude today from baseline; use split-consistent shares, minimum history, and compatible session coverage |
| Intraday relative volume | Cumulative volume through time t / average cumulative volume through the same session-relative time in prior sessions | Never compare a partial session with full-day history; handle early closes separately |
| Share turnover | Eligible share volume / point-in-time shares outstanding or free float | Name denominator; retain denominator vintage and exclude incompatible security classes |
| Sector turnover share | Sector dollar turnover / eligible universe dollar turnover | Common currency and event universe; ETFs and constituent shares use separate panels |
| Sector breadth | Eligible rising securities / eligible securities with valid comparable returns | State share-class/issuer convention; publish numerator, denominator, and missing coverage |
| Sector return | Sum of lagged normalized constituent weights × compatible constituent returns | Declare equal/market-cap/free-float weighting, currency, and price/total return; freeze membership/weights as of the permitted time |
| Abnormal activity | Current feature relative to its trailing distribution | Normalize by comparable liquidity/size groups; minimum sample, corporate-action and earnings-event flags |
| Disclosed insider net amount | Sum qualifying reported purchase amounts minus qualifying sale amounts for the same event window | Separate transaction codes, private/open-market ambiguity, derivatives and incomplete prices; not an estimate of market-wide net buying |
| Government disclosed amount range | Sum of lower bounds and sum of upper bounds for non-overlapping eligible reports | Open-ended upper bounds stay open; estimated midpoints are optional and clearly labeled |
| Institutional share-position change | Current comparable reported shares minus corporate-action-adjusted prior reported shares | No inferred execution date/price; unknown coverage and reporting transfers can prevent a valid comparison |
| Institutional value bridge | Separate share change, price change and interaction for matched positions | Price-driven value appreciation is not new capital contributed |
| ETF net issuance estimate | Change in split-consistent shares outstanding × compatible NAV | Label estimate; separate in-kind creation/redemption and settlement timing; trading volume cannot substitute |
| Short-interest ratio / days to cover | Reported short shares / defined average daily share volume | Match split basis and dates; retain age of the position observation |
| Covered short-volume share | Published short-sale volume / total volume from that same reporting coverage | Do not substitute consolidated market volume or call the result short interest |

Where `q0`, `q1` and `p0`, `p1` are compatible position quantities and prices, the identity `q1*p1 - q0*p0 = (q1-q0)*p0 + q0*(p1-p0) + (q1-q0)*(p1-p0)` separates share and price effects. It does not prove the share-change term was a trade. Currency and corporate-action effects need their own bridge.

Derivatives retain contracts, notional, market value and modeled delta exposure as separate measures. Do not sum option contracts, bond face values, equity shares and dollar turnover. Gross long/short exposures may be shown separately; a net figure must declare its netting assumptions. A call purchase, put sale or option-volume spike cannot establish bullish intent without position and strategy context.

### 29.3 Activity Flags and Historical Examples

Use explainable labels such as `UnusualTurnover`, `NewInsiderDisclosure`, `NewOfficialDisclosure`, `ReportedHoldingIncrease`, `BroadSectorParticipation`, `StalePositionData`, and `InsufficientCoverage`. Store the feature value, threshold, baseline, evidence set, and definition release behind each label. An overall activity rank may combine standardized features, but must show weights, avoid duplicate evidence, and keep **activity intensity**, **observed direction**, and **forecast confidence** separate.

The following is a synthetic display test. DEMO-A and DEMO-B are invented identifiers, not real ticker recommendations or current market observations.

| Security / GICS | Newly observed evidence | Correct label | Unsupported interpretation to reject |
|:---|:---|:---|:---|
| DEMO-A / 45 Information Technology | Session volume 2.4 million shares versus prior-20-session mean of 1 million | Relative volume 2.4×; unusual turnover under an illustrative 2× threshold | “Institutions bought 2.4 million shares” |
| DEMO-A / 45 Information Technology | A published 13F shows 100,000 shares at the prior quarter-end and 130,000 at the next, assuming no adjustment | Reported position increased 30,000 shares; show both quarter dates and publication time | “Manager bought 30,000 shares today” |
| DEMO-B / 20 Industrials | Newly public official disclosure reports a purchase in the $15,001–$50,000 band | Historical disclosed purchase range; show original trade date and owner type | An exact $32,500 purchase or exact share count |
| DEMO-B / 20 Industrials | Form 144 and later matching sale disclosure | Proposed-sale event linked to executed-sale evidence where match is supported | Two separately executed sales |

For an interval reported as $15,001–$50,000 plus another non-overlapping interval of $1,001–$15,000, the combined disclosed range is $16,002–$65,000. Counts and ranges remain tied to their coverage; an empty search result is not proof nobody traded.

### 29.4 Connecting Activity to the Economic Models

Market features can enter a named ANT or sector model only through a declared mechanism and horizon. For example, wider funding spreads may raise refinancing costs; a lower share price alone does not mechanically reduce current production. Ownership changes can support concentration or governance analysis without being treated as output.

Evaluate candidate leading relationships with information available at each historical cutoff, realistic publication latency, delisted securities, rolling out-of-sample windows, and simple benchmarks. When evaluating a trading application, also account for execution costs and implementable timing. Report stability across sectors and regimes, false positives, multiple-testing controls, and whether filings add information beyond price/volume and known events. Correlation does not identify the cause of a move.

## 30. Historical Market Archive and Operating Architecture

### 30.1 End-to-End Data Path

**Source registry and permissions → scheduled collectors → immutable raw archive → parsing and validation → dated identity/classification joins → normalized facts → frozen analytical snapshots → indicators and reconciliations → ticker/sector reports.**

```mermaid
flowchart LR
  A[Filings and official disclosures] --> C[Source collectors]
  B[Market feeds and economic releases] --> C
  C --> D[Immutable raw archive]
  D --> E[Parse and validate]
  E --> Q[Quarantine unresolved records]
  E --> F[Versioned normalized facts]
  R[Entity security and GICS history] --> F
  F --> S[Frozen as-of snapshots]
  S --> I[Indicators and activity measures]
  I --> V[Ticker and sector reports]
  D --> P[Independent backup and restore checks]
  F --> P
```

Extend the modular application from Section 22. Separate high-volume market-data workers from disclosure parsing and economic-model execution when their workloads justify it. The archive is the evidence record; a dashboard cache is disposable. No collector silently replaces historical raw files when a publisher revises the same URL.

| Component | Responsibility and output |
|:---|:---|
| Source and rights registry | Publisher, endpoint, coverage, cadence, expected lag, entitlement, storage/redistribution conditions, terms version and source status |
| Regulatory/form registry | Jurisdiction, form/schema edition, covered filer categories, effective/compliance dates, deadline rules and public/confidential fields |
| Security master | Issuer, instrument, listing, ticker history, currency, exchange/calendar, identifier aliases, corporate actions and underlying relationships |
| GICS history service | Taxonomy releases, official issuer assignments, effective dates, knowledge dates, permitted use, and distinct estimated mappings |
| Market capture workers | Licensed messages/files, sequence checks, cancels/corrections, session/calendar handling and durable checkpoints |
| Disclosure collectors | Filing discovery, accession/document retrieval, attachments, amendments and point-in-time availability evidence |
| Parser and resolver | Structured extraction first; OCR/document parsing with confidence, original page/field links, and review queue |
| Institutional relationship service | Filer/manager/fund/owner/custodian identity, affiliations and aggregation perimeters |
| Snapshot builder | Exact manifest of facts, classifications, adjustment factors, code and available-time cutoff |
| Activity engine | Versioned metrics, coverage, transparent flags, GICS aggregation and evaluation |
| Archive operations | Integrity checks, retention tiers, backups, restore drills, access audit and deletion enforcement where required |

### 30.2 Core Historical Records

| Record | Key / dimensions | Required history |
|:---|:---|:---|
| `SourceCapture` | Source, capture ID, original URL/object ID, checksum | Request parameters, response time/status, byte length, content hash, acquired time, terms version |
| `Entity` / `EntityRelationship` | Permanent entity IDs and role relationship | Valid-from/to and recorded-at; evidence, identity confidence, parent/manager/owner roles |
| `Security` / `Listing` / `IdentifierHistory` | Security ID, listing ID, identifier type/value | Issuer, instrument terms, venue, ticker intervals, currency, ADR/share-class links, delisting |
| `ClassificationAssignment` | Issuer, taxonomy/version, GICS code | Effective-from/to, first-known time, source, official/inferred flag; no overwrite on reclassification |
| `CorporateAction` | Security, action ID and version | Announcement, ex/effective/record/payment dates as applicable; split/merger terms, source and correction history |
| `MarketEvent` | Feed/channel/session plus source event or sequence ID | Execution and publication/receipt timestamps, conditions, price, size, correction/cancel lineage; preserve original event |
| `MarketBar` | Security/listing, interval, session, source and version | OHLCV, turnover, adjustment basis, completeness and input-manifest hash |
| `Filing` / `FilingLine` | Accession or source document ID, table/row ID | Filer, issuer, form/version, report/transaction dates, public time, original text, amendment relationships |
| `OwnershipPosition` | Reporting scope, security and position date | Quantity/value units, discretion, voting, options indicator, filing lineage and coverage |
| `DisclosedTransaction` | Economic-event ID plus evidence IDs | Reported buyer/seller role, code, amount/range, date precision, footnotes, source matches and deduplication decisions |
| `EconomicObservation` | Series, geography, observation period and vintage | Release/public time, value/status, units, classification, revisions and original producer |
| `IndicatorDefinition` / `IndicatorValue` | Definition release, scope, cutoff and snapshot | Formula, timing/target, baseline, features, uncertainty, quality and evidence lineage |
| `RunManifest` / `ArchiveManifest` | Immutable manifest ID and hash | Files/partitions, row counts, checksums, source/parse/schema/model versions and dependencies |

Retain both **valid time** (when the fact applies) and **recorded time** (when the platform stored this version). Add public availability as an independent field, with precision and evidence. An imported historical filing can have a public date years before acquisition; do not rewrite its acquisition date to simulate live possession.

Support two explicit query modes. **Public-as-of reconstruction** selects only versions demonstrated to have been public by the cutoff. **Platform-as-of replay** additionally requires that those versions and mappings had been captured and usable by the platform then. If historical publication time is unknown, flag it and use a conservative eligibility rule; an uncertain midnight timestamp is not exact evidence.

For date-only disclosures, an intraday backtest cannot assume morning availability. Apply the model's documented conservative next-session rule or exclude the record. SEC acceptance, public dissemination and a vendor's delivery timestamp are not assumed interchangeable.

### 30.3 Storage Layout and Revision Strategy

Use immutable object storage for original XML, JSON, text, PDFs and licensed feed objects; a transactional relational store for identities, schedules and manifests; and partitioned columnar facts for historical analytics. A table format with snapshot history can support atomic publication and versioned reads. Choose products after measuring workload, rights and operating cost; these are component contracts, not a vendor commitment.

Conceptual object layout:

```text
raw/{source}/{capture_date}/{document_or_batch_id}/{content_hash}.{format}
normalized/{dataset}/{schema_version}/{market}/{event_date}/{batch_id}.parquet
reference/{entity_or_security_or_gics}/{release_id}/...
snapshots/{snapshot_id}/manifest.json
reports/{model_release}/{run_id}/...
```

Store raw market values and versioned adjustment factors separately. Produce split-adjusted prices/volumes and dividend-adjusted total-return series as explicitly named derivatives. Never overwrite raw OHLCV with an adjusted series or use a current adjustment table in a historical replay without declaring that basis. Capture corporate actions and classification history from the outset; today's issuer/ticker list cannot reconstruct departed securities.

Incremental collectors use durable cursors, idempotency keys, retries with backoff, and overlapping discovery windows. Commit raw bytes before advancing the durable checkpoint. Only publish a normalized batch after its checks pass; parsing failure leaves raw evidence intact. Reprocessing creates a new parser/result version, not a second economic transaction.

Amendments may replace a report, supplement it, or correct selected lines. Resolve them according to the form's semantics. A 13F amendment that adds omitted holdings cannot be handled blindly as a full replacement. Store original and revised views, and exclude amendments unavailable at the requested cutoff. Price-feed corrections likewise update a derived current view while preserving the original event history.

### 30.4 Regular Capture and Archive Schedule

This is the **proposed application schedule**, not a scheduled task activated by this document. Source clocks use their local market/agency calendars; archive timestamps use UTC with the source time zone retained. Configure delays and throttling per permitted endpoint rather than repeatedly downloading unchanged pages.

| Cadence / trigger | Capture and processing | Archive / reconciliation action |
|:---|:---|:---|
| Continuous during subscribed sessions | Licensed trade/quote events, if intraday mode is enabled | Persist bounded batches and checkpoints; detect gaps before declaring session complete |
| Every 5–15 minutes during supported publishing windows | Incremental SEC discovery where permitted; other disclosures at their supported cadence | Save new originals and attachments by ID/hash; deduplicate repeated discovery |
| On economic/public-report release | Economic vintage, COT, holdings and official-statistics publication | Save the exact release and publication metadata before transformation |
| Each market close | Preliminary EOD market facts, shares/NAV where supplied, corporate actions and classifications | Freeze a preliminary session snapshot; extended-hours data remain separately scoped |
| Overnight / next source business day | Reconcile market summaries and corrected daily files; compare filing indexes | Publish a versioned reconciled EOD snapshot; “reconciled” does not mean immune to later correction |
| Daily official-disclosure check | Permitted House/Senate/OGE/judiciary discovery or request-status update | Record successful no-new-results checks separately from access failure; archive new public records |
| Weekly | Released COT, fund-flow estimates, OTC publications and revision backfill | Reconcile expected reports and trailing windows; gap report with affected tickers/sectors |
| Monthly | Source/schema/terms changes, entity-role changes, retention transitions and integrity sampling | Freeze monthly manifest; move eligible older partitions to cold storage without changing object identity |
| Quarterly | 13F cycle, public N-PORT observations and other periodic source cycles | Reconcile expected filer population, amendments, holding totals, and GICS exposure coverage |
| Annually and upon announced change | Taxonomy/form editions, institution master review and historical coverage audit | Freeze annual reference release and archive catalog; retain previous releases |
| After outage or missed publication | Resume from durable cursor; backfill and compare against source indexes | Restore coverage before removing stale/incomplete flags; never silently fill gaps with zeros |

For SEC access, use identified clients, efficient index/bulk retrieval, and centralized throttling below the published maximum of 10 requests per second across the application. Overnight bulk API archives support reconciliation; individual submissions/archives supply filing details and ownership XML. The XBRL financial APIs are not substitutes for parsing ownership forms. [SEC access guidance](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data), [SEC APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces).

Economic vintages can use [ALFRED](https://alfred.stlouisfed.org/) where available, while retaining the original producer, release, and actual timestamp precision. ALFRED does not supply all series or guarantee intraday availability evidence for every observation.

### 30.5 Retention, Recovery, and Capacity

Proposed defaults below are architecture settings, not statutory retention periods. Source licenses, permitted uses, deletion requirements and contractual limits override a blanket retention target. Store those policies in the source registry and propagate them to derived data and exports.

| Data class | Proposed access tier | Proposed retention policy |
|:---|:---|:---|
| Raw public filings, normalized disclosure facts and economic vintages | Recent two years readily queryable; older objects archived | Retain supported full history where permitted; preserve original versions and manifests |
| Security master, GICS history, corporate actions and identity mappings | Current plus historical lookups online | Retain every permitted version necessary to interpret saved facts and runs |
| Daily bars, corporate fundamentals, sector measures and run manifests | Recent five years online, older years in analytical archive | Retain supported full history where permitted; aim for multiple economic cycles without claiming unavailable history exists |
| Licensed ticks/quotes | Illustrative 90-day hot window, then cold | Default one year only if entitlement/budget permits; extend for selected research or replay requirements; report exact retained coverage |
| Derived intraday bars | Queryable recent history, partitioned archive | Retain only within input/derived-data rights; preserve construction version and completeness |
| Temporary caches and working extracts | Short-lived | Expire after a configured processing/retry window; never use as the only copy of evidence |
| Backups and audit records | Independent protected storage | Policy follows source constraints and reproducibility needs; retain restore/deletion evidence |

Archiving moves data to a durable tier; backup protects against loss. Maintain an independently recoverable copy of permitted evidence, metadata and manifests, with separate credentials and failure domains. Test sampled restores monthly and an end-to-end recovery quarterly. Proposed service objectives: durable intraday checkpoints no more than five minutes apart, completed EOD recovery point within one business day, and core historical-query restoration within one business day. These objectives require measurement before production acceptance.

Before buying feeds or sizing storage, measure `events per day × compressed bytes per event × retained days × replica count`, plus indexes, snapshots and derived products. Price quote-heavy feeds separately from trades. A daily-only first release can serve EOD activity screens and filing history; it cannot claim to reproduce historical order-book depth or intraday signals. Declare that limitation at the dataset level.

### 30.6 Acceptance Criteria and Delivery Sequence

Extend the delivery gates in Section 24 with this market-data track:

1. **Reference foundation:** establish the security/entity master, all eleven GICS sectors and dated assignments; retain unmapped securities and permitted historical universe data.
2. **Daily evidence:** ingest one authorized EOD market source, corporate actions, and SEC Forms 3/4/5, 13D/G, 13F and issuer filings; prove reproducible publication-date screens.
3. **Institutional and official disclosures:** add applicable public fund, plan, insurer and government records; demonstrate identity resolution, amount bands, amendment semantics and source-rights enforcement.
4. **Sector board:** deliver ticker drill-downs, separate activity panels, leading/current/trailing context, coverage and filing links; keep ETF and constituent measures distinct.
5. **Archive operations:** run a full capture/reconcile/archive/restore cycle and show the same historical report from its manifest after recovery.
6. **Expanded feeds and evaluation:** add licensed intraday, options, credit and international sources; evaluate forecasting value only after point-in-time correctness is established.

Required acceptance cases:

- An after-hours filing does not enter an earlier closing-price signal; a later amendment does not rewrite the earlier as-known result.
- A synthetic 2-for-1 split converts 100 old shares to 200 comparable shares without creating a purchase; raw historical prices remain unchanged.
- A delisted ticker remains in the historical universe; a recycled symbol resolves to the correct issuer and listing for its date.
- A historical GICS reclassification preserves the original sector view and produces a separately labeled restated view.
- A 13F manager/affiliate/fund overlap and a joint insider report do not multiply the same exposure; unresolved overlap is disclosed.
- A holdings value increase caused only by price appreciation is not labeled inflow; a missing prior filing is not treated as a zero position.
- An official-disclosure range stays a range; an unresolved security never receives an invented ticker.
- A trade cancel/correction changes the reconciled bar once; a repeated ingestion batch changes no totals.
- Source outage, market holiday, genuine zero activity and no reportable disclosure are distinct statuses.
- Sector totals reconcile to the eligible classified universe plus explicit residuals; source coverage and reference dates are visible.
- A restored archive reproduces the selected snapshot; expired/unsupported data rights block affected retrieval or export with an explicit status.
- A future or delayed regulatory feed remains `Planned` or `Unavailable`, not a silent empty series suggesting no activity.

No live data collectors, feed subscriptions, trading actions, or recurring jobs are created by this architecture document. The deliverable specifies what to build, preserve, validate and display.

## 31. Factual and Calculated Measure Definitions

### 31.1 A Measure Set at Every Hierarchy Node

Every world, country, market, sector, and company node has a **measure set** containing the factual items and calculation definitions applicable to that node. Industry groups, industries, sub-industries, establishments and individual securities can use the same mechanism where finer detail is needed. These measure sets are the analytical leaves beneath each hierarchy node; calculation is not restricted to the lowest company tier.

For example, a company exposes price observations, revenue observations, market capitalization, P/E, P/S and valuation classifications. A sector exposes compatible aggregates, aggregate valuation multiples, production, employment and activity measures. A country exposes published or calculated GDP, defined debt measures, jobs, exports/imports and a market-capitalization-to-GDP measure. The world exposes compatible cross-country totals and explicitly consolidated accounts.

The hierarchy remains a navigation view over the relationships described in Section 2.1. A calculation at a country node can depend on a country statistical observation directly; it need not be assembled from the listed companies underneath the screen. The existence of a hierarchy branch does not establish that its children are a complete, non-overlapping statistical population.

```mermaid
flowchart TD
  W[World] --> C[Country]
  C --> M[Market]
  M --> S[Sector]
  S --> B[Company]
  W -.-> WM[World measure set]
  C -.-> CM[Country measure set]
  M -.-> MM[Market measure set]
  S -.-> SM[Sector measure set]
  B -.-> BM[Company and security measure sets]
```

Every measure set offers **Facts, Calculations, Classifications, and Evidence**. The same measure can be viewed at several levels only where an explicit definition permits it. “Price” at company/security level does not imply there is one raw “price” for a heterogeneous sector or country; those levels may instead define an index, unit value, or weighted price measure.

### 31.2 Definitions Are Separate from Values

Use four related objects:

| Object | Purpose | Example |
|:---|:---|:---|
| `MeasureDefinition` | Defines what an item means: name, purpose, scope, unit and interpretation | Trailing diluted P/E for a common-share class |
| `FactDefinition` | Defines how an externally reported or directly observed value is obtained and accepted for a measure | Official closing price from a named feed, session and eligible field |
| `CalculationDefinition` | Defines how a measure is produced from other facts or calculated values | Closing price divided by compatible trailing diluted EPS |
| `MeasureValue` | Stores one sourced or calculated value under an exact definition and context | 20.0× for a security at a specified cutoff, with input lineage |

Fact and calculation definitions use the **same definition contract**. They differ in production method: source/extraction rules versus executable dependencies and formula. A named measure can have multiple approved producer definitions, such as published GDP and an independently calculated GDP reconciliation. Those values remain separate by producer/method; one does not silently overwrite or corroborate the other merely because the numbers match.

“Factual” here means **reported or observed evidence**, not an assertion of perfect certainty. An official GDP release is an externally supplied estimate with revisions. A vendor's daily volume is an upstream aggregation. Both can enter through fact definitions while retaining their actual measurement origin. If the platform computes session volume from individual trades, that output comes from a calculation definition instead. Preserve both routes and compare them under a declared reconciliation rule.

Do not put scenario assumptions or forecasts into the observed-data category. A price target, estimated fair value, inferred trade direction, or projected GDP remains model-generated or externally forecast evidence with its status visible.

### 31.3 Shared Definition Contract

Every registered factual or calculated item has the fields below. Templates may supply defaults, but the resolved definition used in a run is complete and immutable.

| Field group | Required content | Why it matters |
|:---|:---|:---|
| Identity | Stable `MeasureId`, `DefinitionId`, release/version, name, aliases, owner and status | Renaming a measure must not break historical dependencies |
| Meaning | **Name, purpose, plain-language definition**, interpretation and limitations | Users can understand a factual item as readily as a calculation |
| Value type | Decimal/integer, money, price, quantity, rate, multiple, index, interval, category or distribution | A valuation category is not an additive number |
| Unit and scale | Currency, currency/share, shares, persons, jobs, hours, physical unit, percent/fraction, index base or multiple | Prevent million-versus-unit errors and prices mixed with monetary totals |
| Grain and scope | World/country/market/sector/company/security; statistical unit; eligible population; geography; classification release | Prevent mismatched denominators and duplicate populations |
| Time basis | Event/stock date, flow interval, frequency, fiscal/calendar basis, session, trailing/forward window | Distinguish a debt stock from an annual GDP flow |
| Accounting/valuation basis | Nominal/real, price base, gross/net, consolidation, book/market value, continuing/total operations and share basis where relevant | Identically named measures may not be comparable |
| Information basis | Public-availability policy, allowed evidence cutoff, acquisition mode, revision selection, age limits | Reproduce what was knowable at the time |
| Producer | Fact-source/extraction specification or calculation dependencies/formula; method ID | Separate meaning from how a value was obtained |
| Aggregation behavior | Across entities, geography, time, classes and currencies; weights; exclusions; residual policy | Aggregation is a property of the measure, not of the chart |
| Validation | Required inputs, admissible ranges, denominator rules, tolerances, coverage minimums and failure statuses | Missing or undefined values cannot become plausible zeros |
| Interpretation | Leading/current/trailing target and horizon if applicable; comparison basis; classification thresholds if any | Preserve the timing model from Section 26 |
| Provenance and governance | Methodology/source links, terms, author/reviewer, superseded release, change reason and evaluation evidence | Permit audit and controlled revisions |

Each `MeasureValue` records definition release, producer/method release, entity/scope ID, observation period, cutoff, value or interval/category, unit, available time, produced time, snapshot/run IDs, quality, coverage, and original evidence/input references. Value status and evidence type are independent: a provisional published estimate can still be usable with qualification.

### 31.4 Fact-Specific and Calculation-Specific Requirements

A fact definition adds publisher/producer, source dataset and field or document location, query/extraction rules, source identifier keys, reported precision, amendment handling and collection cadence. Store the original value and unit; normalized currency or scale conversions are traceable transformations. Document extraction retains the page/table/line or structured-field reference.

A calculation definition adds named inputs with allowed definition versions, expression or algorithm, evaluation context, time alignment, rounding/precision, dependency graph, missing-data behavior, and output contract. Inputs can come from other hierarchy levels or from earlier calculations. Outputs can be numeric or categorical, and a produced value can become an input to another calculation without losing its derivation chain.

For example: **trade facts → session volume → relative volume → activity flag** and **price + shares → capitalization; capitalization + revenue → P/S; P/S + peer distribution → relative valuation category**. A valuation category is a calculation result with a rule definition, not an unexplained descriptive label.

The prior `IndicatorDefinition` becomes a specialized measure definition with target/horizon/timing fields. Existing `EconomicObservation`, `MarketBar`, `OwnershipPosition`, account lines and result records reference the shared measure registry; this extends their contracts instead of introducing a competing calculation system.

### 31.5 Attaching Definitions to the Hierarchy

`NodeMeasureBinding` connects a hierarchy node to a definition release, source/calculation producer, scope selector, parameter set, schedule and display position. A `MeasureSetDefinition` supplies reusable packages such as Common Company Financials, Bank Valuation, GICS Sector Activity, Country Accounts, and World Accounts.

Resolve bindings in a declared order: shared base package, level package, sector/instrument specialization, then explicit node override. Conflicts in meaning, units or accounting boundaries block binding; they are not resolved by whichever definition loads last. A parameter change preserves meaning only if it stays within the definition's permitted parameterization; changing the economic concept requires a distinct measure or definition release.

Each applicability rule returns `Applicable`, `NotApplicable`, or `NeedsConfiguration`. For example, a private company may have financial statements without a quoted share price. A bank may require a different leverage/valuation package from an industrial company. Do not create a price, market capitalization, or P/E for an entity that lacks the necessary security or valuation evidence.

Expose measure sets at each level with a consistent record: **Name → Purpose → Definition → Value and units → Date/cutoff → Calculation or source → Quality and evidence**. A user can select any result and inspect the entire dependency path to factual observations.

## 32. Factual Inputs and Calculations Across the Hierarchy

### 32.1 Shared Factual Input Catalog

The following is a starter definition catalog. Each row supplies the required name, purpose and meaning; Section 31's full contract supplies the remaining metadata before execution. Prefixes identify illustrative permanent IDs, not an implemented API. Inputs are sourced at their native grain and only propagated through permitted transformations.

| ID / factual item | Purpose | Definition and native grain | Source / boundary |
|:---|:---|:---|:---|
| F01 Trade price | Establish executed exchange value | Currency per unit for one eligible executed security transaction, with event/condition ID | Authorized trade feed; not bid, ask, adjusted price, or a valuation estimate |
| F02 Official closing price | Establish the selected session's price reference | Publisher-designated close for one listing/session | Exchange/feed rule and revision; different from an arbitrary last print |
| F03 Reported session share volume | Measure executed trading activity | Eligible shares reported for one listing/security and defined session | Source coverage and correction status; not orders, unique investors, or outstanding shares |
| F04 Shares outstanding | Scale security prices into equity value | Outstanding shares by issuer/share class at a stated date | Filing or authorized reference source; distinguish treasury shares, float and diluted weighted-average shares |
| F05 Revenue | Measure reported business sales | Recognized revenue for an entity/perimeter and accounting period | Company financial statements; not cash received or GDP |
| F06 Common earnings and EPS | Supply shareholder earnings denominators | Net income attributable to common shareholders and basic/diluted EPS, each separately defined | Filed financials; share class, dilution, discontinued operations and period basis |
| F07 Assets, liabilities and common equity | Supply balance-sheet positions | Separately named statement lines at a date and perimeter | Gross positions and relevant common-shareholder equity; do not treat all liabilities as debt |
| F08 Debt, cash and interest expense | Measure financing exposure | Separate debt/cash stock definitions and interest-expense flow | Instrument boundary, lease treatment and restricted cash policy required |
| F09 Operating cash flow and capital expenditure | Measure cash generation and investment | Separate period flow observations, with capex stored under a declared sign convention | Cash-flow statements; distinguish capex from all investing cash flows |
| F10 Employment, jobs, FTE and hours | Measure labor activity | Separate observations for employed persons, occupied jobs, full-time equivalents and hours | Establishment/household/administrative sources; these units are not interchangeable |
| F11 Output and intermediate consumption | Supply production-account inputs | Productive output and inputs used during the period at compatible prices | Statistical industry accounts or qualified establishment records; company sales require a bridge |
| F12 Published GDP | Supply official country production estimate | Nominal or real GDP as a distinct series for a country/period/vintage | Statistical agency; a source estimate, not a sum of listed-company revenue |
| F13 Final expenditure components | Support GDP reconciliation | Consumption, investment, government final expenditure and trade under a declared accounts framework | Component boundaries are method-specific; exclude government transfers from purchases |
| F14 Government and other borrower debt | Describe outstanding obligations | Debt-instrument liabilities for a specified institutional sector at a date | General government, central government, public sector, households and corporations are separate measures |
| F15 Exports and imports | Measure cross-border economic transactions | Separate outbound/inbound goods or services series for a geography/period | Customs and balance-of-payments bases remain separate until explicitly bridged |
| F16 Population and labor force | Provide household/economic denominators | Population and labor-force counts for defined residence, age and reference date/period | National/ILO-compatible statistical sources; avoid inconsistent coverage |
| F17 FX rate and price deflator | Convert compatible values or measure real change | Named currency pair/rate convention or price-index series/base | End-period versus period-average rates and deflation methods explicitly selected |
| F18 Service availability and needs coverage | Measure effective economic outcomes | Delivered service, eligible population, and population meeting the defined minimum | Operator/survey evidence; overlap and quality thresholds retained |
| F19 Security/GICS membership | Resolve who belongs to a calculation universe | Dated issuer/security relationship and official/inferred classification | Reference observation; not a numeric value to sum |
| F20 Disclosed holding/transaction | Identify publicly reported investor activity | Position or transaction with filer, security, amount/range and source dates | Section 27 forms; reporting scope and public availability remain attached |

Fact sources are specified in Sections 17 and 27. Company financial-reporting references include [SEC 10-K](https://www.sec.gov/files/form10-k.pdf), [10-Q](https://www.sec.gov/files/form10-q.pdf) and [SEC financial-statement guidance](https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide). Labor definitions must preserve the distinction between payroll jobs and employed persons. [BLS survey comparison](https://www.bls.gov/web/empsit/ces_cps_trends.htm).

### 32.2 Company and Security Calculations

These formulas specify proposed calculation variants; they do not imply that every provider uses the same convention. A percent result multiplies the stated fraction by 100. Trailing twelve months (TTM) means a non-overlapping annual flow window under the issuer's fiscal calendar. Published EPS history may require corporate-action and accounting adjustments; summing rounded quarterly EPS is not automatically identical to an annual reported EPS.

| ID / name | Purpose | Calculation definition | Required boundary / exceptional state |
|:---|:---|:---|:---|
| C01 Common equity market capitalization | Measure common equity market value | Sum of class price × outstanding shares for each eligible common class, counting each underlying class once | One dated share inventory; cross-listings/ADRs do not create extra shares; unpriced material classes produce incomplete coverage or an explicit estimate |
| C02 Trailing diluted P/E | Compare share price to reported earnings | Compatible share price / TTM diluted EPS | Security/share-class basis; nonpositive EPS returns `NotMeaningful` for this conventional multiple |
| C03 Equity-value-to-common-earnings | Support comparable entity/portfolio aggregation | Common equity market capitalization / TTM earnings attributable to common shareholders | Distinct from per-share diluted P/E when share-count/dilution conventions differ |
| C04 Price-to-sales (P/S) | Compare equity value to sales | Common equity market capitalization / TTM revenue | Positive revenue and matched company perimeter; classify zero/negative denominator explicitly |
| C05 Price-to-book | Compare equity value with reported common equity | Common equity market capitalization / common shareholders' book equity | Nonpositive equity is `NotMeaningful`; acquisition accounting affects comparisons |
| C06 Enterprise value (EV) | Define a financing-adjusted business-value proxy | Common equity capitalization + preferred equity value + noncontrolling interest + defined interest-bearing debt − eligible cash/cash equivalents | Each component and market/book basis declared; lease/restricted-cash policy fixed; not a universal fair value |
| C07 EV/revenue and EV/EBITDA | Compare business value to operating scale | Separate EV / TTM revenue and EV / defined TTM EBITDA calculations | EBITDA must have its own definition/reconciliation; banking/insurance applicability assessed separately |
| C08 Net margin | Measure earnings conversion | Defined net income / revenue | Same period and consolidation basis; loss margins may be valid negative values |
| C09 Free cash flow (FCF) | Measure cash remaining after selected capital investment | Operating cash flow − capital expenditure paid, with capex represented as positive outflow | This is the selected simple FCF variant, not all possible cash available to owners |
| C10 FCF yield | Compare cash generation with equity value | Defined TTM FCF / common equity market capitalization | Declare levered/unlevered basis; negative result may be informative |
| C11 Return on common equity | Measure profitability against book capital | Common earnings / time-aligned average common equity | Average convention and nonpositive-equity rule explicit; not an average of quarterly ratios |
| C12 Net debt and leverage | Describe financing burden | Defined debt − eligible cash; separately net debt / defined EBITDA | Nonpositive EBITDA blocks the conventional multiple; net cash is retained as negative net debt |
| C13 Revenue growth | Measure comparable operating expansion | Current comparable-period revenue / prior comparable-period revenue − 1 | Specify year-over-year or other window; scope/FX/acquisition effects and zero baseline qualified |
| C14 Dividend yield | Compare distributions with price | Defined trailing cash dividends per share / compatible price | A forward declared/expected-dividend variant has a separate producer and label |
| C15 Value added and labor productivity | Connect company operations to the real economy | Qualified output − intermediate consumption; separately real value added / hours | Prefer establishment activity bridge; revenue per employee is a different measure |
| C16 Trading turnover and relative volume | Describe security activity | Reuse the definitions from Section 29.2 | Do not create a competing version of the same daily-volume formula |
| C17 Relative valuation category | Summarize valuation versus comparable peers | Map a permitted valuation percentile to a named category under a versioned rule | Peer universe, metric, eligibility, weights, thresholds and minimum sample explicit |
| C18 Model-implied valuation category | Compare price with estimated fair value | Map price / model-estimated fair value to defined bands | Separate from relative valuation; preserve model assumptions and uncertainty |

P/E's familiar price-to-EPS relationship is described by [Investor.gov](https://www.investor.gov/introduction-investing/investing-basics/glossary/price-earnings-pe-ratio). C03 deliberately defines a separate entity multiple so changes in weighted-average diluted shares do not get hidden inside an asserted equivalence with current capitalization.

For C17, an illustrative rule might label a positive-earnings company's P/E below the peer 25th percentile `LowerMultiple`, between the 25th and 75th percentiles `MiddleMultiple`, and above the 75th percentile `HigherMultiple`. Require a declared comparable industry/sub-industry and minimum eligible peer count; retain exclusions. These are proposed relative categories, not claims of underpricing or investment recommendations. A loss-making company is `NotMeaningfulForPE`, not automatically expensive or cheap. Other metrics such as P/S may remain calculable under their own rules.

C18 can use `BelowModelRange`, `WithinModelRange`, or `AboveModelRange`, but only after a separate valuation model produces the range. A discounted-cash-flow valuation or forecast is a model result, never promoted to a factual observation of intrinsic value. The platform can display both relative and model-implied categories when they disagree.

### 32.3 Sector and GICS Industry Calculations

Apply these definitions at sector, industry group, industry or sub-industry through an explicit membership binding. Keep the **listed-company financial universe** distinct from the **resident productive-activity universe**. Public companies do not fully represent a country's sector, and GICS market value does not measure domestic value added.

| ID / name | Purpose | Definition / formula | Aggregation requirement |
|:---|:---|:---|:---|
| S01 Listed-universe capitalization | Measure the selected securities' equity value | Sum eligible C01 values under a defined issuer/class perimeter | Remove duplicate listings; describe treatment of listed parent/subsidiary equity and cross-holdings |
| S02 Aggregate equity earnings multiple | Compare group equity value with group earnings | Sum matched equity capitalizations / sum matched common earnings | C03 basis; nonpositive total earnings gives `NotMeaningful`; include loss firms under the stated full-population rule, or explicitly label a separate positive-earners subset |
| S03 Aggregate P/S | Compare equity value with aggregate business sales | Sum matched capitalizations / sum matched TTM revenues | Same issuer population and perimeter; not a GDP multiple |
| S04 Margin and growth | Measure group financial performance | Sum income / sum revenue; growth from comparable aggregate-period revenue | Recompute from totals; keep fiscal alignment and membership-change bridges |
| S05 Sector output and value added | Measure productive contribution | Sum disjoint compatible activity output and intermediate use; value added = output − intermediate consumption | NAICS/ISIC-to-GICS exposure bridge with residuals; taxes/valuation follow national accounts |
| S06 Sector jobs and hours | Measure labor used by productive activities | Sum disjoint establishment job counts or period hours under separate definitions | Occupation is an additional dimension; employed-person totals require deduplication |
| S07 Sector labor productivity | Measure output per unit of labor | Compatible real value added / hours | Country price/volume methodology and real aggregation specified |
| S08 Sector trade exposure | Measure foreign sales/input dependence | Mapped exports, imported inputs, and defined export/output or import-use ratios | Product/producer/use mappings are different; no duplicate wholesaler/manufacturer attribution |
| S09 Sector concentration | Measure shares within a defined activity market | Sum squared producer shares; use 0–1 shares or declare a 0–10,000 scale | Market definition and denominator required; GICS membership alone is not a competition market |
| S10 Sector activity and valuation distribution | Describe breadth, turnover and dispersion | Section 29 metrics plus eligible multiple percentiles and category counts/shares | Specify equal/size/value weights; category percentages are recomputed, not averaged |

The industry-account distinction between gross output and value added is documented by [BEA's industry accounts guide](https://www.bea.gov/industry/industry-economic-accounts-information-guide). A sector's reported business revenue can coexist with its mapped output and value added; the three measures keep different names and definitions.

### 32.4 Market-Level Calculations

First define the market: a securities universe, product/service market, geographic customer market, or physical trading market. Apply the appropriate measure package; do not mix all these meanings in one market total.

| ID / name | Purpose | Definition / formula | Boundary |
|:---|:---|:---|:---|
| M01 Securities-market capitalization and valuation | Describe the selected investment universe | Apply S01–S03 calculation templates to market membership | A market may span sectors/countries; avoid adding overlapping markets |
| M02 Market return, breadth and liquidity | Describe current trading conditions | Reuse Section 29 return, turnover, spread and breadth definitions | Trading universe, weights and session fixed; not a sum of prices |
| M03 Product-market sales and share | Describe demand served and supplier position | Eligible sales and supplier sales / total market sales | Deduplicate transactions and define geography/product/customer boundaries |
| M04 Unit price and price index | Describe pricing for comparable output | Revenue / homogeneous quantity for unit value; separately a specified fixed/changing-basket index | Product-mix changes affect unit value; an index requires base, basket, weights and chaining rules |
| M05 Capacity utilization | Measure operating headroom | Actual compatible output / usable capacity for the same period | Matching physical units and usable capacity; heterogeneous outputs require a separate index |
| M06 Supply-demand balance | Measure shortages or surpluses | Opening inventory + production + eligible inflows − use − eligible outflows − losses = closing inventory | Physical/accounting boundary explicit; cross-market flows are not necessarily national trade |
| M07 Needs/service coverage | Measure effective access | Distinct eligible people meeting a defined service minimum / eligible population | Cohort overlap, affordability and quality rules retained |
| M08 Concentration and import dependence | Measure supplier and external-input exposure | S09 concentration; eligible imported supply / defined domestic use | Import dependence is tied to geography/product, not merely a securities venue |

### 32.5 Country / Economy Calculations

Each country retains official published facts, independently calculated reconciliations, and model estimates as distinct producers. Country statements cover resident institutional sectors and production beyond listed businesses.

| ID / name | Purpose | Calculation definition | Required basis |
|:---|:---|:---|:---|
| E01 Nominal GDP, production route | Measure domestic value produced | Sum compatible gross value added + taxes less subsidies on products | Resident production, period and price basis; published official GDP can be a separate sourced value |
| E02 Nominal GDP, expenditure route | Reconcile final expenditures with domestic production | C + I + G + X − M under the selected component convention | For the US-style grouping, I is private investment and G includes government consumption/investment; an alternative SNA grouping needs its own components to avoid double-counting public investment |
| E03 Real GDP growth | Measure change in production volume | Compatible current real GDP / prior real GDP − 1 | State year-over-year or quarter-over-quarter; annualized quarterly growth uses `(current/prior)^4 − 1`, not multiplication by four |
| E04 Nominal GDP per capita | Scale production by population | Nominal GDP / compatible average population | A living-standard PPP/real variant is separately defined; not household disposable income |
| E05 Government gross debt | Measure specified government obligations | Sum outstanding debt-instrument liabilities within declared government perimeter and consolidation | Distinguish central/general government/public sector, instrument coverage, valuation and date |
| E06 Government debt/GDP | Compare debt stock to annual production scale | E05 at date / annual or trailing-four-quarter nominal GDP × 100 | Same currency; denominator cannot be one unannualized quarter without a distinct label |
| E07 Household, corporate and total nonfinancial credit | Measure borrower financing exposure | Separate borrower-sector totals and their explicitly defined combined total | Use compatible debt instrument/source basis; do not add BIS total credit to its components |
| E08 Employment, jobs and unemployment rate | Describe labor utilization | Separate valid employed-person/job aggregates; unemployed persons / labor force × 100 | Survey definitions, reference period and age/residence scope fixed; jobs are not the unemployment denominator |
| E09 Employment growth and participation | Describe labor trends and available workers | Comparable employment growth; labor force / eligible population × 100 | Do not blend establishment counts and household estimates |
| E10 Exports and imports | Measure international exchange | Separate compatible goods/services outbound and inbound totals | Balance-of-payments and customs concepts require a bridge; imports are not proof of economic damage |
| E11 Trade balance and trade/GDP | Describe net trade and gross trade intensity | X − M; separately `(X + M) / nominal GDP × 100` | Gross trade intensity can exceed 100%; it is not the share of GDP produced by trade |
| E12 Gross national income | Measure residents' primary income | GDP + net primary income from abroad | Match accounts and period; multinational earnings location can differ from production |
| E13 Saving and net lending/borrowing | Describe resources for capital formation and financing | Reuse Section 19 income/capital-account identities | Government and total-country measures are separate |
| E14 Buffett-style market capitalization/GDP | Compare listed equity value with domestic production scale | Eligible domestic listed market capitalization / annual or TTM nominal GDP × 100 | Exact equity universe, share classes, currency, valuation date and GDP vintage named; see Section 32.7 |
| E15 External debt and international investment position | Describe cross-border financing exposure | Defined residents' debt liabilities to nonresidents; separately external financial assets − liabilities for net IIP | Residency, not currency, determines external status; net IIP includes instruments beyond debt |
| E16 Real labor productivity and needs coverage | Describe productive capacity and distributional outcomes | Compatible real output / hours; separate service coverage from M07 | Productivity and household access do not collapse into one economic-health label |

For GDP construction and the treatment of imports, see [BEA's expenditure-method explanation](https://www.bea.gov/index.php/news/blog/2025-06-03/bea-blog-expenditures-approach-measuring-gdp). Imports are subtracted to remove foreign production already present in expenditures, not as an arbitrary penalty for trade.

Debt is defined by included debt instruments and institutional boundaries, rather than by all balance-sheet liabilities. Preserve each source's definition, including its consolidation and valuation. [IMF debt-accounting definitions](https://www.elibrary.imf.org/display/book/9781616351564/ch002.xml). The BIS nonfinancial-credit population separates government, nonfinancial corporations and households; it is not a measure of every financial-sector obligation. [BIS total-credit methodology](https://data.bis.org/topics/TOTAL_CREDIT).

### 32.6 World-Level Calculations

World measures reuse compatible components only after geography, periods, currency and institutional boundaries align. Preserve a gross network view as well as any consolidated world account.

| ID / name | Purpose | Definition / formula | World-level rule |
|:---|:---|:---|:---|
| W01 World nominal GDP | Measure world production scale | Sum non-overlapping country/territory nominal GDP on the declared conversion basis | Do not also add regional aggregates; publish missing-country coverage |
| W02 World real growth | Measure compatible volume change | Apply an explicit international weighting/index methodology | Do not sum chain-linked real levels or average national growth without declared weights |
| W03 World population, employment and jobs | Describe global scale and labor use | Separate compatible country totals with migration/residence and coverage rules | Persons, jobs, FTE and hours remain distinct measures |
| W04 World GDP per capita / productivity | Scale world production by population/labor | Compatible world GDP / world population or hours | Ratio of matching totals; currency/PPP and labor coverage must match |
| W05 Global gross debt by borrower sector | Describe financing obligations | Sum compatible borrower liabilities once under the declared gross perimeter | Do not add lender assets to borrower debt; consolidating matched claims is a different view and does not erase gross exposure |
| W06 World trade flows and discrepancy | Measure international exchange and reporting asymmetry | World exports, world imports, and exports − imports, each separately named | A reconciled world has no external planetary trade balance; keep reporting discrepancies and gross cross-border flows visible |
| W07 World listed equity value / GDP | Compare selected global listed value with compatible production | Unique eligible issuer/share-class capitalization / compatible world nominal GDP × 100 | Coverage-matched or full-world denominator must be named; not an average of country Buffett ratios |
| W08 Global saving, capital formation and net lending | Reconcile resource use and financing | Section 19 world identities and residuals | Retain unmatched observations; do not manufacture balance by deleting discrepancies |
| W09 Global needs coverage | Measure population access across countries | Eligible people meeting the same stated service criterion / covered eligible population | Definitions must be comparable; report populations missing evidence |

### 32.7 Buffett Indicator: Two Explicit Variants

Use the correct name **Buffett indicator**, commonly used for a stock-market-capitalization-to-GDP comparison. The platform must specify the variant rather than assume one universal numerator or valuation threshold.

**Published annual comparator:** the World Bank's `CM.MKT.LCAP.GD.ZS` reports end-year listed domestic-company capitalization as a percentage of annual GDP. Its metadata identify the World Federation of Exchanges source and specific inclusions/exclusions, including treatment of share classes, exclusively listed foreign companies and investment vehicles. Store this as a published fact with that methodology. [World Bank definition](https://databank.worldbank.org/metadataglossary/world-development-indicators/series/CM.MKT.LCAP.GD.ZS).

**Platform daily variant:** calculate eligible capitalization at the selected close divided by the latest available trailing-four-quarter nominal GDP, multiplied by 100. Record both the daily numerator date and denominator period/vintage; the GDP value does not become daily evidence because the ratio updates daily. If the GDP inputs are seasonally adjusted annual rates, first transform them under a declared flow convention; four annual-rate quarter values cannot simply be summed as annual GDP.

This daily variant is an authored measure, not automatically identical to the World Bank series. Large foreign earnings exposure, unlisted activity, listing coverage, financing structure and discount rates can affect interpretation. Any `Low`, `Typical` or `High` category must specify a country/history/peer calibration and remain an interpretation, not a universal cutoff such as “above 100% means overvalued.” The ratio does not value all national assets or predict the timing of a correction.

## 33. Calculation Execution, Aggregation, and Validation

### 33.1 Shared Calculation Engine

`MarketCalculationDefinition` is the application-facing name for a calculation definition bound to an economic or securities-market node. It uses the shared `CalculationDefinition` contract from Section 31; there is no separate formula engine for company, sector and country screens.

The execution sequence is **resolve node measure set → freeze definitions and evidence → validate units, scope and availability → construct dependency graph → compute required inputs and outputs → reconcile → persist immutable results → render with explanations**. Calculations evaluate at the level where their meaning applies; dependencies may originate at any permitted level.

Use explicit operations such as `sum_disjoint`, `ratio_of_totals`, `weighted_mean`, `last_valid_stock`, `period_flow_sum`, `distinct_population_count`, `currency_convert`, `apply_corporate_action`, and `classify_by_rule`. Each operation has unit, time, scope and missing-data checks. Approved formulas reference defined inputs rather than arbitrary dashboard queries. Specialized economic simulations can supply outputs through the same contract while retaining their own solver, parameters and evaluation status.

Ordinary formula dependencies form an acyclic graph. Reject accidental circular references. If an economic model needs a feedback loop, encapsulate it as a declared iterative calculation with time step, initialization, convergence criterion, iteration limit and `NotConverged` behavior. Do not let spreadsheet-style circularity silently determine economic results.

### 33.2 Aggregation Contract by Measure Type

| Type | Across entities / hierarchy | Across time | Example |
|:---|:---|:---|:---|
| Additive flow | Sum disjoint compatible transactions or populations under the accounting boundary | Sum non-overlapping compatible intervals | Expenditure, hours, trade quantity, period revenue |
| Stock | Sum compatible positions at the same date, with declared consolidation | Select a dated stock or define a time-weighted average; do not sum successive balances | Debt, cash, inventory, market capitalization |
| Price | No generic sum; define a unit value, representative price or index | Select endpoint or a defined weighted/time average | Stock price, commodity unit price |
| Ratio / rate / multiple | Recalculate from matching components, unless explicitly defining a distribution statistic | Recalculate from aligned totals or use a separately defined time average | P/E, P/S, margin, debt/GDP, unemployment |
| Index / real chained series | Follow the specified index/volume methodology | Follow chaining and rebasing rules | Market index, real output, inflation index |
| Unique-person count | Deduplicate the defined population; available aggregate sources may not permit this | Use reference-date or period-average definition | Employed persons, people with service access |
| Job / position count | Sum only disjoint jobs/positions with matching reference definitions | Do not add monthly job stocks as annual jobs | Payroll employment |
| Category | Report counts, shares or recalculate category at parent level | Show transitions under a stable rule | Relative valuation or ANT state |
| Interval / uncertain value | Use valid bound propagation and preserve dependence | Follow the observation/flow rule and uncertainty model | Official transaction value ranges |

Aggregation across currencies requires an explicit conversion convention; aggregation across physical products requires compatible units or a meaningful index. Do not average exchange rates, prices, P/Es or growth rates merely because the UI can display them together. A peer median P/E is a valid distribution statistic but is not the aggregate sector earnings multiple.

Every calculation binds numerator and denominator to a common eligible population unless it deliberately measures different scopes and explains why, as with listed capitalization versus total GDP. Coverage records count-based and value-based completeness separately. Missing observations are not zeros. A partial aggregate is labeled partial and records excluded/unmapped amounts where knowable; it cannot claim a full-economy total.

### 33.3 Alignment and Reconciliation

Use a `CalculationContext` containing the node, entity/security universe, GICS/NAICS release, resident geography, consolidation perimeter, period/window, as-of cutoff, currency/price convention, scenario, and source-selection policy. Resolve context before loading inputs.

Stock/flow ratios such as debt/GDP and market-cap/GDP are permitted when the definition explicitly specifies stock date and annual flow denominator. Financial statement values can remain usable between releases under a bounded carry-forward rule, with their age displayed; carrying a value forward does not create a fresh observation. Forward earnings use a separate forecast producer and forecast horizon.

Published facts and reconstructed calculations are reconciled rather than blended by default. Store `PublishedGDP`, `CalculatedGDPByExpenditure`, and their signed difference under separate producers. If two sources disagree, a definition may select a preferred source under a declared policy or report a range/disagreement; it cannot average them without a documented estimation method.

A higher-level total can be used to estimate missing lower-level detail only through an explicit allocation model. Such values are `AllocatedEstimate`, with weights, residuals and model version. Do not feed those allocated values back into a bottom-up total and call the resulting agreement an independent validation. Mark circular evidence and shared source lineage.

### 33.4 Worked Example Through All Five Levels

All figures here are synthetic, in one common monetary unit. Companies have one common share class, no dilution, constant share counts, compatible annual earnings/revenue periods, and fully observed eligible values. The financial universe is distinct from the country's production-account perimeter.

| Company | Sector | Price | Shares | Capitalization | Common earnings | Revenue | P/E | P/S |
|:---|:---|---:|---:|---:|---:|---:|---:|---:|
| Alpha | Information Technology | 10 | 100 | 1,000 | 100 | 500 | 10× | 2× |
| Beta | Information Technology | 20 | 100 | 2,000 | 50 | 1,000 | 40× | 2× |
| Gamma | Industrials | 10 | 100 | 1,000 | 50 | 1,000 | 20× | 1× |

At the **company** level, Alpha's EPS is 100 / 100 = 1, so its P/E is 10 / 1 = 10×. Its capitalization is 10 × 100 = 1,000 and P/S is 1,000 / 500 = 2×. These per-share and entity earnings multiples agree under the simplifying assumptions; this is not guaranteed under other share/dilution conventions.

At the **sector** level, Technology capitalization is 3,000, common earnings 150 and revenue 1,500. Its aggregate earnings multiple is 3,000 / 150 = **20×**. Averaging company P/Es would give (10 + 40) / 2 = **25×**, a different statistic. Sector P/S is 3,000 / 1,500 = **2×**.

At the **market** level, the three-company universe has capitalization 4,000, common earnings 200 and revenue 2,500. Its earnings multiple is **20×** and P/S is **1.6×**. Technology represents 75% of this market's capitalization and 60% of its revenue; these shares answer different questions and are not economic GDP shares.

At the **country** level, assume this is the entire eligible listed-equity numerator of Home Economy. Independently supplied compatible national-account inputs are C = 1,200, private I = 400, G = 500, X = 300 and M = 400. GDP is **2,000**. Government gross debt of 1,400 gives **70% debt/GDP**; the defined listed capitalization of 4,000 gives **200% capitalization/GDP**. Trade balance is **−100** and trade/GDP is **35%**. Listed-company revenue of 2,500 is not used as GDP.

At the **world** level, add Foreign Economy with GDP 3,000, eligible listed capitalization 3,000 and comparable government gross debt 600. For this fully covered two-country example, world GDP is **5,000**, listed capitalization **7,000**, and the defined aggregate gross government debt **2,000**. Capitalization/GDP is **140%** and debt/GDP is **40%**. The arithmetic mean of the two country capitalization/GDP ratios would be 150%, which is not the ratio of totals. The world debt figure is the sum of these defined national gross measures, not a fully netted financial balance sheet.

For labor, suppose Home has 80 jobs, 75 employed people and 5 unemployed people; Foreign has 120 jobs, 110 employed people and 10 unemployed people, under compatible residence and labor-force definitions. World jobs total **200**, employed people **185**, labor force **200**, and unemployment is **15 / 200 = 7.5%**. Adding jobs to unemployed people would use the wrong denominator.

If the four latest quarterly GDP figures are **annualized rates** of 1,600, 2,000, 2,400 and 2,000, the corresponding four-quarter nominal flow is **2,000**, obtained by summing each rate divided by four under this declared convention. Summing the rates directly would incorrectly produce 8,000. The equivalent nonannualized quarterly flows of 400, 500, 600 and 500 do sum to 2,000.

### 33.5 Definition Examples Ready for Implementation Review

The following are illustrative definition payloads. Shared template fields remain resolved in the released record; source adapter names are placeholders, not connected feeds.

```yaml
fact_definition:
  definition_id: fact.official_close
  version: 1.0.0
  measure_id: security.official_close
  name: Official closing price
  purpose: Provide a reproducible session-end valuation input
  definition: Publisher-designated official close for one listing and session
  value_type: decimal
  unit: listing_currency_per_share
  grain: listing_session
  producer_kind: sourced_observation
  source_binding: approved_close_feed_and_field
  session: regular
  adjustment_basis: unadjusted
  evidence_policy: public_as_of
  revisions: latest_eligible_version_at_cutoff
  aggregation_entities: prohibited
  aggregation_time: explicit_endpoint_selection
  missing: Unavailable
  validation: require_listing_currency_session_source_and_public_time

calculation_definition:
  definition_id: calculation.trailing_diluted_pe
  version: 1.0.0
  measure_id: security.trailing_diluted_pe
  name: Trailing diluted price-to-earnings ratio
  purpose: Compare a share price with compatible trailing diluted earnings
  definition: Price divided by diluted EPS for a defined trailing annual window
  value_type: decimal
  unit: multiple
  grain: security_cutoff
  producer_kind: calculation
  inputs:
    price: fact.official_close@1.0.0
    eps: approved_ttm_diluted_eps_definition_release
  formula: price / eps
  eligibility: compatible_share_class_currency_and_adjustment_basis
  denominator_rule: eps_must_be_positive
  invalid_denominator: NotMeaningful
  missing_dependency: InsufficientEvidence
  parent_aggregation: use_separate_aggregate_equity_earnings_definition
  evidence_policy: public_as_of
  rounding: presentation_only
```

Published definitions also resolve the source-specific field names, fiscal-window rule, share-class/adjustment transformations, quality limits and dependency releases. A user may create or edit a definition through the application, inspect sample results and validation failures, then release an immutable version. A name change does not change identity; a changed formula, boundary or threshold creates a new release.

### 33.6 Recalculation, Storage and Presentation

Extend the archive's schema with `MeasureDefinition`, `FactDefinition`, `CalculationDefinition`, `MeasureSetDefinition`, `NodeMeasureBinding`, `DefinitionDependency`, `CalculationContext`, and `MeasureValue`. Existing typed fact tables can remain optimized for their data; they reference the registry rather than require every value to be stored in one untyped table.

Cache keys include definition/method release, parameters, universe/classification release, input snapshot, cutoff, scenario and currency/time conventions. Two identically named P/Es with different EPS or universe definitions cannot share a cache entry. Store decimal precision for monetary arithmetic where appropriate; rounding is for presentation and must not silently change downstream totals.

Recalculate only affected current views when new prices, filings, revised GDP, corporate actions or classification changes arrive. Traverse dependency lineage to find the affected measures and parents. Historical published runs remain pinned to their prior snapshots; a revised historical reconstruction receives a new run. Scheduled calculation cadence follows the source and target: intraday price-based measures, EOD valuation, filing-triggered fundamentals, release-triggered economic measures and periodic archival snapshots.

A result card shows value/category, unit, reference period, cutoff, input ages, coverage, producer and definition version. Its explanation gives formula, named inputs, scope decisions and failure/qualification reasons. Users can compare **reported versus calculated**, **current versus historical**, and **original versus revised** values. Exported reports include these same semantics so the meaning survives outside the application.

### 33.7 Acceptance Criteria

Add this measure-system track to Sections 24 and 30:

1. Register the shared definition contract and at least one fact and calculation at each of the five hierarchy levels.
2. Reproduce the worked company, sector, market, country and world examples using stored input references and definition releases.
3. Demonstrate the distinction between per-share P/E, aggregate equity earnings multiple, peer median P/E and valuation category.
4. Reject mismatched currency, annual/quarterly time basis, share class, overlapping populations and incompatible statistical units before producing a misleading total.
5. Distinguish nonpositive-EPS `NotMeaningful`, missing-input `InsufficientEvidence`, inapplicable measure `NotApplicable`, and valid negative margin/net debt; never replace these cases indiscriminately with zero.
6. Compare published session volume with calculated eligible-trade volume, and published GDP with an expenditure reconciliation; preserve discrepancies and producer identity.
7. Confirm that a revised definition or source value creates a new result version without overwriting the original historical report.
8. Confirm that a parent result is derived from a complete declared population or labeled partial; top-down allocated estimates cannot masquerade as independent bottom-up evidence.
9. Verify that classification outputs expose their rule, peer sample and threshold version, and that changing an observation never silently changes a released definition.
10. Restore a saved calculation chain from the historical archive and reproduce its values, statuses and explanation at the original cutoff.

These are implementation definitions and synthetic demonstrations. The revision does not claim that live company valuations or current country/world measures have been calculated.

## 34. Linked Reference Register

These sources ground the referenced ideas and specific factual distinctions. The architecture's sector mappings, ANT states, indicators, and implementation rules are proposed design choices, not claims made by all cited authors. Links to source material do not imply empirical endorsement of ANT.

### Economic Cycles, Institutions, and Psychology

- [John Bagot Glubb — The Fate of Empires and Search for Survival](https://people.uncw.edu/kozloffm/glubb.pdf).
- [Ray Dalio — The Changing World Order: charts and tables](https://www.economicprinciples.org/DalioChangingWorldOrderCharts.pdf).
- [Ray Dalio — How the Economic Machine Works](https://www.economicprinciples.org/how-the-economic-machine-works).
- [Samuel Benner — Benner's Prophecies of Future Ups and Downs in Prices, Library of Congress](https://www.loc.gov/resource/gdcmassbookdig.bennersprophecie01benn/?st=gallery).
- [Robert Brenner — The World Economy at the Turn of the Millennium: Toward Boom or Crisis?](https://www.tandfonline.com/doi/abs/10.1080/09692290010013828).
- [N. D. Kondratieff — The Long Waves in Economic Life](https://dl.icdst.org/pdfs/files3/69723f24bbd925871f6abd315185823a.pdf).
- [Drehmann, Borio, and Tsatsaronis — Characterising the Financial Cycle, BIS](https://www.bis.org/publications/working-paper-380-characterising-financial-cycle-dont-lose-sight-medium-term).
- [Resilience Alliance — Adaptive Cycle](https://resalliance.org/adaptive-cycle).
- [NBER — Business Cycle Dating](https://www.nber.org/research/business-cycle-dating).
- [NBER — Business Cycle Dating Procedure: Frequently Asked Questions](https://www.nber.org/research/business-cycle-dating/business-cycle-dating-procedure-frequently-asked-questions).
- [Robert Shiller — Narrative Economics](https://www.nber.org/papers/w23075).
- [University of Michigan — Surveys of Consumers Technical Documentation](https://data.sca.isr.umich.edu/technical-docs.php).
- [OpenStax — Elasticity and Pricing](https://openstax.org/books/principles-economics-2e/pages/5-3-elasticity-and-pricing).

### Needs, Health, and Service Continuity

- [MedlinePlus — Cerebral Hypoxia](https://medlineplus.gov/ency/article/001435.htm).
- [CDC — Heat-Related Illnesses](https://www.cdc.gov/niosh/heat-stress/about/illnesses.html).
- [CDC — Preventing Hypothermia](https://www.cdc.gov/winter-weather/prevention/index.html).
- [American Red Cross — Life-Threatening External Bleeding](https://www.redcross.org/take-a-class/resources/learn-first-aid/bleeding-life-threatening-external).
- [MedlinePlus — Dehydration](https://medlineplus.gov/ency/article/000982.htm).
- [NHLBI — How Sleep Deprivation and Deficiency Affect Health](https://www.nhlbi.nih.gov/health/sleep-deprivation/health-effects).
- [WHO — Malnutrition](https://www.who.int/news-room/fact-sheets/detail/malnutrition).
- [WHO — Drinking-Water](https://www.who.int/news-room/fact-sheets/detail/drinking-water).

### Sectors and International Relationships

- [UN Statistics Division — International Classifications](https://unstats.un.org/unsd/classifications/unsdclassifications).
- [WTO — Regional Trade Agreements Dataset](https://data.wto.org/dataset/ext_rta).
- [WTO — Regional Trade Agreements Database User Guide](https://rtais.wto.org/UserGuide/User%20Guide_Eng.pdf).
- [WTO — Rules of Origin](https://www.wto.org/english/tratop_e/roi_e/roi_e.htm).
- [OECD — Input-Output Tables](https://www.oecd.org/en/data/datasets/input-output-tables.html).
- [OECD — Trade in Value Added](https://www.oecd.org/en/topics/sub-issues/trade-in-value-added.html).

### Country Resources, Strategic Dependence, and Geopolitical Continuity

- [World Bank — The Changing Wealth of Nations](https://www.worldbank.org/en/publication/the-changing-wealth-of-nations).
- [USGS — Mineral Commodity Summaries and resource/reserve classifications](https://www.usgs.gov/centers/national-minerals-information-center/mineral-commodity-summaries).
- [FAO — AQUASTAT Country Profiles](https://www.fao.org/aquastat/en/countries-and-basins/country-profiles/index.html).
- [IEA — Global Critical Minerals Outlook, executive summary](https://www.iea.org/reports/global-critical-minerals-outlook-2026/executive-summary).
- [Uppsala Conflict Data Program — Datasets and Codebooks](https://ucdp.uu.se/downloads/).
- [ICRC — Urban Services during Protracted Armed Conflict](https://www.icrc.org/en/document/urban-services-protracted-conflict-report).
- [IMF — Geoeconomic Fragmentation and Commodity Markets](https://www.imf.org/en/publications/wp/issues/2023/09/28/geoeconomic-fragmentation-and-commodity-markets-539614).
- [UNDRR — Global Assessment Report: Our World at Risk](https://www.undrr.org/gar/gar2022-our-world-risk-gar).
- [ICRC — Humanitarian Impacts and Risks of Use of Nuclear Weapons](https://www.icrc.org/en/document/humanitarian-impacts-and-risks-use-nuclear-weapons).

### Classification, Statistics, and Integrated Accounting

- [MSCI — GICS framework and methodology](https://www.msci.com/indexes/index-resources/gics).
- [MSCI — GICS sector definitions](https://www.msci.com/www/product-documentation/gics-sector-definitions/0164092548).
- [US Census — NAICS manual](https://www.census.gov/naics/reference_files_tools/2022_NAICS_Manual.pdf).
- [US Census — Trade concordances](https://www.census.gov/foreign-trade/data/dataproducts/concordance).
- [BLS — Industry and occupational data](https://www.bls.gov/emp/data/occupational-data.htm).
- [UNSD — Economic classifications and correspondence resources](https://unstats.un.org/unsd/classifications/Econ).
- [UN — System of National Accounts and implementation resources](https://unstats.un.org/unsd/nationalaccount/sna2025.asp).
- [IMF — Balance of payments and international investment position framework](https://www.imf.org/en/data/statistics/bpm).
- [SEC — Financial statement guide](https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide).
- [IFRS Foundation — IAS 7 Statement of Cash Flows](https://www.ifrs.org/issued-standards/list-of-standards/ias-7-statement-of-cash-flows/).
- [OECD — Net lending and borrowing methodology](https://www.oecd.org/en/data/indicators/net-lendingborrowing-by-sector.html).
- [IMF — Government finance analytical framework and cash reporting](https://www.elibrary.imf.org/display/book/9781498343763/ch004.xml).
- [Federal Reserve — Integrated accounts table descriptions](https://www.federalreserve.gov/releases/z1/current/z1_tables_description.pdf).

The International Economic Statistics Reference Catalog supplies direct links for each statistical dataset family; these are part of the document's references. The crosswalk is an authored reference approximation, and the numerical business/country examples are constructed illustrations rather than observations.

<!--
HIDDEN DOCUMENT AND MODEL VERSIONING INFORMATION

This section is intentionally hidden in rendered Markdown and remains readable in the raw file. HTML comments are presentation hiding, not access control.

Document ID: WMEA-ARCH
Document version: 3.5.0
Version date: 2026-09-12
Status: Proposed architecture; conceptual pattern review completed; ANT is not empirically validated.
Supersedes: 3.4.0, dated 2026-09-12
Canonical release filename: World_Market_Economics_Architecture_v3.5.0_2026-09-12.md
Source review date: 2026-09-12

Current release changes:
- Added shared factual/calculation definition contracts with names, purposes, meanings and immutable values/producers.
- Added bound measure sets beneath every hierarchy level and reusable company/sector/market/country/world packages.
- Added factual inputs and calculation catalogs covering valuation, price/volume, output, debt, labor, trade and world accounts.
- Defined relative and model-implied valuation categories as versioned calculations with explicit assumptions.
- Defined annual published and daily platform Buffett-indicator variants with denominator/vintage rules.
- Added typed aggregation, dependency execution, recalculation, storage and historical replay contracts.
- Added worked five-level synthetic examples and arithmetic/semantic acceptance criteria.
- Integrated the measure system into the existing entity, model, platform and invariant sections; preserved prior content and references.
- Reviewed supporting new methodology sources; no live economic or investment valuation run was performed.

Previous release changes (3.4.0):
- Added leading/current/trailing economic and market indicator definitions with separate disclosure-delay fields.
- Added an eleven-sector GICS monitoring matrix and linked sector ETF reference symbols.
- Added official insider, beneficial-ownership, institutional, government-official, issuer and market-data source catalogs.
- Added 55 institutional role classes, named examples, population registries and attribution contracts.
- Added ticker/sector activity screens, calculation definitions and synthetic examples.
- Added immutable historical capture, dated identities/classifications, schema, cadence, retention, recovery and acceptance requirements.
- Reviewed new official source/form links and regulatory availability; retained prior sources without claiming a full re-audit of all earlier economic content.
- Preserved the prior document/model contracts and added a complementary market-data implementation track. No live feeds or recurring jobs were activated.

Previous release changes (3.3.0):
- Added a reading guide and a bounded first implementation objective.
- Distinguished navigation membership from disjoint aggregation, with a worked overlap example.
- Added minimum executable data contracts and per-output reconciliation/evidence gates.
- Replaced the implementation sequence with dependencies covering classification, accounting, and reproducibility.
- Added a first-demonstration definition of done and concrete failure cases.
- Preserved prior economic content, reference links, and hidden model/versioning requirements; existing source claims were not reverified in this implementation-focused revision.

Previous release changes (3.2.0):
- Added an indicative reference bridge covering all 11 GICS sectors with US NAICS anchors, limits, and residual handling.
- Added distinct company, establishment, occupation, product, services-trade, and institutional classification contracts.
- Added a linked international statistics catalog, observation metadata, and prioritized statistical improvements.
- Added integrated statement templates from business through sector, market, country and world, including reconciled illustrative business and country examples.
- Distinguished GDP, income, saving, financing, cash, and net worth; added consolidation, valuation, and global discrepancy rules.
- Preserved all prior needs, ANT, resources, strategic-value, geopolitical, public-opinion, and hidden versioning requirements.

Previous release changes (3.1.0):
- Added country resource and capability contracts, supply-stage accounts, and physical balances.
- Distinguished ownership, control, deliverability, domestic criticality, external dependence, and adaptation value.
- Added regional conflict, war, cascading disruption, national continuity, and global-catastrophe scenario requirements.
- Interpreted existential exposure to include explicitly distinguished national/system continuity and global existential scope, without asserting equivalence.
- Integrated resource and geopolitical assessments into ANT, execution, data objects, platform services, validation, and country-model acceptance criteria.
- Preserved the prior needs, authors, cycle frameworks, trade relationships, psychology, references, and hidden named-model requirements.

Previous release changes (3.0.0):
- Moved document metadata, changelog, version policies, and named/date-versioned model requirements into this final hidden section.
- Integrated all 18 supplied needs with economic sectors, service dependencies, access, and continuity measures.
- Separated physiological urgency from market elasticity; replaced generic death countdowns with context-dependent risk descriptions.
- Added ANT as an explicitly proposed variable-duration synthesis, retaining creation, growth, stagnation, death, reset, and adjustment.
- Added maturity/stability and contraction/distress; allowed recovery without death and unsuccessful resets.
- Linked native cycle families, political relationships, trade agreements, and cohort-specific psychology to ANT.
- Added an integrated water-service/trade scenario, validation criteria, and a visible linked reference register.

### Document Versioning Policy

Released document versions are immutable. Use `MAJOR.MINOR.PATCH` plus an ISO date (`YYYY-MM-DD`). Increment the major number for incompatible architectural or contract changes, the minor number for compatible capabilities, and the patch number for clarifications or corrections. The version distinguishes multiple releases on the same date. Drafts use a suffix such as `2.1.0-draft.1`.

Every release records its predecessor, change summary, date, and review status. A convenient unversioned copy may point to the current release; it is not the historical record. Document versions are independent of economic model, software, schema, dataset, and scenario versions.

### Change History

| Version | Date | Changes |
|:---|:---|:---|
| 1 | 2026-09-12 | Initial hierarchy, shared dimensions, modeling contract, data provenance, and application structure |
| 2.0.0 | 2026-09-12 | Established standalone scope; introduced document and named model release management; expanded historical frameworks, cycle interaction, world order, debt, real estate, psychology, public opinion, validation, and implementation requirements |


### Additional History Entry

| Version | Date | Changes |
|:---|:---|:---|
| 3.0.0 | 2026-09-12 | Needs-sector architecture, ANT transition contract, international relationships, expanded references, and hidden end-of-document versioning |
| 3.1.0 | 2026-09-12 | Country resources and strategic value, geopolitical events, conflict/war transmission, continuity and existential scope, country-model acceptance criteria |
| 3.2.0 | 2026-09-12 | GICS–NAICS and job/trade classification bridges, international statistics, measurement improvements, business-to-world integrated statements |
| 3.3.0 | 2026-09-12 | Reading guide, aggregation boundaries, executable contracts, evidence gates, and implementation acceptance criteria |
| 3.4.0 | 2026-09-12 | GICS market indicators, disclosure forms, institutional entities, ticker activity, and historical market archive architecture |
| 3.5.0 | 2026-09-12 | Shared factual/calculated measure definitions, all-level catalogs, Buffett variants, typed aggregation, and worked hierarchy examples |

### ANT and Needs Model Versioning Requirements

Named economic models continue to support the full creation, branching, date-versioning, and immutable release behavior below. Moving this specification into a comment does not remove those application requirements.

In addition to ordinary model dependencies, pin:
- Needs taxonomy, cohort definitions, minimum-service requirements, and needs-sector concordances.
- ANT state definitions, native-framework mappings, transition rules, fitted parameters, and duration assumptions.
- Trade-agreement documents, amendments, tariff schedules, classification editions, effective dates, and eligibility logic.
- Public-opinion datasets, survey methodologies, text classifiers, feature definitions, and aggregation weights.
- Scenario interventions, evidence vintages, runtime dependencies, and random seeds where applicable.

Changes to these definitions or executable rules create a new model release. Newly observed facts create new evidence snapshots. Scenario assumption changes create new scenario revisions. Archived runs retain all exact dependencies.

A migration must record the before/after assumptions and preserve the prior run. Released models must not resolve dependencies using an unpinned latest reference. Automated recalibration produces a candidate release rather than overwriting a historical model.

### Named and Dated ANT Example

Display name: Water Continuity and Trade Adjustment | v1.0.0 | 2026-09-12
Model ID: ant-water-trade-continuity
Release ID: ant-water-trade-continuity-1.0.0-2026-09-12
Purpose: scenario-based
Status: proposed; illustrative only, not executed
ANT ruleset: ant-transition-1.0.0
Needs taxonomy: needs-18-1.0.0
Scenario: Border-delay adjustment, revision 1
Scope: selected country, local water market, treatment sector, providers, and exposed cohorts
Evidence snapshot: required before execution
Information cutoff: required before execution

All version numbers here are illustrative implementation identifiers except the document's own release metadata. Dates identify releases and evidence availability, not economic-cycle duration.

### Preservation and Reproducibility

Keep model IDs independent of names. A fork creates a new identity with parent lineage; an amendment creates a new immutable release. Distinguish source publication date, observation period, ingestion date, model release date, forecast origin, and run timestamp.

Document releases are immutable. The unversioned filename is only the current convenience copy. Prior dated releases remain unchanged.

BEGIN PRESERVED NAMED MODEL CONTRACT
## 4. Named and Date-Versioned Economic Models

### 4.1 Distinct Identities

| Object | Purpose |
|:---|:---|
| Model family | A reusable approach, such as a property-credit cycle or manufacturing overcapacity model |
| Named model | A user-created economic model with a permanent ID, name, scope, objective, and owner |
| Model release | An immutable specification of equations or rules, parameters, transformations, dependencies, and applicability |
| Evidence snapshot | Immutable observations and source vintages available under a defined information cutoff |
| Scenario revision | Named assumptions or interventions relative to a baseline |
| Model run | Execution linking one exact model release, evidence snapshot, scenario revision, and runtime |
| Report | A versioned projection of an identified run |

Users may create models from templates, compose model families, clone a release, branch alternatives, compare releases, and retire models. A name change preserves the permanent model ID. A fork receives a new ID and records its parent release.

### 4.2 Required Release Metadata

Each release stores:

- `ModelId`, `ModelName`, `ReleaseId`, `ReleaseVersion`, and `ReleaseDate`.
- `CreatedAtUtc`, `ReleasedAtUtc`, `Author`, `ReviewStatus`, and `ChangeReason`.
- Purpose: descriptive, accounting, forecasting, causal, scenario-based, or historical interpretation.
- Geographic, market, sector, and business scope; prediction targets and time horizon.
- Model family IDs, theory references, and a versioned explanation of how each theory was translated into rules.
- Input/output schema versions, parameter-set version, feature definitions, and classification version.
- Pinned dependency release IDs, implementation hash, and manifest hash.
- Calibration window, evaluation windows, applicability limits, and evaluation report IDs.
- Parent or superseded release, migration requirements, and expected result changes.

Display format: **Model Name | vMAJOR.MINOR.PATCH | YYYY-MM-DD**. A date is not a unique release identifier. Released models never depend on an unresolved `latest` reference.

Any change to equations, rules, fitted parameters, features, or executable dependencies requires a new model release. New evidence with unchanged logic requires a new snapshot and run. New scenario assumptions require a new scenario revision. Major/minor/patch classification follows compatibility, and numerical changes are documented even in patch releases.

### 4.3 Example Model and Run

The following illustrates metadata, not an actual executed model:

```yaml
model:
  model_id: wem-us-housing-credit
  name: United States Housing and Credit Conditions
  release_id: wem-us-housing-credit-1.0.0-2026-09-12
  release_version: 1.0.0
  release_date: 2026-09-12
  review_status: proposed
  purpose: scenario-based
  scope:
    country: USA
    market: real-estate
    sectors: [residential-development, residential-leasing]
  families:
    - local-property-credit
    - debt-service-stress
    - household-expectations
run_specification:
  model_release_id: wem-us-housing-credit-1.0.0-2026-09-12
  evidence_snapshot_id: evidence-us-housing-2026-09-11-r1
  information_cutoff_utc: 2026-09-11T23:59:59Z
  scenario_id: refinancing-pressure
  scenario_revision: 1
  forecast_origin: 2026-09-12
  horizon_months: 36
  random_seed: 1042
```

Creation time, release date, economic reference period, information cutoff, forecast origin, and horizon are different fields. None substitutes for another.

### 4.4 Lifecycle

**Create named model → Select scope and model families → Define mechanisms and evidence → Calibrate → Evaluate → Review → Freeze release → Select snapshot and scenario → Run → Compare and report → Revise or retire**

Unreviewed experiments remain runnable with their status displayed. Release status does not imply forecasting reliability; validation records state what was tested. Automated recalibration creates a new candidate release and does not overwrite a released model.


END PRESERVED NAMED MODEL CONTRACT

Model governance: every release retains author, change reason, affected scopes, source references, expected numerical changes, evaluation evidence, reviewer status, migration impact, and predecessor. A released model is not necessarily validated; its evaluation status is explicit. Historical disagreement and superseded interpretations remain accessible.

### Country Resource and Geopolitical Model Versioning

Pin resource/reserve classification editions, product forms and grades, estimates and observation dates, conversion coefficients, ownership/control evidence, agreement provisions, event datasets and codebooks, reporting vintages, scenario branches, strategic-value weights, continuity thresholds, and recovery assumptions.

Changes to economic mechanisms, classifications, state thresholds, or fitted parameters require a new model release. Updated observations or event reports require new evidence snapshots. Scenario changes require new scenario revisions. Conflicting claims and uncertainty retain source lineage.

Country model definitions share contracts but keep country-specific calibration, coverage, and applicability. No historical run silently acquires later territorial, resource, or conflict assumptions.

Example named model: Country Resource Security and Essential-System Continuity | v1.0.0 | 2026-09-12. This is a proposed template, not an executed country assessment.

### Classification and Accounting Versioning

The indicative NAICS crosswalk uses the United States 2022 NAICS manual. GICS definitions and official company assignments must be pinned to the applicable effective date and permitted source. The table is not an official MSCI/S&P/Census concordance, is not exhaustive, and contains no licensed issuer assignment dataset.

Pin classification editions and national variants; correspondence-table releases; measure-specific allocation weights; classification effective dates; source dataset/series identifiers and vintages; accounting framework and adoption status; asset boundaries; instrument definitions; valuation and consolidation policies; and statistical discrepancy treatments.

The 2025 SNA was adopted as an international standard, and BPM7 was released in pre-edited form in 2025. Published national series may still implement earlier standards; the application must preserve the actual source basis and an explicit bridge rather than overwrite historical definitions. Any use of depletion adjustments must follow that declared basis.

Changes to allocation logic, accounting definitions or executable reconciliation rules require a new model release. New statistical releases require new evidence snapshots. A revised country classification does not silently revise earlier company, job, or trade allocations.

Illustrative future model name: Country Integrated Economic Accounts and ANT Conditions | v1.0.0 | 2026-09-12. No current economic condition or country data were estimated in this document revision.

### Market Intelligence and Archive Versioning

Pin indicator targets and timing rules, security/listing histories, GICS taxonomy and assignment vintages, source/form editions, disclosure availability evidence, amount-band definitions, manager/fund relationships, corporate-action factors, trade-condition/correction rules, session calendars, licensed coverage, and retention/redistribution policies.

Distinguish event time, public availability, source acceptance, platform acquisition, valid time and recorded time. Public-as-of reconstruction and platform-as-of replay are separate modes. Newly captured historical evidence does not retroactively become evidence the platform previously possessed.

Raw source captures, normalized parser releases, economic-event deduplication decisions, snapshots and reports have independent immutable identities. A revised interpretation creates a new mapping/model/parser release as applicable; a new public filing or source correction creates new evidence. Preserve prior runs subject to source rights and documented deletion obligations.

The new regulatory/source review covers the links and availability statements in Sections 26–30 as accessed on 2026-09-12. Future compliance dates are not activation guarantees. Rule and source availability must be rechecked before deployment. Market data retention durations are proposed settings, not legal requirements.

Example named model: GICS Sector Activity and Disclosure Monitor | v1.0.0 | 2026-09-12. Status: proposed architecture; illustrative identifiers and figures only; no current market scan or empirical performance test executed.

### Shared Measure Definition Versioning

Measure definitions and producer definitions have stable identities and immutable releases. Node bindings, measure-set templates, parameter sets, aggregation policies, peer universes, category thresholds and dependency releases are pinned in each calculation context.

Changing a formula, accounting or population boundary, denominator convention, classification rule or source-selection logic creates a new definition/producer release as applicable. New reported values create evidence vintages, not silent changes to definitions. Display-name changes preserve identity and are traceable.

Existing indicator, observation and result records reference the shared measure registry as an additive architectural extension. Source observations, published estimates, reconstructed calculations, allocated estimates and model outputs keep their method and evidence type. Released runs never acquire revised definitions or observations implicitly.

Example named model: Hierarchical Economic Measures and Valuation | v1.0.0 | 2026-09-12. Status: proposed specification; the arithmetic illustrations in Section 33 are synthetic, not a current assessment of any real company, sector, country or the world.
-->



##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
