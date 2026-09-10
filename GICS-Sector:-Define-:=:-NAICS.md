# GICS–NAICS Hierarchical Crosswalk

**Version 1.0.0 · Published 2026-09-09 · U.S. NAICS 2022**

**Status:** Research crosswalk, not an official concordance or a company classification service. All 273 GICS nodes are included: 11 sectors, 25 industry groups, 74 industries, and 163 sub-industries. The candidate NAICS activities cover the core relationships identified in this review; they are not a certified exhaustive conversion of every possible business activity.

**How to read “equivalence”:** It means a documented activity correspondence. It does not mean identical membership, an interchangeable code, or a one-to-one match. Many GICS categories map to several NAICS categories, and the same NAICS category can appear in several GICS branches. Do not add the overlapping categories together as if they were disjoint market weights.

## Document control and source editions

| Field | Value |
|---|---|
| Document ID | GICS-USNAICS-HIERARCHY |
| Document version | 1.0.0 |
| Research cutoff | September 9, 2026 |
| GICS source | MSCI methodology as retrieved, displaying **April 2026**; structure table on PDF pages 6–12 |
| GICS URL caveat | The source URL contains `20250220`, but the retrieved cover and body display April 2026. The displayed edition, not the filename, is recorded here. |
| NAICS jurisdiction and edition | **United States, 2022**; not Canadian or Mexican six-digit variants |
| Validation source | BLS QCEW's NAICS 2022 hierarchy table; NAICS code/title and parent relationships |
| Mapping authorship | Analyst-created using published classification sources; not endorsed by MSCI, S&P DJI, Census, or BLS |
| Validation scope | Complete GICS node coverage and structural/code checks; selected difficult definitions checked directly; no issuer sample or independent expert sign-off |
| Change policy | Major: methodology or source-edition change. Minor: mapping additions or substantive refinements within the same editions. Patch: typos, links, or presentation fixes. |

The [GICS methodology](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf), [current GICS resource page](https://www.msci.com/indexes/index-resources/gics), and [S&P GICS overview](https://www.spglobal.com/spdji/en/landing/topic/gics/) establish the hierarchy. The [July 2026 consultation](https://ir.msci.com/news-releases/news-release-details/sp-dow-jones-indices-and-msci-announce-consultation-potential) was a proposal at this cutoff, so proposed changes are not treated as effective classifications. Census lists work on NAICS 2027; this document deliberately remains on the published [NAICS 2022 edition](https://www.census.gov/naics/).

## What GICS and NAICS describe

**GICS (Global Industry Classification Standard)** is maintained by MSCI and S&P Dow Jones Indices for classifying companies in investment analysis. It assigns a company to a principal-business category using revenue, earnings and other considerations. Its code lengths are two, four, six and eight digits. Companies within a GICS category may manufacture, distribute or provide services around the same market need. [GICS methodology, classification principles](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=15)

**NAICS (North American Industry Classification System)** is used for economic statistics and primarily classifies establishments by their production or service activity. A company with a refinery, a retail operation and a headquarters can have establishments in different NAICS industries. Some finance categories classify legal vehicles rather than ordinary operating establishments. NAICS is jointly developed across North America; the six-digit detail here is the U.S. version. [Census introduction](https://www.census.gov/naics/), [Census guide to classification levels](https://www.census.gov/programs-surveys/economic-census/year/2022/guidance/understanding-naics.html)

**The code numbers have no shared meaning.** GICS 45 means Information Technology; NAICS 44–45 means Retail Trade. Neither truncating nor numerically matching a GICS code produces a NAICS equivalent.

## Level alignment used in this document

| GICS level | GICS code length | NAICS target level | NAICS code length | What the mapping means |
|---|---:|---|---:|---|
| Sector | 2 | Sector | 2, including grouped ranges | Broad activity envelope derived from all mapped descendants |
| Industry group | 4 | Subsector | 3 | Union of relevant activity subsectors |
| Industry | 6 | Industry group | 4 | More focused activity groups |
| Sub-industry | 8 | Industry | 5 | Candidate detailed industries; activity filters still apply |
| No additional GICS tier | — | U.S. national industry, optional refinement | 6 | Specific U.S. activities within the five-digit targets |

GICS has **four levels**, while NAICS has **five**. The six-digit refinement is therefore attached to the GICS leaf, not invented as a fifth GICS level. These are alignment choices for this document, not an official rule that the two systems have equal granularity. NAICS sector ranges **31–33, 44–45 and 48–49** are single sector labels, not intermediate hierarchy levels. [Census level definitions](https://www.census.gov/programs-surveys/economic-census/year/2022/guidance/understanding-naics.html), [BLS hierarchy](https://www.bls.gov/cew/classifications/industry/qcew-naics-hierarchy-crosswalk.htm)

## Mapping process and decision rules

1. **Freeze the editions and extract the hierarchy.** Preserve each official GICS code, name and parent. Check the extracted counts against 11/25/74/163. Exclude superseded or proposed branches.
2. **Match activity at the leaf first.** For each GICS sub-industry, identify its central business activity and select candidate U.S. NAICS industries. Use selected six-digit refinements where they help distinguish a product or operation. Broad prefix searches were expanded to valid five-digit candidates, not emitted as invented codes.
3. **Separate the unit of classification.** Distinguish a company from an establishment, a landlord from a tenant/operator, a financial vehicle from a lender, and a holding office from its operating portfolio. Structural proxies are explicitly marked.
4. **Record lost distinctions.** GICS can separate companies by product focus, market, diversification, geography or ownership structure that NAICS does not identify. A longer NAICS code cannot recover a distinction that is absent from NAICS.
5. **Roll up from the selected candidates.** Deduplicate five-digit ancestors for each leaf; then roll up to four digits for a GICS industry, three for an industry group, and the normalized NAICS sector for a GICS sector. Parent sets are the union of mapped descendants, not independently guessed labels.
6. **Validate codes and links.** Check all emitted codes and titles against the BLS NAICS 2022 hierarchy, and validate ancestor containment. BLS also contains QCEW-specific detail; no BLS high-level supersector codes are substituted for NAICS sectors. Candidate definitions for difficult cases were reviewed in Census search results. Each NAICS entry links to its Census 2022 lookup; those links are navigation references, not claims that every definition was individually audited.
7. **Preserve judgment.** Every leaf records a fit flag and the decision or exclusion that matters. No numerical conversion weights, statistical confidence scores, or automatic company assignments are inferred.

### Fit legend

| Flag | Meaning | Interpretation |
|---|---|---|
| **C — Close activity match** | Similar central operating activity | Still not an assertion of identical company/establishment membership |
| **P — Partial / overlapping** | One-to-many, shared code, broader category or business-model mismatch | Apply the stated inclusion/exclusion filter; the candidate set may need expansion |
| **X — Structural proxy only** | No useful direct activity equivalent at company level | Holding/managing office code is not the code for all underlying operations |
| **R — Rolled-up envelope** | Parent-level union of descendant candidates | Includes unrelated NAICS activities at that broad level; not an exact sector equivalence |

The flags are qualitative judgments, not measured confidence. Comma-separated or semicolon-separated candidates are not necessarily activities every company performs. Some are alternatives selected by the actual business model. A single five-digit NAICS target may still be only a partial match, even if a six-digit refinement looks precise. Each leaf reports the activity assessment and a separate five-digit fit; the latter is downgraded to P when a close selected six-digit code leaves other activities in its five-digit parent outside the match.

### Worked hierarchy example: oil and gas drilling

| GICS path | Corresponding NAICS branch | Interpretation |
|---|---|---|
| 10 Energy | 21 Mining, Quarrying, and Oil and Gas Extraction | One branch of the full Energy envelope, which also includes manufacturing, distribution and transport |
| 1010 Energy | 213 Support Activities for Mining | More focused subsector within that branch |
| 101010 Energy Equipment & Services | 2131 Support Activities for Mining | Still contains support beyond oil/gas drilling |
| 10101010 Oil & Gas Drilling | 21311 Support Activities for Mining | Five-digit alignment remains too broad for an exact match |
| Same GICS leaf, national refinement | 213111 Drilling Oil and Gas Wells | Closest specific U.S. drilling activity |

This illustrates why a longer NAICS code can improve a match without making every higher-level pair equivalent. The complete parent envelopes below retain all their children's activity branches. [BLS hierarchy](https://www.bls.gov/cew/classifications/industry/qcew-naics-hierarchy-crosswalk.htm), [Census drilling definition](https://www.census.gov/naics/?input=213111&year=2022&details=213111)

### Examples of decisions that prevent false equivalence

- **Software:** GICS application software, systems software and interactive entertainment can all point to NAICS **51321 / 513210**. NAICS 2022 does not preserve their investment-sector distinction. [Census software definition](https://www.census.gov/naics/?input=513210&year=2022&details=513210)
- **Banks:** Regional and diversified banks share **52211 / 522110**. Geography and business mix must come from company evidence. [Census banking definitions](https://www.census.gov/naics/?input=5221&year=2022&details=5221)
- **Equity REITs:** Office, retail and many other commercial property landlords share **53112 / 531120**. GICS property-type and REIT distinctions need additional attributes. [Census nonresidential lessors](https://www.census.gov/naics/?input=531120&year=2022&details=531120)
- **Mortgage REITs:** **52599 / 525990** covers mortgage investment vehicles; **52229 / 522292** is an alternative for lending establishments, not a substitute for the vehicle. [Census investment vehicles](https://www.census.gov/naics/?input=525990&year=2022&details=525990)
- **Data centers:** Property leasing points to **531120**; infrastructure/hosting operations point to **518210**. The word “data center” alone does not settle the activity. [Census infrastructure definition](https://www.census.gov/naics/?input=518210&year=2022&details=518210)
- **Conglomerates:** Management and holding codes describe offices or entities. They cannot replace the factories, services or financial operations in a diversified portfolio. Those two leaves are marked X.

## Sector navigation

- [10 — Energy](#gics-10)
- [15 — Materials](#gics-15)
- [20 — Industrials](#gics-20)
- [25 — Consumer Discretionary](#gics-25)
- [30 — Consumer Staples](#gics-30)
- [35 — Health Care](#gics-35)
- [40 — Financials](#gics-40)
- [45 — Information Technology](#gics-45)
- [50 — Communication Services](#gics-50)
- [55 — Utilities](#gics-55)
- [60 — Real Estate](#gics-60)

## Broad sector comparison

Every row below is **R — a rolled-up activity envelope**, not an exact match. NAICS sectors repeat because the systems cut the economy differently.

| GICS sector | Candidate NAICS sectors (2-digit level) |
|---|---|
| 10 — Energy | [21 — Mining, Quarrying, and Oil and Gas Extraction](https://www.census.gov/naics/?input=21&year=2022&details=21); [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [48-49 — Transportation and Warehousing](https://www.census.gov/naics/?input=48-49&year=2022&details=48-49) |
| 15 — Materials | [11 — Agriculture, Forestry, Fishing and Hunting](https://www.census.gov/naics/?input=11&year=2022&details=11); [21 — Mining, Quarrying, and Oil and Gas Extraction](https://www.census.gov/naics/?input=21&year=2022&details=21); [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33) |
| 20 — Industrials | [23 — Construction](https://www.census.gov/naics/?input=23&year=2022&details=23); [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [48-49 — Transportation and Warehousing](https://www.census.gov/naics/?input=48-49&year=2022&details=48-49); [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [53 — Real Estate and Rental and Leasing](https://www.census.gov/naics/?input=53&year=2022&details=53); [54 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=54&year=2022&details=54); [55 — Management of Companies and Enterprises](https://www.census.gov/naics/?input=55&year=2022&details=55); [56 — Administrative and Support and Waste Management and Remediation Services](https://www.census.gov/naics/?input=56&year=2022&details=56); [72 — Accommodation and Food Services](https://www.census.gov/naics/?input=72&year=2022&details=72); [81 — Other Services (except Public Administration)](https://www.census.gov/naics/?input=81&year=2022&details=81) |
| 25 — Consumer Discretionary | [23 — Construction](https://www.census.gov/naics/?input=23&year=2022&details=23); [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [44-45 — Retail Trade](https://www.census.gov/naics/?input=44-45&year=2022&details=44-45); [48-49 — Transportation and Warehousing](https://www.census.gov/naics/?input=48-49&year=2022&details=48-49); [61 — Educational Services](https://www.census.gov/naics/?input=61&year=2022&details=61); [71 — Arts, Entertainment, and Recreation](https://www.census.gov/naics/?input=71&year=2022&details=71); [72 — Accommodation and Food Services](https://www.census.gov/naics/?input=72&year=2022&details=72); [81 — Other Services (except Public Administration)](https://www.census.gov/naics/?input=81&year=2022&details=81) |
| 30 — Consumer Staples | [11 — Agriculture, Forestry, Fishing and Hunting](https://www.census.gov/naics/?input=11&year=2022&details=11); [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [44-45 — Retail Trade](https://www.census.gov/naics/?input=44-45&year=2022&details=44-45) |
| 35 — Health Care | [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [52 — Finance and Insurance](https://www.census.gov/naics/?input=52&year=2022&details=52); [54 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=54&year=2022&details=54); [62 — Health Care and Social Assistance](https://www.census.gov/naics/?input=62&year=2022&details=62) |
| 40 — Financials | [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [52 — Finance and Insurance](https://www.census.gov/naics/?input=52&year=2022&details=52); [53 — Real Estate and Rental and Leasing](https://www.census.gov/naics/?input=53&year=2022&details=53); [55 — Management of Companies and Enterprises](https://www.census.gov/naics/?input=55&year=2022&details=55) |
| 45 — Information Technology | [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [54 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=54&year=2022&details=54) |
| 50 — Communication Services | [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [54 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=54&year=2022&details=54); [71 — Arts, Entertainment, and Recreation](https://www.census.gov/naics/?input=71&year=2022&details=71) |
| 55 — Utilities | [22 — Utilities](https://www.census.gov/naics/?input=22&year=2022&details=22) |
| 60 — Real Estate | [11 — Agriculture, Forestry, Fishing and Hunting](https://www.census.gov/naics/?input=11&year=2022&details=11); [23 — Construction](https://www.census.gov/naics/?input=23&year=2022&details=23); [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [53 — Real Estate and Rental and Leasing](https://www.census.gov/naics/?input=53&year=2022&details=53) |

<a id="gics-10"></a>

## 10 — Energy

**GICS level:** Sector, 2 digits. [GICS structure, p. 6](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=6)

**NAICS level:** Sector, 2 digits. **Fit: R.** [21 — Mining, Quarrying, and Oil and Gas Extraction](https://www.census.gov/naics/?input=21&year=2022&details=21); [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [48-49 — Transportation and Warehousing](https://www.census.gov/naics/?input=48-49&year=2022&details=48-49)

**Sector decision:** Oil and gas chains span extraction, manufacturing, wholesale distribution, transport and storage. NAICS 21 alone omits large parts of this GICS sector.

### 1010 — Energy

**GICS level:** Industry group, 4 digits. [GICS structure, p. 6](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=6)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [211 — Oil and Gas Extraction](https://www.census.gov/naics/?input=211&year=2022&details=211); [212 — Mining (except Oil and Gas)](https://www.census.gov/naics/?input=212&year=2022&details=212); [213 — Support Activities for Mining](https://www.census.gov/naics/?input=213&year=2022&details=213); [324 — Petroleum and Coal Products Manufacturing](https://www.census.gov/naics/?input=324&year=2022&details=324); [333 — Machinery Manufacturing](https://www.census.gov/naics/?input=333&year=2022&details=333); [424 — Merchant Wholesalers, Nondurable Goods](https://www.census.gov/naics/?input=424&year=2022&details=424); [486 — Pipeline Transportation](https://www.census.gov/naics/?input=486&year=2022&details=486); [493 — Warehousing and Storage](https://www.census.gov/naics/?input=493&year=2022&details=493)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 101010 — Energy Equipment & Services

**GICS level:** Industry, 6 digits. [GICS structure, p. 6](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=6)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2131 — Support Activities for Mining](https://www.census.gov/naics/?input=2131&year=2022&details=2131); [3331 — Agriculture, Construction, and Mining Machinery Manufacturing](https://www.census.gov/naics/?input=3331&year=2022&details=3331)

##### 10101010 — Oil & Gas Drilling

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [21311 — Support Activities for Mining](https://www.census.gov/naics/?input=21311&year=2022&details=21311)

**Selected U.S. refinements (6 digits):** [213111 — Drilling Oil and Gas Wells](https://www.census.gov/naics/?input=213111&year=2022&details=213111)

**Decision / limits:** Drilling activity is a close match; ownership of reserves is not assumed.

##### 10101020 — Oil & Gas Equipment & Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [21311 — Support Activities for Mining](https://www.census.gov/naics/?input=21311&year=2022&details=21311); [33313 — Mining and Oil and Gas Field Machinery Manufacturing](https://www.census.gov/naics/?input=33313&year=2022&details=33313)

**Selected U.S. refinements (6 digits):** [213112 — Support Activities for Oil and Gas Operations](https://www.census.gov/naics/?input=213112&year=2022&details=213112); [333132 — Oil and Gas Field Machinery and Equipment Manufacturing](https://www.census.gov/naics/?input=333132&year=2022&details=333132)

**Decision / limits:** Combine operating support and equipment manufacture; GICS groups both business models.

#### 101020 — Oil, Gas & Consumable Fuels

**GICS level:** Industry, 6 digits. [GICS structure, p. 6](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=6)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2111 — Oil and Gas Extraction](https://www.census.gov/naics/?input=2111&year=2022&details=2111); [2121 — Coal Mining](https://www.census.gov/naics/?input=2121&year=2022&details=2121); [2122 — Metal Ore Mining](https://www.census.gov/naics/?input=2122&year=2022&details=2122); [3241 — Petroleum and Coal Products Manufacturing](https://www.census.gov/naics/?input=3241&year=2022&details=3241); [4247 — Petroleum and Petroleum Products Merchant Wholesalers](https://www.census.gov/naics/?input=4247&year=2022&details=4247); [4861 — Pipeline Transportation of Crude Oil](https://www.census.gov/naics/?input=4861&year=2022&details=4861); [4862 — Pipeline Transportation of Natural Gas](https://www.census.gov/naics/?input=4862&year=2022&details=4862); [4869 — Other Pipeline Transportation](https://www.census.gov/naics/?input=4869&year=2022&details=4869); [4931 — Warehousing and Storage](https://www.census.gov/naics/?input=4931&year=2022&details=4931)

##### 10102010 — Integrated Oil & Gas

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [21112 — Crude Petroleum Extraction](https://www.census.gov/naics/?input=21112&year=2022&details=21112); [21113 — Natural Gas Extraction](https://www.census.gov/naics/?input=21113&year=2022&details=21113); [32411 — Petroleum Refineries](https://www.census.gov/naics/?input=32411&year=2022&details=32411)

**Selected U.S. refinements (6 digits):** [211120 — Crude Petroleum Extraction](https://www.census.gov/naics/?input=211120&year=2022&details=211120); [211130 — Natural Gas Extraction](https://www.census.gov/naics/?input=211130&year=2022&details=211130); [324110 — Petroleum Refineries](https://www.census.gov/naics/?input=324110&year=2022&details=324110)

**Decision / limits:** Integrated company requires extraction plus refining; no NAICS code captures vertical integration.

##### 10102020 — Oil & Gas Exploration & Production

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [21112 — Crude Petroleum Extraction](https://www.census.gov/naics/?input=21112&year=2022&details=21112); [21113 — Natural Gas Extraction](https://www.census.gov/naics/?input=21113&year=2022&details=21113)

**Selected U.S. refinements (6 digits):** [211120 — Crude Petroleum Extraction](https://www.census.gov/naics/?input=211120&year=2022&details=211120); [211130 — Natural Gas Extraction](https://www.census.gov/naics/?input=211130&year=2022&details=211130)

**Decision / limits:** Separate petroleum and gas activities; a company can contain both.

##### 10102030 — Oil & Gas Refining & Marketing

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32411 — Petroleum Refineries](https://www.census.gov/naics/?input=32411&year=2022&details=32411); [42471 — Petroleum Bulk Stations and Terminals](https://www.census.gov/naics/?input=42471&year=2022&details=42471); [42472 — Petroleum and Petroleum Products Merchant Wholesalers (except Bulk Stations and Terminals)](https://www.census.gov/naics/?input=42472&year=2022&details=42472)

**Selected U.S. refinements (6 digits):** [324110 — Petroleum Refineries](https://www.census.gov/naics/?input=324110&year=2022&details=324110); [424710 — Petroleum Bulk Stations and Terminals](https://www.census.gov/naics/?input=424710&year=2022&details=424710); [424720 — Petroleum and Petroleum Products Merchant Wholesalers (except Bulk Stations and Terminals)](https://www.census.gov/naics/?input=424720&year=2022&details=424720)

**Decision / limits:** Refining and wholesale marketing differ in NAICS; do not automatically include all gasoline retailers.

##### 10102040 — Oil & Gas Storage & Transportation

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [48611 — Pipeline Transportation of Crude Oil](https://www.census.gov/naics/?input=48611&year=2022&details=48611); [48621 — Pipeline Transportation of Natural Gas](https://www.census.gov/naics/?input=48621&year=2022&details=48621); [48691 — Pipeline Transportation of Refined Petroleum Products](https://www.census.gov/naics/?input=48691&year=2022&details=48691); [49319 — Other Warehousing and Storage](https://www.census.gov/naics/?input=49319&year=2022&details=49319)

**Selected U.S. refinements (6 digits):** [486110 — Pipeline Transportation of Crude Oil](https://www.census.gov/naics/?input=486110&year=2022&details=486110); [486210 — Pipeline Transportation of Natural Gas](https://www.census.gov/naics/?input=486210&year=2022&details=486210); [486910 — Pipeline Transportation of Refined Petroleum Products](https://www.census.gov/naics/?input=486910&year=2022&details=486910); [493190 — Other Warehousing and Storage](https://www.census.gov/naics/?input=493190&year=2022&details=493190)

**Decision / limits:** Pipelines and storage are candidate activities; storage code also covers unrelated products. Marine transport needs separate review.

##### 10102050 — Coal & Consumable Fuels

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [21211 — Coal Mining](https://www.census.gov/naics/?input=21211&year=2022&details=21211); [21229 — Other Metal Ore Mining](https://www.census.gov/naics/?input=21229&year=2022&details=21229)

**Selected U.S. refinements (6 digits):** [212114 — Surface Coal Mining](https://www.census.gov/naics/?input=212114&year=2022&details=212114); [212115 — Underground Coal Mining](https://www.census.gov/naics/?input=212115&year=2022&details=212115); [212290 — Other Metal Ore Mining](https://www.census.gov/naics/?input=212290&year=2022&details=212290)

**Decision / limits:** Coal is direct; other metal mining is included only for uranium-fuel activities, not all metal mines.

<a id="gics-15"></a>

## 15 — Materials

**GICS level:** Sector, 2 digits. [GICS structure, p. 6](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=6)

**NAICS level:** Sector, 2 digits. **Fit: R.** [11 — Agriculture, Forestry, Fishing and Hunting](https://www.census.gov/naics/?input=11&year=2022&details=11); [21 — Mining, Quarrying, and Oil and Gas Extraction](https://www.census.gov/naics/?input=21&year=2022&details=21); [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33)

**Sector decision:** Materials spans extraction and transformation. Farming and lumber-related activities can cross sector boundaries; the leaf notes determine scope.

### 1510 — Materials

**GICS level:** Industry group, 4 digits. [GICS structure, p. 6](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=6)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [113 — Forestry and Logging](https://www.census.gov/naics/?input=113&year=2022&details=113); [212 — Mining (except Oil and Gas)](https://www.census.gov/naics/?input=212&year=2022&details=212); [321 — Wood Product Manufacturing](https://www.census.gov/naics/?input=321&year=2022&details=321); [322 — Paper Manufacturing](https://www.census.gov/naics/?input=322&year=2022&details=322); [325 — Chemical Manufacturing](https://www.census.gov/naics/?input=325&year=2022&details=325); [326 — Plastics and Rubber Products Manufacturing](https://www.census.gov/naics/?input=326&year=2022&details=326); [327 — Nonmetallic Mineral Product Manufacturing](https://www.census.gov/naics/?input=327&year=2022&details=327); [331 — Primary Metal Manufacturing](https://www.census.gov/naics/?input=331&year=2022&details=331); [332 — Fabricated Metal Product Manufacturing](https://www.census.gov/naics/?input=332&year=2022&details=332)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 151010 — Chemicals

**GICS level:** Industry, 6 digits. [GICS structure, p. 6](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=6)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3251 — Basic Chemical Manufacturing](https://www.census.gov/naics/?input=3251&year=2022&details=3251); [3252 — Resin, Synthetic Rubber, and Artificial and Synthetic Fibers and Filaments Manufacturing](https://www.census.gov/naics/?input=3252&year=2022&details=3252); [3253 — Pesticide, Fertilizer, and Other Agricultural Chemical Manufacturing](https://www.census.gov/naics/?input=3253&year=2022&details=3253); [3255 — Paint, Coating, and Adhesive Manufacturing](https://www.census.gov/naics/?input=3255&year=2022&details=3255); [3256 — Soap, Cleaning Compound, and Toilet Preparation Manufacturing](https://www.census.gov/naics/?input=3256&year=2022&details=3256); [3259 — Other Chemical Product and Preparation Manufacturing](https://www.census.gov/naics/?input=3259&year=2022&details=3259)

##### 15101010 — Commodity Chemicals

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32511 — Petrochemical Manufacturing](https://www.census.gov/naics/?input=32511&year=2022&details=32511); [32512 — Industrial Gas Manufacturing](https://www.census.gov/naics/?input=32512&year=2022&details=32512); [32513 — Synthetic Dye and Pigment Manufacturing](https://www.census.gov/naics/?input=32513&year=2022&details=32513); [32518 — Other Basic Inorganic Chemical Manufacturing](https://www.census.gov/naics/?input=32518&year=2022&details=32518); [32519 — Other Basic Organic Chemical Manufacturing](https://www.census.gov/naics/?input=32519&year=2022&details=32519); [32521 — Resin and Synthetic Rubber Manufacturing](https://www.census.gov/naics/?input=32521&year=2022&details=32521); [32522 — Artificial and Synthetic Fibers and Filaments Manufacturing](https://www.census.gov/naics/?input=32522&year=2022&details=32522)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Basic chemicals and resins cover core commodity activity; chemical end use must be reviewed.

##### 15101020 — Diversified Chemicals

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32511 — Petrochemical Manufacturing](https://www.census.gov/naics/?input=32511&year=2022&details=32511); [32512 — Industrial Gas Manufacturing](https://www.census.gov/naics/?input=32512&year=2022&details=32512); [32513 — Synthetic Dye and Pigment Manufacturing](https://www.census.gov/naics/?input=32513&year=2022&details=32513); [32518 — Other Basic Inorganic Chemical Manufacturing](https://www.census.gov/naics/?input=32518&year=2022&details=32518); [32519 — Other Basic Organic Chemical Manufacturing](https://www.census.gov/naics/?input=32519&year=2022&details=32519); [32521 — Resin and Synthetic Rubber Manufacturing](https://www.census.gov/naics/?input=32521&year=2022&details=32521); [32522 — Artificial and Synthetic Fibers and Filaments Manufacturing](https://www.census.gov/naics/?input=32522&year=2022&details=32522); [32531 — Fertilizer and Compost Manufacturing](https://www.census.gov/naics/?input=32531&year=2022&details=32531); [32532 — Pesticide and Other Agricultural Chemical Manufacturing](https://www.census.gov/naics/?input=32532&year=2022&details=32532); [32551 — Paint and Coating Manufacturing](https://www.census.gov/naics/?input=32551&year=2022&details=32551); [32552 — Adhesive Manufacturing](https://www.census.gov/naics/?input=32552&year=2022&details=32552); [32561 — Soap and Cleaning Compound Manufacturing](https://www.census.gov/naics/?input=32561&year=2022&details=32561); [32562 — Toilet Preparation Manufacturing](https://www.census.gov/naics/?input=32562&year=2022&details=32562); [32591 — Printing Ink Manufacturing](https://www.census.gov/naics/?input=32591&year=2022&details=32591); [32592 — Explosives Manufacturing](https://www.census.gov/naics/?input=32592&year=2022&details=32592); [32599 — All Other Chemical Product and Preparation Manufacturing](https://www.census.gov/naics/?input=32599&year=2022&details=32599)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Portfolio of chemical activities; diversification is a company attribute, not a NAICS industry.

##### 15101030 — Fertilizers & Agricultural Chemicals

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32531 — Fertilizer and Compost Manufacturing](https://www.census.gov/naics/?input=32531&year=2022&details=32531); [32532 — Pesticide and Other Agricultural Chemical Manufacturing](https://www.census.gov/naics/?input=32532&year=2022&details=32532)

**Selected U.S. refinements (6 digits):** [325311 — Nitrogenous Fertilizer Manufacturing](https://www.census.gov/naics/?input=325311&year=2022&details=325311); [325312 — Phosphatic Fertilizer Manufacturing](https://www.census.gov/naics/?input=325312&year=2022&details=325312); [325314 — Fertilizer (Mixing Only) Manufacturing](https://www.census.gov/naics/?input=325314&year=2022&details=325314); [325320 — Pesticide and Other Agricultural Chemical Manufacturing](https://www.census.gov/naics/?input=325320&year=2022&details=325320)

**Decision / limits:** Fertilizer and agricultural chemical production; exclude unrelated crop farming.

##### 15101040 — Industrial Gases

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [32512 — Industrial Gas Manufacturing](https://www.census.gov/naics/?input=32512&year=2022&details=32512)

**Selected U.S. refinements (6 digits):** [325120 — Industrial Gas Manufacturing](https://www.census.gov/naics/?input=325120&year=2022&details=325120)

**Decision / limits:** Industrial gas manufacture; not utility gas distribution.

##### 15101050 — Specialty Chemicals

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32551 — Paint and Coating Manufacturing](https://www.census.gov/naics/?input=32551&year=2022&details=32551); [32552 — Adhesive Manufacturing](https://www.census.gov/naics/?input=32552&year=2022&details=32552); [32599 — All Other Chemical Product and Preparation Manufacturing](https://www.census.gov/naics/?input=32599&year=2022&details=32599)

**Selected U.S. refinements (6 digits):** [325510 — Paint and Coating Manufacturing](https://www.census.gov/naics/?input=325510&year=2022&details=325510); [325520 — Adhesive Manufacturing](https://www.census.gov/naics/?input=325520&year=2022&details=325520); [325991 — Custom Compounding of Purchased Resins](https://www.census.gov/naics/?input=325991&year=2022&details=325991); [325992 — Photographic Film, Paper, Plate, Chemical, and Copy Toner Manufacturing](https://www.census.gov/naics/?input=325992&year=2022&details=325992); [325998 — All Other Miscellaneous Chemical Product and Preparation Manufacturing](https://www.census.gov/naics/?input=325998&year=2022&details=325998)

**Decision / limits:** Representative specialty formulations; NAICS does not use the same specialty-versus-commodity boundary.

#### 151020 — Construction Materials

**GICS level:** Industry, 6 digits. [GICS structure, p. 6](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=6)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2123 — Nonmetallic Mineral Mining and Quarrying](https://www.census.gov/naics/?input=2123&year=2022&details=2123); [3273 — Cement and Concrete Product Manufacturing](https://www.census.gov/naics/?input=3273&year=2022&details=3273)

##### 15102010 — Construction Materials

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [21231 — Stone Mining and Quarrying](https://www.census.gov/naics/?input=21231&year=2022&details=21231); [21232 — Sand, Gravel, Clay, and Ceramic and Refractory Minerals Mining and Quarrying](https://www.census.gov/naics/?input=21232&year=2022&details=21232); [32731 — Cement Manufacturing](https://www.census.gov/naics/?input=32731&year=2022&details=32731); [32732 — Ready-Mix Concrete Manufacturing](https://www.census.gov/naics/?input=32732&year=2022&details=32732); [32733 — Concrete Pipe, Brick, and Block Manufacturing](https://www.census.gov/naics/?input=32733&year=2022&details=32733); [32739 — Other Concrete Product Manufacturing](https://www.census.gov/naics/?input=32739&year=2022&details=32739)

**Selected U.S. refinements (6 digits):** [327310 — Cement Manufacturing](https://www.census.gov/naics/?input=327310&year=2022&details=327310); [327320 — Ready-Mix Concrete Manufacturing](https://www.census.gov/naics/?input=327320&year=2022&details=327320); [327331 — Concrete Block and Brick Manufacturing](https://www.census.gov/naics/?input=327331&year=2022&details=327331); [327332 — Concrete Pipe Manufacturing](https://www.census.gov/naics/?input=327332&year=2022&details=327332); [327390 — Other Concrete Product Manufacturing](https://www.census.gov/naics/?input=327390&year=2022&details=327390)

**Decision / limits:** Cement, concrete and quarried materials; other construction products can belong in Industrials.

#### 151030 — Containers & Packaging

**GICS level:** Industry, 6 digits. [GICS structure, p. 6](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=6)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3222 — Converted Paper Product Manufacturing](https://www.census.gov/naics/?input=3222&year=2022&details=3222); [3261 — Plastics Product Manufacturing](https://www.census.gov/naics/?input=3261&year=2022&details=3261); [3272 — Glass and Glass Product Manufacturing](https://www.census.gov/naics/?input=3272&year=2022&details=3272); [3324 — Boiler, Tank, and Shipping Container Manufacturing](https://www.census.gov/naics/?input=3324&year=2022&details=3324)

##### 15103010 — Metal, Glass & Plastic Containers

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32616 — Plastics Bottle Manufacturing](https://www.census.gov/naics/?input=32616&year=2022&details=32616); [32721 — Glass and Glass Product Manufacturing](https://www.census.gov/naics/?input=32721&year=2022&details=32721); [33243 — Metal Can, Box, and Other Metal Container (Light Gauge) Manufacturing](https://www.census.gov/naics/?input=33243&year=2022&details=33243)

**Selected U.S. refinements (6 digits):** [326160 — Plastics Bottle Manufacturing](https://www.census.gov/naics/?input=326160&year=2022&details=326160); [327213 — Glass Container Manufacturing](https://www.census.gov/naics/?input=327213&year=2022&details=327213); [332431 — Metal Can Manufacturing](https://www.census.gov/naics/?input=332431&year=2022&details=332431); [332439 — Other Metal Container Manufacturing](https://www.census.gov/naics/?input=332439&year=2022&details=332439)

**Decision / limits:** Glass, metal and plastic container manufacturing.

##### 15103020 — Paper & Plastic Packaging Products & Materials

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32221 — Paperboard Container Manufacturing](https://www.census.gov/naics/?input=32221&year=2022&details=32221); [32222 — Paper Bag and Coated and Treated Paper Manufacturing](https://www.census.gov/naics/?input=32222&year=2022&details=32222); [32611 — Plastics Packaging Materials and Unlaminated Film and Sheet Manufacturing](https://www.census.gov/naics/?input=32611&year=2022&details=32611)

**Selected U.S. refinements (6 digits):** [326111 — Plastics Bag and Pouch Manufacturing](https://www.census.gov/naics/?input=326111&year=2022&details=326111); [326112 — Plastics Packaging Film and Sheet (including Laminated) Manufacturing](https://www.census.gov/naics/?input=326112&year=2022&details=326112)

**Decision / limits:** Paper and flexible plastic packaging; some NAICS categories also contain nonpackaging output.

#### 151040 — Metals & Mining

**GICS level:** Industry, 6 digits. [GICS structure, p. 6](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=6)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2122 — Metal Ore Mining](https://www.census.gov/naics/?input=2122&year=2022&details=2122); [2123 — Nonmetallic Mineral Mining and Quarrying](https://www.census.gov/naics/?input=2123&year=2022&details=2123); [3311 — Iron and Steel Mills and Ferroalloy Manufacturing](https://www.census.gov/naics/?input=3311&year=2022&details=3311); [3312 — Steel Product Manufacturing from Purchased Steel](https://www.census.gov/naics/?input=3312&year=2022&details=3312); [3313 — Alumina and Aluminum Production and Processing](https://www.census.gov/naics/?input=3313&year=2022&details=3313); [3314 — Nonferrous Metal (except Aluminum) Production and Processing](https://www.census.gov/naics/?input=3314&year=2022&details=3314)

##### 15104010 — Aluminum

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33131 — Alumina and Aluminum Production and Processing](https://www.census.gov/naics/?input=33131&year=2022&details=33131)

**Selected U.S. refinements (6 digits):** [331313 — Alumina Refining and Primary Aluminum Production](https://www.census.gov/naics/?input=331313&year=2022&details=331313); [331314 — Secondary Smelting and Alloying of Aluminum](https://www.census.gov/naics/?input=331314&year=2022&details=331314); [331315 — Aluminum Sheet, Plate, and Foil Manufacturing](https://www.census.gov/naics/?input=331315&year=2022&details=331315); [331318 — Other Aluminum Rolling, Drawing, and Extruding](https://www.census.gov/naics/?input=331318&year=2022&details=331318)

**Decision / limits:** Aluminum refining and processing; bauxite extraction requires separate mining classification.

##### 15104020 — Diversified Metals & Mining

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [21221 — Iron Ore Mining](https://www.census.gov/naics/?input=21221&year=2022&details=21221); [21222 — Gold Ore and Silver Ore Mining](https://www.census.gov/naics/?input=21222&year=2022&details=21222); [21223 — Copper, Nickel, Lead, and Zinc Mining](https://www.census.gov/naics/?input=21223&year=2022&details=21223); [21229 — Other Metal Ore Mining](https://www.census.gov/naics/?input=21229&year=2022&details=21229); [21231 — Stone Mining and Quarrying](https://www.census.gov/naics/?input=21231&year=2022&details=21231); [21232 — Sand, Gravel, Clay, and Ceramic and Refractory Minerals Mining and Quarrying](https://www.census.gov/naics/?input=21232&year=2022&details=21232); [21239 — Other Nonmetallic Mineral Mining and Quarrying](https://www.census.gov/naics/?input=21239&year=2022&details=21239)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Diversified nonfuel mining portfolio; exclude coal and uranium activities assigned to Energy and single-metal specialists.

##### 15104025 — Copper

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [21223 — Copper, Nickel, Lead, and Zinc Mining](https://www.census.gov/naics/?input=21223&year=2022&details=21223); [33141 — Nonferrous Metal (except Aluminum) Smelting and Refining](https://www.census.gov/naics/?input=33141&year=2022&details=33141); [33142 — Copper Rolling, Drawing, Extruding, and Alloying](https://www.census.gov/naics/?input=33142&year=2022&details=33142)

**Selected U.S. refinements (6 digits):** [212230 — Copper, Nickel, Lead, and Zinc Mining](https://www.census.gov/naics/?input=212230&year=2022&details=212230); [331410 — Nonferrous Metal (except Aluminum) Smelting and Refining](https://www.census.gov/naics/?input=331410&year=2022&details=331410); [331420 — Copper Rolling, Drawing, Extruding, and Alloying](https://www.census.gov/naics/?input=331420&year=2022&details=331420)

**Decision / limits:** Copper is combined with other metals in several NAICS categories; filter by commodity.

##### 15104030 — Gold

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [21222 — Gold Ore and Silver Ore Mining](https://www.census.gov/naics/?input=21222&year=2022&details=21222)

**Selected U.S. refinements (6 digits):** [212220 — Gold Ore and Silver Ore Mining](https://www.census.gov/naics/?input=212220&year=2022&details=212220)

**Decision / limits:** NAICS combines gold and silver ore mining; gold share requires business-level evidence.

##### 15104040 — Precious Metals & Minerals

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [21229 — Other Metal Ore Mining](https://www.census.gov/naics/?input=21229&year=2022&details=21229); [21239 — Other Nonmetallic Mineral Mining and Quarrying](https://www.census.gov/naics/?input=21239&year=2022&details=21239)

**Selected U.S. refinements (6 digits):** [212290 — Other Metal Ore Mining](https://www.census.gov/naics/?input=212290&year=2022&details=212290); [212390 — Other Nonmetallic Mineral Mining and Quarrying](https://www.census.gov/naics/?input=212390&year=2022&details=212390)

**Decision / limits:** Only precious-metal/mineral and diamond activity within these broader mining codes; filter out unrelated minerals.

##### 15104045 — Silver

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [21222 — Gold Ore and Silver Ore Mining](https://www.census.gov/naics/?input=21222&year=2022&details=21222)

**Selected U.S. refinements (6 digits):** [212220 — Gold Ore and Silver Ore Mining](https://www.census.gov/naics/?input=212220&year=2022&details=212220)

**Decision / limits:** Same NAICS category as gold mining; cannot recover the GICS split from the code alone.

##### 15104050 — Steel

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [21221 — Iron Ore Mining](https://www.census.gov/naics/?input=21221&year=2022&details=21221); [33111 — Iron and Steel Mills and Ferroalloy Manufacturing](https://www.census.gov/naics/?input=33111&year=2022&details=33111); [33121 — Iron and Steel Pipe and Tube Manufacturing from Purchased Steel](https://www.census.gov/naics/?input=33121&year=2022&details=33121); [33122 — Rolling and Drawing of Purchased Steel](https://www.census.gov/naics/?input=33122&year=2022&details=33122)

**Selected U.S. refinements (6 digits):** [212210 — Iron Ore Mining](https://www.census.gov/naics/?input=212210&year=2022&details=212210); [331110 — Iron and Steel Mills and Ferroalloy Manufacturing](https://www.census.gov/naics/?input=331110&year=2022&details=331110); [331210 — Iron and Steel Pipe and Tube Manufacturing from Purchased Steel](https://www.census.gov/naics/?input=331210&year=2022&details=331210); [331221 — Rolled Steel Shape Manufacturing](https://www.census.gov/naics/?input=331221&year=2022&details=331221); [331222 — Steel Wire Drawing](https://www.census.gov/naics/?input=331222&year=2022&details=331222)

**Decision / limits:** Iron ore and steel production/processing; production-stage coverage differs.

#### 151050 — Paper & Forest Products

**GICS level:** Industry, 6 digits. [GICS structure, p. 6](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=6)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [1133 — Logging](https://www.census.gov/naics/?input=1133&year=2022&details=1133); [3211 — Sawmills and Wood Preservation](https://www.census.gov/naics/?input=3211&year=2022&details=3211); [3212 — Veneer, Plywood, and Engineered Wood Product Manufacturing](https://www.census.gov/naics/?input=3212&year=2022&details=3212); [3219 — Other Wood Product Manufacturing](https://www.census.gov/naics/?input=3219&year=2022&details=3219); [3221 — Pulp, Paper, and Paperboard Mills](https://www.census.gov/naics/?input=3221&year=2022&details=3221); [3222 — Converted Paper Product Manufacturing](https://www.census.gov/naics/?input=3222&year=2022&details=3222)

##### 15105010 — Forest Products

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [11331 — Logging](https://www.census.gov/naics/?input=11331&year=2022&details=11331); [32111 — Sawmills and Wood Preservation](https://www.census.gov/naics/?input=32111&year=2022&details=32111); [32121 — Veneer, Plywood, and Engineered Wood Product Manufacturing](https://www.census.gov/naics/?input=32121&year=2022&details=32121); [32191 — Millwork](https://www.census.gov/naics/?input=32191&year=2022&details=32191); [32192 — Wood Container and Pallet Manufacturing](https://www.census.gov/naics/?input=32192&year=2022&details=32192); [32199 — All Other Wood Product Manufacturing](https://www.census.gov/naics/?input=32199&year=2022&details=32199)

**Selected U.S. refinements (6 digits):** [113310 — Logging](https://www.census.gov/naics/?input=113310&year=2022&details=113310)

**Decision / limits:** Logging and wood products; timber-owning REITs are handled under Real Estate.

##### 15105020 — Paper Products

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32211 — Pulp Mills](https://www.census.gov/naics/?input=32211&year=2022&details=32211); [32212 — Paper Mills](https://www.census.gov/naics/?input=32212&year=2022&details=32212); [32213 — Paperboard Mills](https://www.census.gov/naics/?input=32213&year=2022&details=32213); [32229 — Other Converted Paper Product Manufacturing](https://www.census.gov/naics/?input=32229&year=2022&details=32229)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Pulp, paper and selected converted products; packaging-focused businesses need separation.

<a id="gics-20"></a>

## 20 — Industrials

**GICS level:** Sector, 2 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Sector, 2 digits. **Fit: R.** [23 — Construction](https://www.census.gov/naics/?input=23&year=2022&details=23); [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [48-49 — Transportation and Warehousing](https://www.census.gov/naics/?input=48-49&year=2022&details=48-49); [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [53 — Real Estate and Rental and Leasing](https://www.census.gov/naics/?input=53&year=2022&details=53); [54 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=54&year=2022&details=54); [55 — Management of Companies and Enterprises](https://www.census.gov/naics/?input=55&year=2022&details=55); [56 — Administrative and Support and Waste Management and Remediation Services](https://www.census.gov/naics/?input=56&year=2022&details=56); [72 — Accommodation and Food Services](https://www.census.gov/naics/?input=72&year=2022&details=72); [81 — Other Services (except Public Administration)](https://www.census.gov/naics/?input=81&year=2022&details=81)

**Sector decision:** Industrials has the widest production/service mixture. The presence of NAICS 55 here reflects a structural proxy for conglomerates, not their factory activities.

### 2010 — Capital Goods

**GICS level:** Industry group, 4 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [236 — Construction of Buildings](https://www.census.gov/naics/?input=236&year=2022&details=236); [237 — Heavy and Civil Engineering Construction](https://www.census.gov/naics/?input=237&year=2022&details=237); [321 — Wood Product Manufacturing](https://www.census.gov/naics/?input=321&year=2022&details=321); [327 — Nonmetallic Mineral Product Manufacturing](https://www.census.gov/naics/?input=327&year=2022&details=327); [332 — Fabricated Metal Product Manufacturing](https://www.census.gov/naics/?input=332&year=2022&details=332); [333 — Machinery Manufacturing](https://www.census.gov/naics/?input=333&year=2022&details=333); [334 — Computer and Electronic Product Manufacturing](https://www.census.gov/naics/?input=334&year=2022&details=334); [335 — Electrical Equipment, Appliance, and Component Manufacturing](https://www.census.gov/naics/?input=335&year=2022&details=335); [336 — Transportation Equipment Manufacturing](https://www.census.gov/naics/?input=336&year=2022&details=336); [423 — Merchant Wholesalers, Durable Goods](https://www.census.gov/naics/?input=423&year=2022&details=423); [532 — Rental and Leasing Services](https://www.census.gov/naics/?input=532&year=2022&details=532); [541 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=541&year=2022&details=541); [551 — Management of Companies and Enterprises](https://www.census.gov/naics/?input=551&year=2022&details=551)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 201010 — Aerospace & Defense

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3329 — Other Fabricated Metal Product Manufacturing](https://www.census.gov/naics/?input=3329&year=2022&details=3329); [3345 — Navigational, Measuring, Electromedical, and Control Instruments Manufacturing](https://www.census.gov/naics/?input=3345&year=2022&details=3345); [3364 — Aerospace Product and Parts Manufacturing](https://www.census.gov/naics/?input=3364&year=2022&details=3364)

##### 20101010 — Aerospace & Defense

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33299 — All Other Fabricated Metal Product Manufacturing](https://www.census.gov/naics/?input=33299&year=2022&details=33299); [33451 — Navigational, Measuring, Electromedical, and Control Instruments Manufacturing](https://www.census.gov/naics/?input=33451&year=2022&details=33451); [33641 — Aerospace Product and Parts Manufacturing](https://www.census.gov/naics/?input=33641&year=2022&details=33641)

**Selected U.S. refinements (6 digits):** [332992 — Small Arms Ammunition Manufacturing](https://www.census.gov/naics/?input=332992&year=2022&details=332992); [332993 — Ammunition (except Small Arms) Manufacturing](https://www.census.gov/naics/?input=332993&year=2022&details=332993); [332994 — Small Arms, Ordnance, and Ordnance Accessories Manufacturing](https://www.census.gov/naics/?input=332994&year=2022&details=332994); [334511 — Search, Detection, Navigation, Guidance, Aeronautical, and Nautical System and Instrument Manufacturing](https://www.census.gov/naics/?input=334511&year=2022&details=334511)

**Decision / limits:** Aircraft, weapons and defense systems span industries; civilian navigation also occurs in 334511.

#### 201020 — Building Products

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3219 — Other Wood Product Manufacturing](https://www.census.gov/naics/?input=3219&year=2022&details=3219); [3272 — Glass and Glass Product Manufacturing](https://www.census.gov/naics/?input=3272&year=2022&details=3272); [3323 — Architectural and Structural Metals Manufacturing](https://www.census.gov/naics/?input=3323&year=2022&details=3323)

##### 20102010 — Building Products

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32191 — Millwork](https://www.census.gov/naics/?input=32191&year=2022&details=32191); [32721 — Glass and Glass Product Manufacturing](https://www.census.gov/naics/?input=32721&year=2022&details=32721); [33232 — Ornamental and Architectural Metal Products Manufacturing](https://www.census.gov/naics/?input=33232&year=2022&details=33232)

**Selected U.S. refinements (6 digits):** [321911 — Wood Window and Door Manufacturing](https://www.census.gov/naics/?input=321911&year=2022&details=321911); [321918 — Other Millwork (including Flooring)](https://www.census.gov/naics/?input=321918&year=2022&details=321918); [327211 — Flat Glass Manufacturing](https://www.census.gov/naics/?input=327211&year=2022&details=327211); [332321 — Metal Window and Door Manufacturing](https://www.census.gov/naics/?input=332321&year=2022&details=332321); [332322 — Sheet Metal Work Manufacturing](https://www.census.gov/naics/?input=332322&year=2022&details=332322); [332323 — Ornamental and Architectural Metal Work Manufacturing](https://www.census.gov/naics/?input=332323&year=2022&details=332323)

**Decision / limits:** Representative building components; classify by material/product and extend for omitted product lines.

#### 201030 — Construction & Engineering

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2362 — Nonresidential Building Construction](https://www.census.gov/naics/?input=2362&year=2022&details=2362); [2371 — Utility System Construction](https://www.census.gov/naics/?input=2371&year=2022&details=2371); [2373 — Highway, Street, and Bridge Construction](https://www.census.gov/naics/?input=2373&year=2022&details=2373); [2379 — Other Heavy and Civil Engineering Construction](https://www.census.gov/naics/?input=2379&year=2022&details=2379); [5413 — Architectural, Engineering, and Related Services](https://www.census.gov/naics/?input=5413&year=2022&details=5413)

##### 20103010 — Construction & Engineering

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [23621 — Industrial Building Construction](https://www.census.gov/naics/?input=23621&year=2022&details=23621); [23622 — Commercial and Institutional Building Construction](https://www.census.gov/naics/?input=23622&year=2022&details=23622); [23711 — Water and Sewer Line and Related Structures Construction](https://www.census.gov/naics/?input=23711&year=2022&details=23711); [23712 — Oil and Gas Pipeline and Related Structures Construction](https://www.census.gov/naics/?input=23712&year=2022&details=23712); [23713 — Power and Communication Line and Related Structures Construction](https://www.census.gov/naics/?input=23713&year=2022&details=23713); [23731 — Highway, Street, and Bridge Construction](https://www.census.gov/naics/?input=23731&year=2022&details=23731); [23799 — Other Heavy and Civil Engineering Construction](https://www.census.gov/naics/?input=23799&year=2022&details=23799); [54133 — Engineering Services](https://www.census.gov/naics/?input=54133&year=2022&details=54133)

**Selected U.S. refinements (6 digits):** [541330 — Engineering Services](https://www.census.gov/naics/?input=541330&year=2022&details=541330)

**Decision / limits:** Nonresidential construction and engineering; construction contractors and design consultants are different activities.

#### 201040 — Electrical Equipment

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3336 — Engine, Turbine, and Power Transmission Equipment Manufacturing](https://www.census.gov/naics/?input=3336&year=2022&details=3336); [3351 — Electric Lighting Equipment Manufacturing](https://www.census.gov/naics/?input=3351&year=2022&details=3351); [3353 — Electrical Equipment Manufacturing](https://www.census.gov/naics/?input=3353&year=2022&details=3353); [3359 — Other Electrical Equipment and Component Manufacturing](https://www.census.gov/naics/?input=3359&year=2022&details=3359)

##### 20104010 — Electrical Components & Equipment

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33513 — Electric Lighting Equipment Manufacturing](https://www.census.gov/naics/?input=33513&year=2022&details=33513); [33591 — Battery Manufacturing](https://www.census.gov/naics/?input=33591&year=2022&details=33591); [33592 — Communication and Energy Wire and Cable Manufacturing](https://www.census.gov/naics/?input=33592&year=2022&details=33592); [33593 — Wiring Device Manufacturing](https://www.census.gov/naics/?input=33593&year=2022&details=33593); [33599 — All Other Electrical Equipment and Component Manufacturing](https://www.census.gov/naics/?input=33599&year=2022&details=33599)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Electrical components and equipment; selected products require end-use screening.

##### 20104020 — Heavy Electrical Equipment

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33361 — Engine, Turbine, and Power Transmission Equipment Manufacturing](https://www.census.gov/naics/?input=33361&year=2022&details=33361); [33531 — Electrical Equipment Manufacturing](https://www.census.gov/naics/?input=33531&year=2022&details=33531)

**Selected U.S. refinements (6 digits):** [333611 — Turbine and Turbine Generator Set Units Manufacturing](https://www.census.gov/naics/?input=333611&year=2022&details=333611); [335311 — Power, Distribution, and Specialty Transformer Manufacturing](https://www.census.gov/naics/?input=335311&year=2022&details=335311); [335312 — Motor and Generator Manufacturing](https://www.census.gov/naics/?input=335312&year=2022&details=335312); [335313 — Switchgear and Switchboard Apparatus Manufacturing](https://www.census.gov/naics/?input=335313&year=2022&details=335313)

**Decision / limits:** Power equipment, motors, switchgear and turbines; project construction is separate.

#### 201050 — Industrial Conglomerates

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5511 — Management of Companies and Enterprises](https://www.census.gov/naics/?input=5511&year=2022&details=5511)

##### 20105010 — Industrial Conglomerates

**GICS level:** Sub-industry, 8 digits. **Activity assessment: X.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: X.** [55111 — Management of Companies and Enterprises](https://www.census.gov/naics/?input=55111&year=2022&details=55111)

**Selected U.S. refinements (6 digits):** [551112 — Offices of Other Holding Companies](https://www.census.gov/naics/?input=551112&year=2022&details=551112); [551114 — Corporate, Subsidiary, and Regional Managing Offices](https://www.census.gov/naics/?input=551114&year=2022&details=551114)

**Decision / limits:** Holding/managing-office proxy only; operating establishments must be classified by their own activities.

#### 201060 — Machinery

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3331 — Agriculture, Construction, and Mining Machinery Manufacturing](https://www.census.gov/naics/?input=3331&year=2022&details=3331); [3332 — Industrial Machinery Manufacturing](https://www.census.gov/naics/?input=3332&year=2022&details=3332); [3334 — Ventilation, Heating, Air-Conditioning, and Commercial Refrigeration Equipment Manufacturing](https://www.census.gov/naics/?input=3334&year=2022&details=3334); [3335 — Metalworking Machinery Manufacturing](https://www.census.gov/naics/?input=3335&year=2022&details=3335); [3339 — Other General Purpose Machinery Manufacturing](https://www.census.gov/naics/?input=3339&year=2022&details=3339); [3361 — Motor Vehicle Manufacturing](https://www.census.gov/naics/?input=3361&year=2022&details=3361); [3365 — Railroad Rolling Stock Manufacturing](https://www.census.gov/naics/?input=3365&year=2022&details=3365); [3366 — Ship and Boat Building](https://www.census.gov/naics/?input=3366&year=2022&details=3366)

##### 20106010 — Construction Machinery & Heavy Transportation Equipment

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33312 — Construction Machinery Manufacturing](https://www.census.gov/naics/?input=33312&year=2022&details=33312); [33313 — Mining and Oil and Gas Field Machinery Manufacturing](https://www.census.gov/naics/?input=33313&year=2022&details=33313); [33612 — Heavy Duty Truck Manufacturing](https://www.census.gov/naics/?input=33612&year=2022&details=33612); [33651 — Railroad Rolling Stock Manufacturing](https://www.census.gov/naics/?input=33651&year=2022&details=33651); [33661 — Ship and Boat Building](https://www.census.gov/naics/?input=33661&year=2022&details=33661)

**Selected U.S. refinements (6 digits):** [333120 — Construction Machinery Manufacturing](https://www.census.gov/naics/?input=333120&year=2022&details=333120); [333131 — Mining Machinery and Equipment Manufacturing](https://www.census.gov/naics/?input=333131&year=2022&details=333131); [336120 — Heavy Duty Truck Manufacturing](https://www.census.gov/naics/?input=336120&year=2022&details=336120); [336510 — Railroad Rolling Stock Manufacturing](https://www.census.gov/naics/?input=336510&year=2022&details=336510); [336611 — Ship Building and Repairing](https://www.census.gov/naics/?input=336611&year=2022&details=336611)

**Decision / limits:** Construction/mining machinery, heavy trucks, railroad equipment and nonmilitary shipbuilding; shipbuilding NAICS also contains military output assigned to Aerospace & Defense.

##### 20106015 — Agricultural & Farm Machinery

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33311 — Agricultural Implement Manufacturing](https://www.census.gov/naics/?input=33311&year=2022&details=33311)

**Selected U.S. refinements (6 digits):** [333111 — Farm Machinery and Equipment Manufacturing](https://www.census.gov/naics/?input=333111&year=2022&details=333111)

**Decision / limits:** Farm machinery manufacture, not farming.

##### 20106020 — Industrial Machinery & Supplies & Components

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33324 — Industrial Machinery Manufacturing](https://www.census.gov/naics/?input=33324&year=2022&details=33324); [33341 — Ventilation, Heating, Air-Conditioning, and Commercial Refrigeration Equipment Manufacturing](https://www.census.gov/naics/?input=33341&year=2022&details=33341); [33351 — Metalworking Machinery Manufacturing](https://www.census.gov/naics/?input=33351&year=2022&details=33351); [33391 — Pump and Compressor Manufacturing](https://www.census.gov/naics/?input=33391&year=2022&details=33391); [33392 — Material Handling Equipment Manufacturing](https://www.census.gov/naics/?input=33392&year=2022&details=33392); [33399 — All Other General Purpose Machinery Manufacturing](https://www.census.gov/naics/?input=33399&year=2022&details=33399)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Industrial machinery portfolio; exclusions depend on the equipment's use and GICS business focus.

#### 201070 — Trading Companies & Distributors

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4235 — Metal and Mineral (except Petroleum) Merchant Wholesalers](https://www.census.gov/naics/?input=4235&year=2022&details=4235); [4238 — Machinery, Equipment, and Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=4238&year=2022&details=4238); [5324 — Commercial and Industrial Machinery and Equipment Rental and Leasing](https://www.census.gov/naics/?input=5324&year=2022&details=5324)

##### 20107010 — Trading Companies & Distributors

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [42351 — Metal Service Centers and Other Metal Merchant Wholesalers](https://www.census.gov/naics/?input=42351&year=2022&details=42351); [42352 — Coal and Other Mineral and Ore Merchant Wholesalers](https://www.census.gov/naics/?input=42352&year=2022&details=42352); [42381 — Construction and Mining (except Oil Well) Machinery and Equipment Merchant Wholesalers](https://www.census.gov/naics/?input=42381&year=2022&details=42381); [42382 — Farm and Garden Machinery and Equipment Merchant Wholesalers](https://www.census.gov/naics/?input=42382&year=2022&details=42382); [42383 — Industrial Machinery and Equipment Merchant Wholesalers](https://www.census.gov/naics/?input=42383&year=2022&details=42383); [42384 — Industrial Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=42384&year=2022&details=42384); [42385 — Service Establishment Equipment and Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=42385&year=2022&details=42385); [42386 — Transportation Equipment and Supplies (except Motor Vehicle) Merchant Wholesalers](https://www.census.gov/naics/?input=42386&year=2022&details=42386); [53241 — Construction, Transportation, Mining, and Forestry Machinery and Equipment Rental and Leasing](https://www.census.gov/naics/?input=53241&year=2022&details=53241); [53249 — Other Commercial and Industrial Machinery and Equipment Rental and Leasing](https://www.census.gov/naics/?input=53249&year=2022&details=53249)

**Selected U.S. refinements (6 digits):** [532412 — Construction, Mining, and Forestry Machinery and Equipment Rental and Leasing](https://www.census.gov/naics/?input=532412&year=2022&details=532412); [532490 — Other Commercial and Industrial Machinery and Equipment Rental and Leasing](https://www.census.gov/naics/?input=532490&year=2022&details=532490)

**Decision / limits:** Industrial distribution and equipment rental; not every wholesale or rental activity belongs here.

### 2020 — Commercial & Professional Services

**GICS level:** Industry group, 4 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [323 — Printing and Related Support Activities](https://www.census.gov/naics/?input=323&year=2022&details=323); [339 — Miscellaneous Manufacturing](https://www.census.gov/naics/?input=339&year=2022&details=339); [423 — Merchant Wholesalers, Durable Goods](https://www.census.gov/naics/?input=423&year=2022&details=423); [424 — Merchant Wholesalers, Nondurable Goods](https://www.census.gov/naics/?input=424&year=2022&details=424); [493 — Warehousing and Storage](https://www.census.gov/naics/?input=493&year=2022&details=493); [518 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=518&year=2022&details=518); [532 — Rental and Leasing Services](https://www.census.gov/naics/?input=532&year=2022&details=532); [541 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=541&year=2022&details=541); [561 — Administrative and Support Services](https://www.census.gov/naics/?input=561&year=2022&details=561); [562 — Waste Management and Remediation Services](https://www.census.gov/naics/?input=562&year=2022&details=562); [722 — Food Services and Drinking Places](https://www.census.gov/naics/?input=722&year=2022&details=722); [811 — Repair and Maintenance](https://www.census.gov/naics/?input=811&year=2022&details=811); [812 — Personal and Laundry Services](https://www.census.gov/naics/?input=812&year=2022&details=812)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 202010 — Commercial Services & Supplies

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3231 — Printing and Related Support Activities](https://www.census.gov/naics/?input=3231&year=2022&details=3231); [3399 — Other Miscellaneous Manufacturing](https://www.census.gov/naics/?input=3399&year=2022&details=3399); [4234 — Professional and Commercial Equipment and Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=4234&year=2022&details=4234); [4241 — Paper and Paper Product Merchant Wholesalers](https://www.census.gov/naics/?input=4241&year=2022&details=4241); [4931 — Warehousing and Storage](https://www.census.gov/naics/?input=4931&year=2022&details=4931); [5324 — Commercial and Industrial Machinery and Equipment Rental and Leasing](https://www.census.gov/naics/?input=5324&year=2022&details=5324); [5611 — Office Administrative Services](https://www.census.gov/naics/?input=5611&year=2022&details=5611); [5612 — Facilities Support Services](https://www.census.gov/naics/?input=5612&year=2022&details=5612); [5614 — Business Support Services](https://www.census.gov/naics/?input=5614&year=2022&details=5614); [5616 — Investigation and Security Services](https://www.census.gov/naics/?input=5616&year=2022&details=5616); [5617 — Services to Buildings and Dwellings](https://www.census.gov/naics/?input=5617&year=2022&details=5617); [5619 — Other Support Services](https://www.census.gov/naics/?input=5619&year=2022&details=5619); [5621 — Waste Collection](https://www.census.gov/naics/?input=5621&year=2022&details=5621); [5622 — Waste Treatment and Disposal](https://www.census.gov/naics/?input=5622&year=2022&details=5622); [5629 — Remediation and Other Waste Management Services](https://www.census.gov/naics/?input=5629&year=2022&details=5629); [7223 — Special Food Services](https://www.census.gov/naics/?input=7223&year=2022&details=7223); [8113 — Commercial and Industrial Machinery and Equipment (except Automotive and Electronic) Repair and Maintenance](https://www.census.gov/naics/?input=8113&year=2022&details=8113); [8123 — Drycleaning and Laundry Services](https://www.census.gov/naics/?input=8123&year=2022&details=8123)

##### 20201010 — Commercial Printing

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [32311 — Printing](https://www.census.gov/naics/?input=32311&year=2022&details=32311); [32312 — Support Activities for Printing](https://www.census.gov/naics/?input=32312&year=2022&details=32312)

**Selected U.S. refinements (6 digits):** [323111 — Commercial Printing (except Screen and Books)](https://www.census.gov/naics/?input=323111&year=2022&details=323111); [323113 — Commercial Screen Printing](https://www.census.gov/naics/?input=323113&year=2022&details=323113); [323117 — Books Printing](https://www.census.gov/naics/?input=323117&year=2022&details=323117); [323120 — Support Activities for Printing](https://www.census.gov/naics/?input=323120&year=2022&details=323120)

**Decision / limits:** Printing and related support; publishing is a different activity.

##### 20201050 — Environmental & Facilities Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [56121 — Facilities Support Services](https://www.census.gov/naics/?input=56121&year=2022&details=56121); [56171 — Exterminating and Pest Control Services](https://www.census.gov/naics/?input=56171&year=2022&details=56171); [56172 — Janitorial Services](https://www.census.gov/naics/?input=56172&year=2022&details=56172); [56173 — Landscaping Services](https://www.census.gov/naics/?input=56173&year=2022&details=56173); [56174 — Carpet and Upholstery Cleaning Services](https://www.census.gov/naics/?input=56174&year=2022&details=56174); [56179 — Other Services to Buildings and Dwellings](https://www.census.gov/naics/?input=56179&year=2022&details=56179); [56211 — Waste Collection](https://www.census.gov/naics/?input=56211&year=2022&details=56211); [56221 — Waste Treatment and Disposal](https://www.census.gov/naics/?input=56221&year=2022&details=56221); [56291 — Remediation Services](https://www.census.gov/naics/?input=56291&year=2022&details=56291); [56292 — Materials Recovery Facilities](https://www.census.gov/naics/?input=56292&year=2022&details=56292); [56299 — All Other Waste Management Services](https://www.census.gov/naics/?input=56299&year=2022&details=56299)

**Selected U.S. refinements (6 digits):** [561210 — Facilities Support Services](https://www.census.gov/naics/?input=561210&year=2022&details=561210)

**Decision / limits:** Waste and facilities activities span NAICS groups; environmental consulting alone requires 541620.

##### 20201060 — Office Services & Supplies

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33994 — Office Supplies (except Paper) Manufacturing](https://www.census.gov/naics/?input=33994&year=2022&details=33994); [42342 — Office Equipment Merchant Wholesalers](https://www.census.gov/naics/?input=42342&year=2022&details=42342); [42412 — Stationery and Office Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=42412&year=2022&details=42412); [53242 — Office Machinery and Equipment Rental and Leasing](https://www.census.gov/naics/?input=53242&year=2022&details=53242); [56143 — Business Service Centers](https://www.census.gov/naics/?input=56143&year=2022&details=56143)

**Selected U.S. refinements (6 digits):** [339940 — Office Supplies (except Paper) Manufacturing](https://www.census.gov/naics/?input=339940&year=2022&details=339940); [423420 — Office Equipment Merchant Wholesalers](https://www.census.gov/naics/?input=423420&year=2022&details=423420); [424120 — Stationery and Office Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=424120&year=2022&details=424120); [532420 — Office Machinery and Equipment Rental and Leasing](https://www.census.gov/naics/?input=532420&year=2022&details=532420); [561439 — Other Business Service Centers (including Copy Shops)](https://www.census.gov/naics/?input=561439&year=2022&details=561439)

**Decision / limits:** Office supplies/equipment manufacture, distribution, rental and business-center services; exclude businesses primarily classified as specialty retailers.

##### 20201070 — Diversified Support Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [49311 — General Warehousing and Storage](https://www.census.gov/naics/?input=49311&year=2022&details=49311); [49312 — Refrigerated Warehousing and Storage](https://www.census.gov/naics/?input=49312&year=2022&details=49312); [49313 — Farm Product Warehousing and Storage](https://www.census.gov/naics/?input=49313&year=2022&details=49313); [49319 — Other Warehousing and Storage](https://www.census.gov/naics/?input=49319&year=2022&details=49319); [56111 — Office Administrative Services](https://www.census.gov/naics/?input=56111&year=2022&details=56111); [56141 — Document Preparation Services](https://www.census.gov/naics/?input=56141&year=2022&details=56141); [56142 — Telephone Call Centers](https://www.census.gov/naics/?input=56142&year=2022&details=56142); [56143 — Business Service Centers](https://www.census.gov/naics/?input=56143&year=2022&details=56143); [56144 — Collection Agencies](https://www.census.gov/naics/?input=56144&year=2022&details=56144); [56145 — Credit Bureaus](https://www.census.gov/naics/?input=56145&year=2022&details=56145); [56149 — Other Business Support Services](https://www.census.gov/naics/?input=56149&year=2022&details=56149); [56172 — Janitorial Services](https://www.census.gov/naics/?input=56172&year=2022&details=56172); [56191 — Packaging and Labeling Services](https://www.census.gov/naics/?input=56191&year=2022&details=56191); [56192 — Convention and Trade Show Organizers](https://www.census.gov/naics/?input=56192&year=2022&details=56192); [56199 — All Other Support Services](https://www.census.gov/naics/?input=56199&year=2022&details=56199); [72231 — Food Service Contractors](https://www.census.gov/naics/?input=72231&year=2022&details=72231); [81131 — Commercial and Industrial Machinery and Equipment (except Automotive and Electronic) Repair and Maintenance](https://www.census.gov/naics/?input=81131&year=2022&details=81131); [81233 — Linen and Uniform Supply](https://www.census.gov/naics/?input=81233&year=2022&details=81233)

**Selected U.S. refinements (6 digits):** [561110 — Office Administrative Services](https://www.census.gov/naics/?input=561110&year=2022&details=561110); [561720 — Janitorial Services](https://www.census.gov/naics/?input=561720&year=2022&details=561720); [722310 — Food Service Contractors](https://www.census.gov/naics/?input=722310&year=2022&details=722310); [812331 — Linen Supply](https://www.census.gov/naics/?input=812331&year=2022&details=812331)

**Decision / limits:** Labor-oriented business support, document storage, maintenance, uniform rental and contract catering; portfolios and overlaps require review.

##### 20201080 — Security & Alarm Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [56161 — Investigation, Guard, and Armored Car Services](https://www.census.gov/naics/?input=56161&year=2022&details=56161); [56162 — Security Systems Services](https://www.census.gov/naics/?input=56162&year=2022&details=56162)

**Selected U.S. refinements (6 digits):** [561611 — Investigation and Personal Background Check Services](https://www.census.gov/naics/?input=561611&year=2022&details=561611); [561612 — Security Guards and Patrol Services](https://www.census.gov/naics/?input=561612&year=2022&details=561612); [561613 — Armored Car Services](https://www.census.gov/naics/?input=561613&year=2022&details=561613); [561621 — Security Systems Services (except Locksmiths)](https://www.census.gov/naics/?input=561621&year=2022&details=561621)

**Decision / limits:** Investigation, security guards, armored transport and security systems services.

#### 202020 — Professional Services

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5182 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=5182&year=2022&details=5182); [5412 — Accounting, Tax Preparation, Bookkeeping, and Payroll Services](https://www.census.gov/naics/?input=5412&year=2022&details=5412); [5413 — Architectural, Engineering, and Related Services](https://www.census.gov/naics/?input=5413&year=2022&details=5413); [5416 — Management, Scientific, and Technical Consulting Services](https://www.census.gov/naics/?input=5416&year=2022&details=5416); [5417 — Scientific Research and Development Services](https://www.census.gov/naics/?input=5417&year=2022&details=5417); [5419 — Other Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=5419&year=2022&details=5419); [5613 — Employment Services](https://www.census.gov/naics/?input=5613&year=2022&details=5613); [5614 — Business Support Services](https://www.census.gov/naics/?input=5614&year=2022&details=5614)

##### 20202010 — Human Resource & Employment Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [54161 — Management Consulting Services](https://www.census.gov/naics/?input=54161&year=2022&details=54161); [56131 — Employment Placement Agencies and Executive Search Services](https://www.census.gov/naics/?input=56131&year=2022&details=56131); [56132 — Temporary Help Services](https://www.census.gov/naics/?input=56132&year=2022&details=56132); [56133 — Professional Employer Organizations](https://www.census.gov/naics/?input=56133&year=2022&details=56133)

**Selected U.S. refinements (6 digits):** [541612 — Human Resources Consulting Services](https://www.census.gov/naics/?input=541612&year=2022&details=541612); [561311 — Employment Placement Agencies](https://www.census.gov/naics/?input=561311&year=2022&details=561311); [561312 — Executive Search Services](https://www.census.gov/naics/?input=561312&year=2022&details=561312); [561320 — Temporary Help Services](https://www.census.gov/naics/?input=561320&year=2022&details=561320); [561330 — Professional Employer Organizations](https://www.census.gov/naics/?input=561330&year=2022&details=561330)

**Decision / limits:** Placement, staffing, employer organizations and HR consulting.

##### 20202020 — Research & Consulting Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [54138 — Testing Laboratories and Services](https://www.census.gov/naics/?input=54138&year=2022&details=54138); [54161 — Management Consulting Services](https://www.census.gov/naics/?input=54161&year=2022&details=54161); [54162 — Environmental Consulting Services](https://www.census.gov/naics/?input=54162&year=2022&details=54162); [54169 — Other Scientific and Technical Consulting Services](https://www.census.gov/naics/?input=54169&year=2022&details=54169); [54171 — Research and Development in the Physical, Engineering, and Life Sciences](https://www.census.gov/naics/?input=54171&year=2022&details=54171); [54172 — Research and Development in the Social Sciences and Humanities](https://www.census.gov/naics/?input=54172&year=2022&details=54172); [54191 — Marketing Research and Public Opinion Polling](https://www.census.gov/naics/?input=54191&year=2022&details=54191)

**Selected U.S. refinements (6 digits):** [541380 — Testing Laboratories and Services](https://www.census.gov/naics/?input=541380&year=2022&details=541380); [541910 — Marketing Research and Public Opinion Polling](https://www.census.gov/naics/?input=541910&year=2022&details=541910)

**Decision / limits:** Research, testing and consulting; exclude IT consulting and life-science specialists where assigned elsewhere.

##### 20202030 — Data Processing & Outsourced Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51821 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=51821&year=2022&details=51821); [54121 — Accounting, Tax Preparation, Bookkeeping, and Payroll Services](https://www.census.gov/naics/?input=54121&year=2022&details=54121); [56141 — Document Preparation Services](https://www.census.gov/naics/?input=56141&year=2022&details=56141); [56142 — Telephone Call Centers](https://www.census.gov/naics/?input=56142&year=2022&details=56142); [56143 — Business Service Centers](https://www.census.gov/naics/?input=56143&year=2022&details=56143); [56144 — Collection Agencies](https://www.census.gov/naics/?input=56144&year=2022&details=56144); [56145 — Credit Bureaus](https://www.census.gov/naics/?input=56145&year=2022&details=56145); [56149 — Other Business Support Services](https://www.census.gov/naics/?input=56149&year=2022&details=56149)

**Selected U.S. refinements (6 digits):** [518210 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=518210&year=2022&details=518210); [541214 — Payroll Services](https://www.census.gov/naics/?input=541214&year=2022&details=541214); [561422 — Telemarketing Bureaus and Other Contact Centers](https://www.census.gov/naics/?input=561422&year=2022&details=561422)

**Decision / limits:** Processing, payroll and outsourced operations; infrastructure hosting can instead map to IT Services.

### 2030 — Transportation

**GICS level:** Industry group, 4 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [481 — Air Transportation](https://www.census.gov/naics/?input=481&year=2022&details=481); [482 — Rail Transportation](https://www.census.gov/naics/?input=482&year=2022&details=482); [483 — Water Transportation](https://www.census.gov/naics/?input=483&year=2022&details=483); [484 — Truck Transportation](https://www.census.gov/naics/?input=484&year=2022&details=484); [485 — Transit and Ground Passenger Transportation](https://www.census.gov/naics/?input=485&year=2022&details=485); [488 — Support Activities for Transportation](https://www.census.gov/naics/?input=488&year=2022&details=488); [492 — Couriers and Messengers](https://www.census.gov/naics/?input=492&year=2022&details=492)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 203010 — Air Freight & Logistics

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4811 — Scheduled Air Transportation](https://www.census.gov/naics/?input=4811&year=2022&details=4811); [4812 — Nonscheduled Air Transportation](https://www.census.gov/naics/?input=4812&year=2022&details=4812); [4885 — Freight Transportation Arrangement](https://www.census.gov/naics/?input=4885&year=2022&details=4885); [4921 — Couriers and Express Delivery Services](https://www.census.gov/naics/?input=4921&year=2022&details=4921); [4922 — Local Messengers and Local Delivery](https://www.census.gov/naics/?input=4922&year=2022&details=4922)

##### 20301010 — Air Freight & Logistics

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [48111 — Scheduled Air Transportation](https://www.census.gov/naics/?input=48111&year=2022&details=48111); [48121 — Nonscheduled Air Transportation](https://www.census.gov/naics/?input=48121&year=2022&details=48121); [48851 — Freight Transportation Arrangement](https://www.census.gov/naics/?input=48851&year=2022&details=48851); [49211 — Couriers and Express Delivery Services](https://www.census.gov/naics/?input=49211&year=2022&details=49211); [49221 — Local Messengers and Local Delivery](https://www.census.gov/naics/?input=49221&year=2022&details=49221)

**Selected U.S. refinements (6 digits):** [481112 — Scheduled Freight Air Transportation](https://www.census.gov/naics/?input=481112&year=2022&details=481112); [481212 — Nonscheduled Chartered Freight Air Transportation](https://www.census.gov/naics/?input=481212&year=2022&details=481212); [488510 — Freight Transportation Arrangement](https://www.census.gov/naics/?input=488510&year=2022&details=488510); [492110 — Couriers and Express Delivery Services](https://www.census.gov/naics/?input=492110&year=2022&details=492110); [492210 — Local Messengers and Local Delivery](https://www.census.gov/naics/?input=492210&year=2022&details=492210)

**Decision / limits:** Air cargo, couriers and freight arrangement; some freight arrangers serve other modes.

#### 203020 — Passenger Airlines

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4811 — Scheduled Air Transportation](https://www.census.gov/naics/?input=4811&year=2022&details=4811); [4812 — Nonscheduled Air Transportation](https://www.census.gov/naics/?input=4812&year=2022&details=4812)

##### 20302010 — Passenger Airlines

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [48111 — Scheduled Air Transportation](https://www.census.gov/naics/?input=48111&year=2022&details=48111); [48121 — Nonscheduled Air Transportation](https://www.census.gov/naics/?input=48121&year=2022&details=48121)

**Selected U.S. refinements (6 digits):** [481111 — Scheduled Passenger Air Transportation](https://www.census.gov/naics/?input=481111&year=2022&details=481111); [481211 — Nonscheduled Chartered Passenger Air Transportation](https://www.census.gov/naics/?input=481211&year=2022&details=481211)

**Decision / limits:** Scheduled and nonscheduled passenger air transport.

#### 203030 — Marine Transportation

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4831 — Deep Sea, Coastal, and Great Lakes Water Transportation](https://www.census.gov/naics/?input=4831&year=2022&details=4831); [4832 — Inland Water Transportation](https://www.census.gov/naics/?input=4832&year=2022&details=4832)

##### 20303010 — Marine Transportation

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [48311 — Deep Sea, Coastal, and Great Lakes Water Transportation](https://www.census.gov/naics/?input=48311&year=2022&details=48311); [48321 — Inland Water Transportation](https://www.census.gov/naics/?input=48321&year=2022&details=48321)

**Selected U.S. refinements (6 digits):** [483111 — Deep Sea Freight Transportation](https://www.census.gov/naics/?input=483111&year=2022&details=483111); [483113 — Coastal and Great Lakes Freight Transportation](https://www.census.gov/naics/?input=483113&year=2022&details=483113); [483211 — Inland Water Freight Transportation](https://www.census.gov/naics/?input=483211&year=2022&details=483211)

**Decision / limits:** Freight water transportation; passenger cruise businesses are treated separately.

#### 203040 — Ground Transportation

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4821 — Rail Transportation](https://www.census.gov/naics/?input=4821&year=2022&details=4821); [4841 — General Freight Trucking](https://www.census.gov/naics/?input=4841&year=2022&details=4841); [4842 — Specialized Freight Trucking](https://www.census.gov/naics/?input=4842&year=2022&details=4842); [4851 — Urban Transit Systems](https://www.census.gov/naics/?input=4851&year=2022&details=4851); [4852 — Interurban and Rural Bus Transportation](https://www.census.gov/naics/?input=4852&year=2022&details=4852); [4853 — Taxi and Limousine Service](https://www.census.gov/naics/?input=4853&year=2022&details=4853); [4854 — School and Employee Bus Transportation](https://www.census.gov/naics/?input=4854&year=2022&details=4854); [4855 — Charter Bus Industry](https://www.census.gov/naics/?input=4855&year=2022&details=4855); [4859 — Other Transit and Ground Passenger Transportation](https://www.census.gov/naics/?input=4859&year=2022&details=4859)

##### 20304010 — Rail Transportation

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [48211 — Rail Transportation](https://www.census.gov/naics/?input=48211&year=2022&details=48211)

**Selected U.S. refinements (6 digits):** [482111 — Line-Haul Railroads](https://www.census.gov/naics/?input=482111&year=2022&details=482111); [482112 — Short Line Railroads](https://www.census.gov/naics/?input=482112&year=2022&details=482112)

**Decision / limits:** Rail transport operators, not railway construction.

##### 20304030 — Cargo Ground Transportation

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [48411 — General Freight Trucking, Local](https://www.census.gov/naics/?input=48411&year=2022&details=48411); [48412 — General Freight Trucking, Long-Distance](https://www.census.gov/naics/?input=48412&year=2022&details=48412); [48421 — Used Household and Office Goods Moving](https://www.census.gov/naics/?input=48421&year=2022&details=48421); [48422 — Specialized Freight (except Used Goods) Trucking, Local](https://www.census.gov/naics/?input=48422&year=2022&details=48422); [48423 — Specialized Freight (except Used Goods) Trucking, Long-Distance](https://www.census.gov/naics/?input=48423&year=2022&details=48423)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** General and specialized trucking.

##### 20304040 — Passenger Ground Transportation

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [48511 — Urban Transit Systems](https://www.census.gov/naics/?input=48511&year=2022&details=48511); [48521 — Interurban and Rural Bus Transportation](https://www.census.gov/naics/?input=48521&year=2022&details=48521); [48531 — Taxi and Ridesharing Services](https://www.census.gov/naics/?input=48531&year=2022&details=48531); [48532 — Limousine Service](https://www.census.gov/naics/?input=48532&year=2022&details=48532); [48541 — School and Employee Bus Transportation](https://www.census.gov/naics/?input=48541&year=2022&details=48541); [48551 — Charter Bus Industry](https://www.census.gov/naics/?input=48551&year=2022&details=48551); [48599 — Other Transit and Ground Passenger Transportation](https://www.census.gov/naics/?input=48599&year=2022&details=48599)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Passenger ground transport; platform-only intermediaries need activity review.

#### 203050 — Transportation Infrastructure

**GICS level:** Industry, 6 digits. [GICS structure, p. 7](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=7)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4881 — Support Activities for Air Transportation](https://www.census.gov/naics/?input=4881&year=2022&details=4881); [4882 — Support Activities for Rail Transportation](https://www.census.gov/naics/?input=4882&year=2022&details=4882); [4883 — Support Activities for Water Transportation](https://www.census.gov/naics/?input=4883&year=2022&details=4883); [4884 — Support Activities for Road Transportation](https://www.census.gov/naics/?input=4884&year=2022&details=4884)

##### 20305010 — Airport Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [48811 — Airport Operations](https://www.census.gov/naics/?input=48811&year=2022&details=48811)

**Selected U.S. refinements (6 digits):** [488111 — Air Traffic Control](https://www.census.gov/naics/?input=488111&year=2022&details=488111); [488119 — Other Airport Operations](https://www.census.gov/naics/?input=488119&year=2022&details=488119)

**Decision / limits:** Airport operation and other air-transport support.

##### 20305020 — Highways & Railtracks

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [48821 — Support Activities for Rail Transportation](https://www.census.gov/naics/?input=48821&year=2022&details=48821); [48849 — Other Support Activities for Road Transportation](https://www.census.gov/naics/?input=48849&year=2022&details=48849)

**Selected U.S. refinements (6 digits):** [488210 — Support Activities for Rail Transportation](https://www.census.gov/naics/?input=488210&year=2022&details=488210); [488490 — Other Support Activities for Road Transportation](https://www.census.gov/naics/?input=488490&year=2022&details=488490)

**Decision / limits:** Rail and road operating/support activities; toll-road assets and operators need individual review. Do not substitute construction.

##### 20305030 — Marine Ports & Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [48831 — Port and Harbor Operations](https://www.census.gov/naics/?input=48831&year=2022&details=48831); [48832 — Marine Cargo Handling](https://www.census.gov/naics/?input=48832&year=2022&details=48832); [48833 — Navigational Services to Shipping](https://www.census.gov/naics/?input=48833&year=2022&details=48833); [48839 — Other Support Activities for Water Transportation](https://www.census.gov/naics/?input=48839&year=2022&details=48839)

**Selected U.S. refinements (6 digits):** [488310 — Port and Harbor Operations](https://www.census.gov/naics/?input=488310&year=2022&details=488310); [488320 — Marine Cargo Handling](https://www.census.gov/naics/?input=488320&year=2022&details=488320); [488330 — Navigational Services to Shipping](https://www.census.gov/naics/?input=488330&year=2022&details=488330); [488390 — Other Support Activities for Water Transportation](https://www.census.gov/naics/?input=488390&year=2022&details=488390)

**Decision / limits:** Ports, cargo handling and water-transport support.

<a id="gics-25"></a>

## 25 — Consumer Discretionary

**GICS level:** Sector, 2 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Sector, 2 digits. **Fit: R.** [23 — Construction](https://www.census.gov/naics/?input=23&year=2022&details=23); [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [44-45 — Retail Trade](https://www.census.gov/naics/?input=44-45&year=2022&details=44-45); [48-49 — Transportation and Warehousing](https://www.census.gov/naics/?input=48-49&year=2022&details=48-49); [61 — Educational Services](https://www.census.gov/naics/?input=61&year=2022&details=61); [71 — Arts, Entertainment, and Recreation](https://www.census.gov/naics/?input=71&year=2022&details=71); [72 — Accommodation and Food Services](https://www.census.gov/naics/?input=72&year=2022&details=72); [81 — Other Services (except Public Administration)](https://www.census.gov/naics/?input=81&year=2022&details=81)

**Sector decision:** Consumer demand links manufacturing, retail, travel and personal services. NAICS separates these processes; no single consumer-discretionary sector exists.

### 2510 — Automobiles & Components

**GICS level:** Industry group, 4 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [326 — Plastics and Rubber Products Manufacturing](https://www.census.gov/naics/?input=326&year=2022&details=326); [336 — Transportation Equipment Manufacturing](https://www.census.gov/naics/?input=336&year=2022&details=336)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 251010 — Automobile Components

**GICS level:** Industry, 6 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3262 — Rubber Product Manufacturing](https://www.census.gov/naics/?input=3262&year=2022&details=3262); [3363 — Motor Vehicle Parts Manufacturing](https://www.census.gov/naics/?input=3363&year=2022&details=3363)

##### 25101010 — Automotive Parts & Equipment

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [33631 — Motor Vehicle Gasoline Engine and Engine Parts Manufacturing](https://www.census.gov/naics/?input=33631&year=2022&details=33631); [33632 — Motor Vehicle Electrical and Electronic Equipment Manufacturing](https://www.census.gov/naics/?input=33632&year=2022&details=33632); [33633 — Motor Vehicle Steering and Suspension Components (except Spring) Manufacturing](https://www.census.gov/naics/?input=33633&year=2022&details=33633); [33634 — Motor Vehicle Brake System Manufacturing](https://www.census.gov/naics/?input=33634&year=2022&details=33634); [33635 — Motor Vehicle Transmission and Power Train Parts Manufacturing](https://www.census.gov/naics/?input=33635&year=2022&details=33635); [33636 — Motor Vehicle Seating and Interior Trim Manufacturing](https://www.census.gov/naics/?input=33636&year=2022&details=33636); [33637 — Motor Vehicle Metal Stamping](https://www.census.gov/naics/?input=33637&year=2022&details=33637); [33639 — Other Motor Vehicle Parts Manufacturing](https://www.census.gov/naics/?input=33639&year=2022&details=33639)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Motor vehicle parts manufacturing; specific component scope is product-dependent.

##### 25101020 — Tires & Rubber

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [32621 — Tire Manufacturing](https://www.census.gov/naics/?input=32621&year=2022&details=32621)

**Selected U.S. refinements (6 digits):** [326211 — Tire Manufacturing (except Retreading)](https://www.census.gov/naics/?input=326211&year=2022&details=326211); [326212 — Tire Retreading](https://www.census.gov/naics/?input=326212&year=2022&details=326212)

**Decision / limits:** Tire manufacture and retreading; rubber products beyond tires need separate review.

#### 251020 — Automobiles

**GICS level:** Industry, 6 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3361 — Motor Vehicle Manufacturing](https://www.census.gov/naics/?input=3361&year=2022&details=3361); [3369 — Other Transportation Equipment Manufacturing](https://www.census.gov/naics/?input=3369&year=2022&details=3369)

##### 25102010 — Automobile Manufacturers

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [33611 — Automobile and Light Duty Motor Vehicle Manufacturing](https://www.census.gov/naics/?input=33611&year=2022&details=33611)

**Selected U.S. refinements (6 digits):** [336110 — Automobile and Light Duty Motor Vehicle Manufacturing](https://www.census.gov/naics/?input=336110&year=2022&details=336110)

**Decision / limits:** Automobile/light-duty motor vehicle manufacturing; heavy-duty truck specialists map to the Industrials heavy machinery category.

##### 25102020 — Motorcycle Manufacturers

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33699 — Other Transportation Equipment Manufacturing](https://www.census.gov/naics/?input=33699&year=2022&details=33699)

**Selected U.S. refinements (6 digits):** [336991 — Motorcycle, Bicycle, and Parts Manufacturing](https://www.census.gov/naics/?input=336991&year=2022&details=336991)

**Decision / limits:** NAICS combines motorcycles with bicycles and parts; filter motorcycle activity.

### 2520 — Consumer Durables & Apparel

**GICS level:** Industry group, 4 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [236 — Construction of Buildings](https://www.census.gov/naics/?input=236&year=2022&details=236); [313 — Textile Mills](https://www.census.gov/naics/?input=313&year=2022&details=313); [314 — Textile Product Mills](https://www.census.gov/naics/?input=314&year=2022&details=314); [315 — Apparel Manufacturing](https://www.census.gov/naics/?input=315&year=2022&details=315); [316 — Leather and Allied Product Manufacturing](https://www.census.gov/naics/?input=316&year=2022&details=316); [327 — Nonmetallic Mineral Product Manufacturing](https://www.census.gov/naics/?input=327&year=2022&details=327); [332 — Fabricated Metal Product Manufacturing](https://www.census.gov/naics/?input=332&year=2022&details=332); [334 — Computer and Electronic Product Manufacturing](https://www.census.gov/naics/?input=334&year=2022&details=334); [335 — Electrical Equipment, Appliance, and Component Manufacturing](https://www.census.gov/naics/?input=335&year=2022&details=335); [336 — Transportation Equipment Manufacturing](https://www.census.gov/naics/?input=336&year=2022&details=336); [337 — Furniture and Related Product Manufacturing](https://www.census.gov/naics/?input=337&year=2022&details=337); [339 — Miscellaneous Manufacturing](https://www.census.gov/naics/?input=339&year=2022&details=339)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 252010 — Household Durables

**GICS level:** Industry, 6 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2361 — Residential Building Construction](https://www.census.gov/naics/?input=2361&year=2022&details=2361); [3271 — Clay Product and Refractory Manufacturing](https://www.census.gov/naics/?input=3271&year=2022&details=3271); [3322 — Cutlery and Handtool Manufacturing](https://www.census.gov/naics/?input=3322&year=2022&details=3322); [3343 — Audio and Video Equipment Manufacturing](https://www.census.gov/naics/?input=3343&year=2022&details=3343); [3352 — Household Appliance Manufacturing](https://www.census.gov/naics/?input=3352&year=2022&details=3352); [3371 — Household and Institutional Furniture and Kitchen Cabinet Manufacturing](https://www.census.gov/naics/?input=3371&year=2022&details=3371); [3372 — Office Furniture (including Fixtures) Manufacturing](https://www.census.gov/naics/?input=3372&year=2022&details=3372); [3399 — Other Miscellaneous Manufacturing](https://www.census.gov/naics/?input=3399&year=2022&details=3399)

##### 25201010 — Consumer Electronics

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33431 — Audio and Video Equipment Manufacturing](https://www.census.gov/naics/?input=33431&year=2022&details=33431)

**Selected U.S. refinements (6 digits):** [334310 — Audio and Video Equipment Manufacturing](https://www.census.gov/naics/?input=334310&year=2022&details=334310)

**Decision / limits:** Consumer audio/video equipment; other consumer electronics can require additional product codes.

##### 25201020 — Home Furnishings

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33711 — Wood Kitchen Cabinet and Countertop Manufacturing](https://www.census.gov/naics/?input=33711&year=2022&details=33711); [33712 — Household and Institutional Furniture Manufacturing](https://www.census.gov/naics/?input=33712&year=2022&details=33712); [33721 — Office Furniture (including Fixtures) Manufacturing](https://www.census.gov/naics/?input=33721&year=2022&details=33721)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Furniture and related products; office furniture is broader than household furnishing.

##### 25201030 — Homebuilding

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [23611 — Residential Building Construction](https://www.census.gov/naics/?input=23611&year=2022&details=23611)

**Selected U.S. refinements (6 digits):** [236115 — New Single-Family Housing Construction (except For-Sale Builders)](https://www.census.gov/naics/?input=236115&year=2022&details=236115); [236116 — New Multifamily Housing Construction (except For-Sale Builders)](https://www.census.gov/naics/?input=236116&year=2022&details=236116); [236117 — New Housing For-Sale Builders](https://www.census.gov/naics/?input=236117&year=2022&details=236117); [236118 — Residential Remodelers](https://www.census.gov/naics/?input=236118&year=2022&details=236118)

**Decision / limits:** Residential builders and remodelers; owned rental property is Real Estate instead.

##### 25201040 — Household Appliances

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [33521 — Small Electrical Appliance Manufacturing](https://www.census.gov/naics/?input=33521&year=2022&details=33521); [33522 — Major Household Appliance Manufacturing](https://www.census.gov/naics/?input=33522&year=2022&details=33522)

**Selected U.S. refinements (6 digits):** [335210 — Small Electrical Appliance Manufacturing](https://www.census.gov/naics/?input=335210&year=2022&details=335210); [335220 — Major Household Appliance Manufacturing](https://www.census.gov/naics/?input=335220&year=2022&details=335220)

**Decision / limits:** Small and major household appliance manufacture.

##### 25201050 — Housewares & Specialties

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32711 — Pottery, Ceramics, and Plumbing Fixture Manufacturing](https://www.census.gov/naics/?input=32711&year=2022&details=32711); [33221 — Cutlery and Handtool Manufacturing](https://www.census.gov/naics/?input=33221&year=2022&details=33221); [33999 — All Other Miscellaneous Manufacturing](https://www.census.gov/naics/?input=33999&year=2022&details=33999)

**Selected U.S. refinements (6 digits):** [327110 — Pottery, Ceramics, and Plumbing Fixture Manufacturing](https://www.census.gov/naics/?input=327110&year=2022&details=327110); [332215 — Metal Kitchen Cookware, Utensil, Cutlery, and Flatware (except Precious) Manufacturing](https://www.census.gov/naics/?input=332215&year=2022&details=332215); [339994 — Broom, Brush, and Mop Manufacturing](https://www.census.gov/naics/?input=339994&year=2022&details=339994)

**Decision / limits:** Representative housewares and specialty products; material-based NAICS categories do not align exactly.

#### 252020 — Leisure Products

**GICS level:** Industry, 6 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3369 — Other Transportation Equipment Manufacturing](https://www.census.gov/naics/?input=3369&year=2022&details=3369); [3399 — Other Miscellaneous Manufacturing](https://www.census.gov/naics/?input=3399&year=2022&details=3399)

##### 25202010 — Leisure Products

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33699 — Other Transportation Equipment Manufacturing](https://www.census.gov/naics/?input=33699&year=2022&details=33699); [33992 — Sporting and Athletic Goods Manufacturing](https://www.census.gov/naics/?input=33992&year=2022&details=33992); [33993 — Doll, Toy, and Game Manufacturing](https://www.census.gov/naics/?input=33993&year=2022&details=33993)

**Selected U.S. refinements (6 digits):** [336991 — Motorcycle, Bicycle, and Parts Manufacturing](https://www.census.gov/naics/?input=336991&year=2022&details=336991); [339920 — Sporting and Athletic Goods Manufacturing](https://www.census.gov/naics/?input=339920&year=2022&details=339920); [339930 — Doll, Toy, and Game Manufacturing](https://www.census.gov/naics/?input=339930&year=2022&details=339930)

**Decision / limits:** Sporting goods, toys/games and bicycles; exclude motorcycle activity from shared code.

#### 252030 — Textiles, Apparel & Luxury Goods

**GICS level:** Industry, 6 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3131 — Fiber, Yarn, and Thread Mills](https://www.census.gov/naics/?input=3131&year=2022&details=3131); [3132 — Fabric Mills](https://www.census.gov/naics/?input=3132&year=2022&details=3132); [3133 — Textile and Fabric Finishing and Fabric Coating Mills](https://www.census.gov/naics/?input=3133&year=2022&details=3133); [3141 — Textile Furnishings Mills](https://www.census.gov/naics/?input=3141&year=2022&details=3141); [3149 — Other Textile Product Mills](https://www.census.gov/naics/?input=3149&year=2022&details=3149); [3151 — Apparel Knitting Mills](https://www.census.gov/naics/?input=3151&year=2022&details=3151); [3152 — Cut and Sew Apparel Manufacturing](https://www.census.gov/naics/?input=3152&year=2022&details=3152); [3159 — Apparel Accessories and Other Apparel Manufacturing](https://www.census.gov/naics/?input=3159&year=2022&details=3159); [3162 — Footwear Manufacturing](https://www.census.gov/naics/?input=3162&year=2022&details=3162); [3169 — Other Leather and Allied Product Manufacturing](https://www.census.gov/naics/?input=3169&year=2022&details=3169); [3399 — Other Miscellaneous Manufacturing](https://www.census.gov/naics/?input=3399&year=2022&details=3399)

##### 25203010 — Apparel, Accessories & Luxury Goods

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [31512 — Apparel Knitting Mills](https://www.census.gov/naics/?input=31512&year=2022&details=31512); [31521 — Cut and Sew Apparel Contractors](https://www.census.gov/naics/?input=31521&year=2022&details=31521); [31525 — Cut and Sew Apparel Manufacturing (except Contractors)](https://www.census.gov/naics/?input=31525&year=2022&details=31525); [31599 — Apparel Accessories and Other Apparel Manufacturing](https://www.census.gov/naics/?input=31599&year=2022&details=31599); [31699 — Other Leather and Allied Product Manufacturing](https://www.census.gov/naics/?input=31699&year=2022&details=31699); [33991 — Jewelry and Silverware Manufacturing](https://www.census.gov/naics/?input=33991&year=2022&details=33991)

**Selected U.S. refinements (6 digits):** [316990 — Other Leather and Allied Product Manufacturing](https://www.census.gov/naics/?input=316990&year=2022&details=316990); [339910 — Jewelry and Silverware Manufacturing](https://www.census.gov/naics/?input=339910&year=2022&details=339910)

**Decision / limits:** Clothing, accessories, leather goods and jewelry; luxury positioning is not coded by NAICS.

##### 25203020 — Footwear

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [31621 — Footwear Manufacturing](https://www.census.gov/naics/?input=31621&year=2022&details=31621)

**Selected U.S. refinements (6 digits):** [316210 — Footwear Manufacturing](https://www.census.gov/naics/?input=316210&year=2022&details=316210)

**Decision / limits:** Footwear manufacturing.

##### 25203030 — Textiles

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [31311 — Fiber, Yarn, and Thread Mills](https://www.census.gov/naics/?input=31311&year=2022&details=31311); [31321 — Broadwoven Fabric Mills](https://www.census.gov/naics/?input=31321&year=2022&details=31321); [31322 — Narrow Fabric Mills and Schiffli Machine Embroidery](https://www.census.gov/naics/?input=31322&year=2022&details=31322); [31323 — Nonwoven Fabric Mills](https://www.census.gov/naics/?input=31323&year=2022&details=31323); [31324 — Knit Fabric Mills](https://www.census.gov/naics/?input=31324&year=2022&details=31324); [31331 — Textile and Fabric Finishing Mills](https://www.census.gov/naics/?input=31331&year=2022&details=31331); [31332 — Fabric Coating Mills](https://www.census.gov/naics/?input=31332&year=2022&details=31332); [31411 — Carpet and Rug Mills](https://www.census.gov/naics/?input=31411&year=2022&details=31411); [31412 — Curtain and Linen Mills](https://www.census.gov/naics/?input=31412&year=2022&details=31412); [31491 — Textile Bag and Canvas Mills](https://www.census.gov/naics/?input=31491&year=2022&details=31491); [31499 — All Other Textile Product Mills](https://www.census.gov/naics/?input=31499&year=2022&details=31499)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Textile mills and products; some furnishings overlap other consumer industries.

### 2530 — Consumer Services

**GICS level:** Industry group, 4 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [483 — Water Transportation](https://www.census.gov/naics/?input=483&year=2022&details=483); [611 — Educational Services](https://www.census.gov/naics/?input=611&year=2022&details=611); [713 — Amusement, Gambling, and Recreation Industries](https://www.census.gov/naics/?input=713&year=2022&details=713); [721 — Accommodation](https://www.census.gov/naics/?input=721&year=2022&details=721); [722 — Food Services and Drinking Places](https://www.census.gov/naics/?input=722&year=2022&details=722); [812 — Personal and Laundry Services](https://www.census.gov/naics/?input=812&year=2022&details=812)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 253010 — Hotels, Restaurants & Leisure

**GICS level:** Industry, 6 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4831 — Deep Sea, Coastal, and Great Lakes Water Transportation](https://www.census.gov/naics/?input=4831&year=2022&details=4831); [7131 — Amusement Parks and Arcades](https://www.census.gov/naics/?input=7131&year=2022&details=7131); [7132 — Gambling Industries](https://www.census.gov/naics/?input=7132&year=2022&details=7132); [7139 — Other Amusement and Recreation Industries](https://www.census.gov/naics/?input=7139&year=2022&details=7139); [7211 — Traveler Accommodation](https://www.census.gov/naics/?input=7211&year=2022&details=7211); [7223 — Special Food Services](https://www.census.gov/naics/?input=7223&year=2022&details=7223); [7224 — Drinking Places (Alcoholic Beverages)](https://www.census.gov/naics/?input=7224&year=2022&details=7224); [7225 — Restaurants and Other Eating Places](https://www.census.gov/naics/?input=7225&year=2022&details=7225)

##### 25301010 — Casinos & Gaming

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [71321 — Casinos (except Casino Hotels)](https://www.census.gov/naics/?input=71321&year=2022&details=71321); [71329 — Other Gambling Industries](https://www.census.gov/naics/?input=71329&year=2022&details=71329); [72112 — Casino Hotels](https://www.census.gov/naics/?input=72112&year=2022&details=72112)

**Selected U.S. refinements (6 digits):** [713210 — Casinos (except Casino Hotels)](https://www.census.gov/naics/?input=713210&year=2022&details=713210); [713290 — Other Gambling Industries](https://www.census.gov/naics/?input=713290&year=2022&details=713290); [721120 — Casino Hotels](https://www.census.gov/naics/?input=721120&year=2022&details=721120)

**Decision / limits:** Gambling operations and casino hotels; property-only casino REITs are not operators.

##### 25301020 — Hotels, Resorts & Cruise Lines

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [48311 — Deep Sea, Coastal, and Great Lakes Water Transportation](https://www.census.gov/naics/?input=48311&year=2022&details=48311); [72111 — Hotels (except Casino Hotels) and Motels](https://www.census.gov/naics/?input=72111&year=2022&details=72111); [72119 — Other Traveler Accommodation](https://www.census.gov/naics/?input=72119&year=2022&details=72119)

**Selected U.S. refinements (6 digits):** [483112 — Deep Sea Passenger Transportation](https://www.census.gov/naics/?input=483112&year=2022&details=483112); [721110 — Hotels (except Casino Hotels) and Motels](https://www.census.gov/naics/?input=721110&year=2022&details=721110); [721191 — Bed-and-Breakfast Inns](https://www.census.gov/naics/?input=721191&year=2022&details=721191); [721199 — All Other Traveler Accommodation](https://www.census.gov/naics/?input=721199&year=2022&details=721199)

**Decision / limits:** Lodging and coastal/deep-sea passenger services; NAICS transport category is not limited to cruises.

##### 25301030 — Leisure Facilities

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [71311 — Amusement and Theme Parks](https://www.census.gov/naics/?input=71311&year=2022&details=71311); [71391 — Golf Courses and Country Clubs](https://www.census.gov/naics/?input=71391&year=2022&details=71391); [71394 — Fitness and Recreational Sports Centers](https://www.census.gov/naics/?input=71394&year=2022&details=71394); [71399 — All Other Amusement and Recreation Industries](https://www.census.gov/naics/?input=71399&year=2022&details=71399)

**Selected U.S. refinements (6 digits):** [713110 — Amusement and Theme Parks](https://www.census.gov/naics/?input=713110&year=2022&details=713110); [713910 — Golf Courses and Country Clubs](https://www.census.gov/naics/?input=713910&year=2022&details=713910); [713940 — Fitness and Recreational Sports Centers](https://www.census.gov/naics/?input=713940&year=2022&details=713940); [713990 — All Other Amusement and Recreation Industries](https://www.census.gov/naics/?input=713990&year=2022&details=713990)

**Decision / limits:** Recreation facilities; selected categories also contain businesses outside the GICS scope.

##### 25301040 — Restaurants

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [72231 — Food Service Contractors](https://www.census.gov/naics/?input=72231&year=2022&details=72231); [72232 — Caterers](https://www.census.gov/naics/?input=72232&year=2022&details=72232); [72233 — Mobile Food Services](https://www.census.gov/naics/?input=72233&year=2022&details=72233); [72241 — Drinking Places (Alcoholic Beverages)](https://www.census.gov/naics/?input=72241&year=2022&details=72241); [72251 — Restaurants and Other Eating Places](https://www.census.gov/naics/?input=72251&year=2022&details=72251)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Food service and drinking places; NAICS includes contract food services and mobile operators.

#### 253020 — Diversified Consumer Services

**GICS level:** Industry, 6 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [6111 — Elementary and Secondary Schools](https://www.census.gov/naics/?input=6111&year=2022&details=6111); [6112 — Junior Colleges](https://www.census.gov/naics/?input=6112&year=2022&details=6112); [6113 — Colleges, Universities, and Professional Schools](https://www.census.gov/naics/?input=6113&year=2022&details=6113); [6114 — Business Schools and Computer and Management Training](https://www.census.gov/naics/?input=6114&year=2022&details=6114); [6115 — Technical and Trade Schools](https://www.census.gov/naics/?input=6115&year=2022&details=6115); [6116 — Other Schools and Instruction](https://www.census.gov/naics/?input=6116&year=2022&details=6116); [6117 — Educational Support Services](https://www.census.gov/naics/?input=6117&year=2022&details=6117); [8121 — Personal Care Services](https://www.census.gov/naics/?input=8121&year=2022&details=8121); [8122 — Death Care Services](https://www.census.gov/naics/?input=8122&year=2022&details=8122); [8123 — Drycleaning and Laundry Services](https://www.census.gov/naics/?input=8123&year=2022&details=8123); [8129 — Other Personal Services](https://www.census.gov/naics/?input=8129&year=2022&details=8129)

##### 25302010 — Education Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [61111 — Elementary and Secondary Schools](https://www.census.gov/naics/?input=61111&year=2022&details=61111); [61121 — Junior Colleges](https://www.census.gov/naics/?input=61121&year=2022&details=61121); [61131 — Colleges, Universities, and Professional Schools](https://www.census.gov/naics/?input=61131&year=2022&details=61131); [61141 — Business and Secretarial Schools](https://www.census.gov/naics/?input=61141&year=2022&details=61141); [61142 — Computer Training](https://www.census.gov/naics/?input=61142&year=2022&details=61142); [61143 — Professional and Management Development Training](https://www.census.gov/naics/?input=61143&year=2022&details=61143); [61151 — Technical and Trade Schools](https://www.census.gov/naics/?input=61151&year=2022&details=61151); [61161 — Fine Arts Schools](https://www.census.gov/naics/?input=61161&year=2022&details=61161); [61162 — Sports and Recreation Instruction](https://www.census.gov/naics/?input=61162&year=2022&details=61162); [61163 — Language Schools](https://www.census.gov/naics/?input=61163&year=2022&details=61163); [61169 — All Other Schools and Instruction](https://www.census.gov/naics/?input=61169&year=2022&details=61169); [61171 — Educational Support Services](https://www.census.gov/naics/?input=61171&year=2022&details=61171)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Education activities; GICS investable companies are only a subset of this NAICS coverage.

##### 25302020 — Specialized Consumer Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [81211 — Hair, Nail, and Skin Care Services](https://www.census.gov/naics/?input=81211&year=2022&details=81211); [81219 — Other Personal Care Services](https://www.census.gov/naics/?input=81219&year=2022&details=81219); [81221 — Funeral Homes and Funeral Services](https://www.census.gov/naics/?input=81221&year=2022&details=81221); [81222 — Cemeteries and Crematories](https://www.census.gov/naics/?input=81222&year=2022&details=81222); [81231 — Coin-Operated Laundries and Drycleaners](https://www.census.gov/naics/?input=81231&year=2022&details=81231); [81232 — Drycleaning and Laundry Services (except Coin-Operated)](https://www.census.gov/naics/?input=81232&year=2022&details=81232); [81233 — Linen and Uniform Supply](https://www.census.gov/naics/?input=81233&year=2022&details=81233); [81291 — Pet Care (except Veterinary) Services](https://www.census.gov/naics/?input=81291&year=2022&details=81291); [81292 — Photofinishing](https://www.census.gov/naics/?input=81292&year=2022&details=81292); [81293 — Parking Lots and Garages](https://www.census.gov/naics/?input=81293&year=2022&details=81293); [81299 — All Other Personal Services](https://www.census.gov/naics/?input=81299&year=2022&details=81299)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Personal services are representative; legal services and residential services may require additional categories.

### 2550 — Consumer Discretionary Distribution & Retail

**GICS level:** Industry group, 4 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [423 — Merchant Wholesalers, Durable Goods](https://www.census.gov/naics/?input=423&year=2022&details=423); [424 — Merchant Wholesalers, Nondurable Goods](https://www.census.gov/naics/?input=424&year=2022&details=424); [441 — Motor Vehicle and Parts Dealers](https://www.census.gov/naics/?input=441&year=2022&details=441); [444 — Building Material and Garden Equipment and Supplies Dealers](https://www.census.gov/naics/?input=444&year=2022&details=444); [449 — Furniture, Home Furnishings, Electronics, and Appliance Retailers](https://www.census.gov/naics/?input=449&year=2022&details=449); [455 — General Merchandise Retailers](https://www.census.gov/naics/?input=455&year=2022&details=455); [458 — Clothing, Clothing Accessories, Shoe, and Jewelry Retailers](https://www.census.gov/naics/?input=458&year=2022&details=458); [459 — Sporting Goods, Hobby, Musical Instrument, Book, and Miscellaneous Retailers](https://www.census.gov/naics/?input=459&year=2022&details=459)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 255010 — Distributors

**GICS level:** Industry, 6 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4232 — Furniture and Home Furnishing Merchant Wholesalers](https://www.census.gov/naics/?input=4232&year=2022&details=4232); [4236 — Household Appliances and Electrical and Electronic Goods Merchant Wholesalers](https://www.census.gov/naics/?input=4236&year=2022&details=4236); [4239 — Miscellaneous Durable Goods Merchant Wholesalers](https://www.census.gov/naics/?input=4239&year=2022&details=4239); [4243 — Apparel, Piece Goods, and Notions Merchant Wholesalers](https://www.census.gov/naics/?input=4243&year=2022&details=4243)

##### 25501010 — Distributors

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [42321 — Furniture Merchant Wholesalers](https://www.census.gov/naics/?input=42321&year=2022&details=42321); [42322 — Home Furnishing Merchant Wholesalers](https://www.census.gov/naics/?input=42322&year=2022&details=42322); [42361 — Electrical Apparatus and Equipment, Wiring Supplies, and Related Equipment Merchant Wholesalers](https://www.census.gov/naics/?input=42361&year=2022&details=42361); [42362 — Household Appliances, Electric Housewares, and Consumer Electronics Merchant Wholesalers](https://www.census.gov/naics/?input=42362&year=2022&details=42362); [42369 — Other Electronic Parts and Equipment Merchant Wholesalers](https://www.census.gov/naics/?input=42369&year=2022&details=42369); [42391 — Sporting and Recreational Goods and Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=42391&year=2022&details=42391); [42392 — Toy and Hobby Goods and Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=42392&year=2022&details=42392); [42393 — Recyclable Material Merchant Wholesalers](https://www.census.gov/naics/?input=42393&year=2022&details=42393); [42394 — Jewelry, Watch, Precious Stone, and Precious Metal Merchant Wholesalers](https://www.census.gov/naics/?input=42394&year=2022&details=42394); [42399 — Other Miscellaneous Durable Goods Merchant Wholesalers](https://www.census.gov/naics/?input=42399&year=2022&details=42399); [42431 — Piece Goods, Notions, and Other Dry Goods Merchant Wholesalers](https://www.census.gov/naics/?input=42431&year=2022&details=42431); [42434 — Footwear Merchant Wholesalers](https://www.census.gov/naics/?input=42434&year=2022&details=42434); [42435 — Clothing and Clothing Accessories Merchant Wholesalers](https://www.census.gov/naics/?input=42435&year=2022&details=42435)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Consumer goods distributors; exclude industrial and staples distribution from overlapping wholesale groups.

#### 255030 — Broadline Retail

**GICS level:** Industry, 6 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4551 — Department Stores](https://www.census.gov/naics/?input=4551&year=2022&details=4551); [4552 — Warehouse Clubs, Supercenters, and Other General Merchandise Retailers](https://www.census.gov/naics/?input=4552&year=2022&details=4552)

##### 25503030 — Broadline Retail

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [45511 — Department Stores](https://www.census.gov/naics/?input=45511&year=2022&details=45511); [45521 — Warehouse Clubs, Supercenters, and Other General Merchandise Retailers](https://www.census.gov/naics/?input=45521&year=2022&details=45521)

**Selected U.S. refinements (6 digits):** [455110 — Department Stores](https://www.census.gov/naics/?input=455110&year=2022&details=455110); [455219 — All Other General Merchandise Retailers](https://www.census.gov/naics/?input=455219&year=2022&details=455219)

**Decision / limits:** Department/general merchandise retailers; product mix separates broadline from staples-heavy retailers.

#### 255040 — Specialty Retail

**GICS level:** Industry, 6 digits. [GICS structure, p. 8](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=8)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4411 — Automobile Dealers](https://www.census.gov/naics/?input=4411&year=2022&details=4411); [4412 — Other Motor Vehicle Dealers](https://www.census.gov/naics/?input=4412&year=2022&details=4412); [4413 — Automotive Parts, Accessories, and Tire Retailers](https://www.census.gov/naics/?input=4413&year=2022&details=4413); [4441 — Building Material and Supplies Dealers](https://www.census.gov/naics/?input=4441&year=2022&details=4441); [4442 — Lawn and Garden Equipment and Supplies Retailers](https://www.census.gov/naics/?input=4442&year=2022&details=4442); [4491 — Furniture and Home Furnishings Retailers](https://www.census.gov/naics/?input=4491&year=2022&details=4491); [4492 — Electronics and Appliance Retailers](https://www.census.gov/naics/?input=4492&year=2022&details=4492); [4581 — Clothing and Clothing Accessories Retailers](https://www.census.gov/naics/?input=4581&year=2022&details=4581); [4582 — Shoe Retailers](https://www.census.gov/naics/?input=4582&year=2022&details=4582); [4583 — Jewelry, Luggage, and Leather Goods Retailers](https://www.census.gov/naics/?input=4583&year=2022&details=4583); [4591 — Sporting Goods, Hobby, and Musical Instrument Retailers](https://www.census.gov/naics/?input=4591&year=2022&details=4591); [4592 — Book Retailers and News Dealers](https://www.census.gov/naics/?input=4592&year=2022&details=4592); [4593 — Florists](https://www.census.gov/naics/?input=4593&year=2022&details=4593); [4594 — Office Supplies, Stationery, and Gift Retailers](https://www.census.gov/naics/?input=4594&year=2022&details=4594); [4595 — Used Merchandise Retailers](https://www.census.gov/naics/?input=4595&year=2022&details=4595); [4599 — Other Miscellaneous Retailers](https://www.census.gov/naics/?input=4599&year=2022&details=4599)

##### 25504010 — Apparel Retail

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [45811 — Clothing and Clothing Accessories Retailers](https://www.census.gov/naics/?input=45811&year=2022&details=45811); [45821 — Shoe Retailers](https://www.census.gov/naics/?input=45821&year=2022&details=45821); [45831 — Jewelry Retailers](https://www.census.gov/naics/?input=45831&year=2022&details=45831); [45832 — Luggage and Leather Goods Retailers](https://www.census.gov/naics/?input=45832&year=2022&details=45832)

**Selected U.S. refinements (6 digits):** [458110 — Clothing and Clothing Accessories Retailers](https://www.census.gov/naics/?input=458110&year=2022&details=458110); [458210 — Shoe Retailers](https://www.census.gov/naics/?input=458210&year=2022&details=458210); [458310 — Jewelry Retailers](https://www.census.gov/naics/?input=458310&year=2022&details=458310); [458320 — Luggage and Leather Goods Retailers](https://www.census.gov/naics/?input=458320&year=2022&details=458320)

**Decision / limits:** Apparel, shoes, jewelry and accessories retail.

##### 25504020 — Computer & Electronics Retail

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [44921 — Electronics and Appliance Retailers](https://www.census.gov/naics/?input=44921&year=2022&details=44921)

**Selected U.S. refinements (6 digits):** [449210 — Electronics and Appliance Retailers](https://www.census.gov/naics/?input=449210&year=2022&details=449210)

**Decision / limits:** NAICS combines electronics and appliance retail; GICS product focus may split the same code.

##### 25504030 — Home Improvement Retail

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [44411 — Home Centers](https://www.census.gov/naics/?input=44411&year=2022&details=44411); [44412 — Paint and Wallpaper Retailers](https://www.census.gov/naics/?input=44412&year=2022&details=44412); [44414 — Hardware Retailers](https://www.census.gov/naics/?input=44414&year=2022&details=44414); [44418 — Other Building Material Dealers](https://www.census.gov/naics/?input=44418&year=2022&details=44418); [44423 — Outdoor Power Equipment Retailers](https://www.census.gov/naics/?input=44423&year=2022&details=44423); [44424 — Nursery, Garden Center, and Farm Supply Retailers](https://www.census.gov/naics/?input=44424&year=2022&details=44424)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Building materials and garden equipment retail.

##### 25504040 — Other Specialty Retail

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [45911 — Sporting Goods Retailers](https://www.census.gov/naics/?input=45911&year=2022&details=45911); [45912 — Hobby, Toy, and Game Retailers](https://www.census.gov/naics/?input=45912&year=2022&details=45912); [45913 — Sewing, Needlework, and Piece Goods Retailers](https://www.census.gov/naics/?input=45913&year=2022&details=45913); [45914 — Musical Instrument and Supplies Retailers](https://www.census.gov/naics/?input=45914&year=2022&details=45914); [45921 — Book Retailers and News Dealers](https://www.census.gov/naics/?input=45921&year=2022&details=45921); [45931 — Florists](https://www.census.gov/naics/?input=45931&year=2022&details=45931); [45941 — Office Supplies and Stationery Retailers](https://www.census.gov/naics/?input=45941&year=2022&details=45941); [45942 — Gift, Novelty, and Souvenir Retailers](https://www.census.gov/naics/?input=45942&year=2022&details=45942); [45951 — Used Merchandise Retailers](https://www.census.gov/naics/?input=45951&year=2022&details=45951); [45991 — Pet and Pet Supplies Retailers](https://www.census.gov/naics/?input=45991&year=2022&details=45991); [45992 — Art Dealers](https://www.census.gov/naics/?input=45992&year=2022&details=45992); [45993 — Manufactured (Mobile) Home Dealers](https://www.census.gov/naics/?input=45993&year=2022&details=45993); [45999 — All Other Miscellaneous Retailers](https://www.census.gov/naics/?input=45999&year=2022&details=45999)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Specialty merchandise retailers; review product focus and exclude other named GICS retail categories.

##### 25504050 — Automotive Retail

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [44111 — New Car Dealers](https://www.census.gov/naics/?input=44111&year=2022&details=44111); [44112 — Used Car Dealers](https://www.census.gov/naics/?input=44112&year=2022&details=44112); [44121 — Recreational Vehicle Dealers](https://www.census.gov/naics/?input=44121&year=2022&details=44121); [44122 — Motorcycle, Boat, and Other Motor Vehicle Dealers](https://www.census.gov/naics/?input=44122&year=2022&details=44122); [44133 — Automotive Parts and Accessories Retailers](https://www.census.gov/naics/?input=44133&year=2022&details=44133); [44134 — Tire Dealers](https://www.census.gov/naics/?input=44134&year=2022&details=44134)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Vehicles, parts and tire retail.

##### 25504060 — Homefurnishing Retail

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [44911 — Furniture Retailers](https://www.census.gov/naics/?input=44911&year=2022&details=44911); [44912 — Home Furnishings Retailers](https://www.census.gov/naics/?input=44912&year=2022&details=44912)

**Selected U.S. refinements (6 digits):** [449110 — Furniture Retailers](https://www.census.gov/naics/?input=449110&year=2022&details=449110); [449121 — Floor Covering Retailers](https://www.census.gov/naics/?input=449121&year=2022&details=449121); [449122 — Window Treatment Retailers](https://www.census.gov/naics/?input=449122&year=2022&details=449122); [449129 — All Other Home Furnishings Retailers](https://www.census.gov/naics/?input=449129&year=2022&details=449129)

**Decision / limits:** Furniture, floor coverings and other home furnishings retail.

<a id="gics-30"></a>

## 30 — Consumer Staples

**GICS level:** Sector, 2 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Sector, 2 digits. **Fit: R.** [11 — Agriculture, Forestry, Fishing and Hunting](https://www.census.gov/naics/?input=11&year=2022&details=11); [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [44-45 — Retail Trade](https://www.census.gov/naics/?input=44-45&year=2022&details=44-45)

**Sector decision:** Staples versus discretionary is a GICS market distinction. NAICS groups many retailers by merchandise, so general-merchandise retailers require product-mix review.

### 3010 — Consumer Staples Distribution & Retail

**GICS level:** Industry group, 4 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [424 — Merchant Wholesalers, Nondurable Goods](https://www.census.gov/naics/?input=424&year=2022&details=424); [445 — Food and Beverage Retailers](https://www.census.gov/naics/?input=445&year=2022&details=445); [455 — General Merchandise Retailers](https://www.census.gov/naics/?input=455&year=2022&details=455); [456 — Health and Personal Care Retailers](https://www.census.gov/naics/?input=456&year=2022&details=456)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 301010 — Consumer Staples Distribution & Retail

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4244 — Grocery and Related Product Merchant Wholesalers](https://www.census.gov/naics/?input=4244&year=2022&details=4244); [4248 — Beer, Wine, and Distilled Alcoholic Beverage Merchant Wholesalers](https://www.census.gov/naics/?input=4248&year=2022&details=4248); [4451 — Grocery and Convenience Retailers](https://www.census.gov/naics/?input=4451&year=2022&details=4451); [4452 — Specialty Food Retailers](https://www.census.gov/naics/?input=4452&year=2022&details=4452); [4453 — Beer, Wine, and Liquor Retailers](https://www.census.gov/naics/?input=4453&year=2022&details=4453); [4552 — Warehouse Clubs, Supercenters, and Other General Merchandise Retailers](https://www.census.gov/naics/?input=4552&year=2022&details=4552); [4561 — Health and Personal Care Retailers](https://www.census.gov/naics/?input=4561&year=2022&details=4561)

##### 30101010 — Drug Retail

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [45611 — Pharmacies and Drug Retailers](https://www.census.gov/naics/?input=45611&year=2022&details=45611)

**Selected U.S. refinements (6 digits):** [456110 — Pharmacies and Drug Retailers](https://www.census.gov/naics/?input=456110&year=2022&details=456110)

**Decision / limits:** Pharmacies and drug retailers; wholesale pharmaceutical distribution is different.

##### 30101020 — Food Distributors

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [42441 — General Line Grocery Merchant Wholesalers](https://www.census.gov/naics/?input=42441&year=2022&details=42441); [42442 — Packaged Frozen Food Merchant Wholesalers](https://www.census.gov/naics/?input=42442&year=2022&details=42442); [42443 — Dairy Product (except Dried or Canned) Merchant Wholesalers](https://www.census.gov/naics/?input=42443&year=2022&details=42443); [42444 — Poultry and Poultry Product Merchant Wholesalers](https://www.census.gov/naics/?input=42444&year=2022&details=42444); [42445 — Confectionery Merchant Wholesalers](https://www.census.gov/naics/?input=42445&year=2022&details=42445); [42446 — Fish and Seafood Merchant Wholesalers](https://www.census.gov/naics/?input=42446&year=2022&details=42446); [42447 — Meat and Meat Product Merchant Wholesalers](https://www.census.gov/naics/?input=42447&year=2022&details=42447); [42448 — Fresh Fruit and Vegetable Merchant Wholesalers](https://www.census.gov/naics/?input=42448&year=2022&details=42448); [42449 — Other Grocery and Related Products Merchant Wholesalers](https://www.census.gov/naics/?input=42449&year=2022&details=42449); [42481 — Beer and Ale Merchant Wholesalers](https://www.census.gov/naics/?input=42481&year=2022&details=42481); [42482 — Wine and Distilled Alcoholic Beverage Merchant Wholesalers](https://www.census.gov/naics/?input=42482&year=2022&details=42482)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Food and beverage wholesalers; specific GICS treatment depends on principal products.

##### 30101030 — Food Retail

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [44511 — Supermarkets and Other Grocery Retailers (except Convenience Retailers)](https://www.census.gov/naics/?input=44511&year=2022&details=44511); [44513 — Convenience Retailers and Vending Machine Operators](https://www.census.gov/naics/?input=44513&year=2022&details=44513); [44523 — Fruit and Vegetable Retailers](https://www.census.gov/naics/?input=44523&year=2022&details=44523); [44524 — Meat Retailers](https://www.census.gov/naics/?input=44524&year=2022&details=44524); [44525 — Fish and Seafood Retailers](https://www.census.gov/naics/?input=44525&year=2022&details=44525); [44529 — Other Specialty Food Retailers](https://www.census.gov/naics/?input=44529&year=2022&details=44529); [44532 — Beer, Wine, and Liquor Retailers](https://www.census.gov/naics/?input=44532&year=2022&details=44532)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Grocery, specialty food and beverage retail.

##### 30101040 — Consumer Staples Merchandise Retail

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [45521 — Warehouse Clubs, Supercenters, and Other General Merchandise Retailers](https://www.census.gov/naics/?input=45521&year=2022&details=45521)

**Selected U.S. refinements (6 digits):** [455211 — Warehouse Clubs and Supercenters](https://www.census.gov/naics/?input=455211&year=2022&details=455211); [455219 — All Other General Merchandise Retailers](https://www.census.gov/naics/?input=455219&year=2022&details=455219)

**Decision / limits:** Warehouse clubs and staples-heavy general merchandise; the latter also covers discretionary retailers.

### 3020 — Food, Beverage & Tobacco

**GICS level:** Industry group, 4 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [111 — Crop Production](https://www.census.gov/naics/?input=111&year=2022&details=111); [112 — Animal Production and Aquaculture](https://www.census.gov/naics/?input=112&year=2022&details=112); [115 — Support Activities for Agriculture and Forestry](https://www.census.gov/naics/?input=115&year=2022&details=115); [311 — Food Manufacturing](https://www.census.gov/naics/?input=311&year=2022&details=311); [312 — Beverage and Tobacco Product Manufacturing](https://www.census.gov/naics/?input=312&year=2022&details=312)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 302010 — Beverages

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3119 — Other Food Manufacturing](https://www.census.gov/naics/?input=3119&year=2022&details=3119); [3121 — Beverage Manufacturing](https://www.census.gov/naics/?input=3121&year=2022&details=3121)

##### 30201010 — Brewers

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [31212 — Breweries](https://www.census.gov/naics/?input=31212&year=2022&details=31212)

**Selected U.S. refinements (6 digits):** [312120 — Breweries](https://www.census.gov/naics/?input=312120&year=2022&details=312120)

**Decision / limits:** Breweries.

##### 30201020 — Distillers & Vintners

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [31213 — Wineries](https://www.census.gov/naics/?input=31213&year=2022&details=31213); [31214 — Distilleries](https://www.census.gov/naics/?input=31214&year=2022&details=31214)

**Selected U.S. refinements (6 digits):** [312130 — Wineries](https://www.census.gov/naics/?input=312130&year=2022&details=312130); [312140 — Distilleries](https://www.census.gov/naics/?input=312140&year=2022&details=312140)

**Decision / limits:** Wineries and distilleries.

##### 30201030 — Soft Drinks & Non-alcoholic Beverages

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [31192 — Coffee and Tea Manufacturing](https://www.census.gov/naics/?input=31192&year=2022&details=31192); [31211 — Soft Drink and Ice Manufacturing](https://www.census.gov/naics/?input=31211&year=2022&details=31211)

**Selected U.S. refinements (6 digits):** [311920 — Coffee and Tea Manufacturing](https://www.census.gov/naics/?input=311920&year=2022&details=311920); [312111 — Soft Drink Manufacturing](https://www.census.gov/naics/?input=312111&year=2022&details=312111); [312112 — Bottled Water Manufacturing](https://www.census.gov/naics/?input=312112&year=2022&details=312112)

**Decision / limits:** Soft drinks, bottled water, coffee and tea; beverage versus food processing boundaries differ.

#### 302020 — Food Products

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [1111 — Oilseed and Grain Farming](https://www.census.gov/naics/?input=1111&year=2022&details=1111); [1112 — Vegetable and Melon Farming](https://www.census.gov/naics/?input=1112&year=2022&details=1112); [1113 — Fruit and Tree Nut Farming](https://www.census.gov/naics/?input=1113&year=2022&details=1113); [1114 — Greenhouse, Nursery, and Floriculture Production](https://www.census.gov/naics/?input=1114&year=2022&details=1114); [1119 — Other Crop Farming](https://www.census.gov/naics/?input=1119&year=2022&details=1119); [1121 — Cattle Ranching and Farming](https://www.census.gov/naics/?input=1121&year=2022&details=1121); [1122 — Hog and Pig Farming](https://www.census.gov/naics/?input=1122&year=2022&details=1122); [1123 — Poultry and Egg Production](https://www.census.gov/naics/?input=1123&year=2022&details=1123); [1124 — Sheep and Goat Farming](https://www.census.gov/naics/?input=1124&year=2022&details=1124); [1125 — Aquaculture](https://www.census.gov/naics/?input=1125&year=2022&details=1125); [1129 — Other Animal Production](https://www.census.gov/naics/?input=1129&year=2022&details=1129); [1151 — Support Activities for Crop Production](https://www.census.gov/naics/?input=1151&year=2022&details=1151); [1152 — Support Activities for Animal Production](https://www.census.gov/naics/?input=1152&year=2022&details=1152); [3111 — Animal Food Manufacturing](https://www.census.gov/naics/?input=3111&year=2022&details=3111); [3112 — Grain and Oilseed Milling](https://www.census.gov/naics/?input=3112&year=2022&details=3112); [3113 — Sugar and Confectionery Product Manufacturing](https://www.census.gov/naics/?input=3113&year=2022&details=3113); [3114 — Fruit and Vegetable Preserving and Specialty Food Manufacturing](https://www.census.gov/naics/?input=3114&year=2022&details=3114); [3115 — Dairy Product Manufacturing](https://www.census.gov/naics/?input=3115&year=2022&details=3115); [3116 — Animal Slaughtering and Processing](https://www.census.gov/naics/?input=3116&year=2022&details=3116); [3117 — Seafood Product Preparation and Packaging](https://www.census.gov/naics/?input=3117&year=2022&details=3117); [3118 — Bakeries and Tortilla Manufacturing](https://www.census.gov/naics/?input=3118&year=2022&details=3118); [3119 — Other Food Manufacturing](https://www.census.gov/naics/?input=3119&year=2022&details=3119)

##### 30202010 — Agricultural Products & Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [11111 — Soybean Farming](https://www.census.gov/naics/?input=11111&year=2022&details=11111); [11112 — Oilseed (except Soybean) Farming](https://www.census.gov/naics/?input=11112&year=2022&details=11112); [11113 — Dry Pea and Bean Farming](https://www.census.gov/naics/?input=11113&year=2022&details=11113); [11114 — Wheat Farming](https://www.census.gov/naics/?input=11114&year=2022&details=11114); [11115 — Corn Farming](https://www.census.gov/naics/?input=11115&year=2022&details=11115); [11116 — Rice Farming](https://www.census.gov/naics/?input=11116&year=2022&details=11116); [11119 — Other Grain Farming](https://www.census.gov/naics/?input=11119&year=2022&details=11119); [11121 — Vegetable and Melon Farming](https://www.census.gov/naics/?input=11121&year=2022&details=11121); [11131 — Orange Groves](https://www.census.gov/naics/?input=11131&year=2022&details=11131); [11132 — Citrus (except Orange) Groves](https://www.census.gov/naics/?input=11132&year=2022&details=11132); [11133 — Noncitrus Fruit and Tree Nut Farming](https://www.census.gov/naics/?input=11133&year=2022&details=11133); [11141 — Food Crops Grown Under Cover](https://www.census.gov/naics/?input=11141&year=2022&details=11141); [11142 — Nursery and Floriculture Production](https://www.census.gov/naics/?input=11142&year=2022&details=11142); [11191 — Tobacco Farming](https://www.census.gov/naics/?input=11191&year=2022&details=11191); [11192 — Cotton Farming](https://www.census.gov/naics/?input=11192&year=2022&details=11192); [11193 — Sugarcane Farming](https://www.census.gov/naics/?input=11193&year=2022&details=11193); [11194 — Hay Farming](https://www.census.gov/naics/?input=11194&year=2022&details=11194); [11199 — All Other Crop Farming](https://www.census.gov/naics/?input=11199&year=2022&details=11199); [11211 — Beef Cattle Ranching and Farming, including Feedlots](https://www.census.gov/naics/?input=11211&year=2022&details=11211); [11212 — Dairy Cattle and Milk Production](https://www.census.gov/naics/?input=11212&year=2022&details=11212); [11221 — Hog and Pig Farming](https://www.census.gov/naics/?input=11221&year=2022&details=11221); [11231 — Chicken Egg Production](https://www.census.gov/naics/?input=11231&year=2022&details=11231); [11232 — Broilers and Other Meat Type Chicken Production](https://www.census.gov/naics/?input=11232&year=2022&details=11232); [11233 — Turkey Production](https://www.census.gov/naics/?input=11233&year=2022&details=11233); [11234 — Poultry Hatcheries](https://www.census.gov/naics/?input=11234&year=2022&details=11234); [11239 — Other Poultry Production](https://www.census.gov/naics/?input=11239&year=2022&details=11239); [11241 — Sheep Farming](https://www.census.gov/naics/?input=11241&year=2022&details=11241); [11242 — Goat Farming](https://www.census.gov/naics/?input=11242&year=2022&details=11242); [11251 — Aquaculture](https://www.census.gov/naics/?input=11251&year=2022&details=11251); [11291 — Apiculture](https://www.census.gov/naics/?input=11291&year=2022&details=11291); [11292 — Horses and Other Equine Production](https://www.census.gov/naics/?input=11292&year=2022&details=11292); [11293 — Fur-Bearing Animal and Rabbit Production](https://www.census.gov/naics/?input=11293&year=2022&details=11293); [11299 — All Other Animal Production](https://www.census.gov/naics/?input=11299&year=2022&details=11299); [11511 — Support Activities for Crop Production](https://www.census.gov/naics/?input=11511&year=2022&details=11511); [11521 — Support Activities for Animal Production](https://www.census.gov/naics/?input=11521&year=2022&details=11521)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Crop/livestock production and agricultural services; candidate activity set, not all farming entities are GICS constituents.

##### 30202030 — Packaged Foods & Meats

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [31111 — Animal Food Manufacturing](https://www.census.gov/naics/?input=31111&year=2022&details=31111); [31121 — Flour Milling and Malt Manufacturing](https://www.census.gov/naics/?input=31121&year=2022&details=31121); [31122 — Starch and Vegetable Fats and Oils Manufacturing](https://www.census.gov/naics/?input=31122&year=2022&details=31122); [31123 — Breakfast Cereal Manufacturing](https://www.census.gov/naics/?input=31123&year=2022&details=31123); [31131 — Sugar Manufacturing](https://www.census.gov/naics/?input=31131&year=2022&details=31131); [31134 — Nonchocolate Confectionery Manufacturing](https://www.census.gov/naics/?input=31134&year=2022&details=31134); [31135 — Chocolate and Confectionery Manufacturing](https://www.census.gov/naics/?input=31135&year=2022&details=31135); [31141 — Frozen Food Manufacturing](https://www.census.gov/naics/?input=31141&year=2022&details=31141); [31142 — Fruit and Vegetable Canning, Pickling, and Drying](https://www.census.gov/naics/?input=31142&year=2022&details=31142); [31151 — Dairy Product (except Frozen) Manufacturing](https://www.census.gov/naics/?input=31151&year=2022&details=31151); [31152 — Ice Cream and Frozen Dessert Manufacturing](https://www.census.gov/naics/?input=31152&year=2022&details=31152); [31161 — Animal Slaughtering and Processing](https://www.census.gov/naics/?input=31161&year=2022&details=31161); [31171 — Seafood Product Preparation and Packaging](https://www.census.gov/naics/?input=31171&year=2022&details=31171); [31181 — Bread and Bakery Product Manufacturing](https://www.census.gov/naics/?input=31181&year=2022&details=31181); [31182 — Cookie, Cracker, and Pasta Manufacturing](https://www.census.gov/naics/?input=31182&year=2022&details=31182); [31183 — Tortilla Manufacturing](https://www.census.gov/naics/?input=31183&year=2022&details=31183); [31191 — Snack Food Manufacturing](https://www.census.gov/naics/?input=31191&year=2022&details=31191); [31192 — Coffee and Tea Manufacturing](https://www.census.gov/naics/?input=31192&year=2022&details=31192); [31193 — Flavoring Syrup and Concentrate Manufacturing](https://www.census.gov/naics/?input=31193&year=2022&details=31193); [31194 — Seasoning and Dressing Manufacturing](https://www.census.gov/naics/?input=31194&year=2022&details=31194); [31199 — All Other Food Manufacturing](https://www.census.gov/naics/?input=31199&year=2022&details=31199)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Food manufacturing; exclude beverage-focused businesses and nonmatching principal products.

#### 302030 — Tobacco

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3122 — Tobacco Manufacturing](https://www.census.gov/naics/?input=3122&year=2022&details=3122)

##### 30203010 — Tobacco

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [31223 — Tobacco Manufacturing](https://www.census.gov/naics/?input=31223&year=2022&details=31223)

**Selected U.S. refinements (6 digits):** [312230 — Tobacco Manufacturing](https://www.census.gov/naics/?input=312230&year=2022&details=312230)

**Decision / limits:** Tobacco manufacturing; retail is not included.

### 3030 — Household & Personal Products

**GICS level:** Industry group, 4 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [322 — Paper Manufacturing](https://www.census.gov/naics/?input=322&year=2022&details=322); [325 — Chemical Manufacturing](https://www.census.gov/naics/?input=325&year=2022&details=325)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 303010 — Household Products

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3222 — Converted Paper Product Manufacturing](https://www.census.gov/naics/?input=3222&year=2022&details=3222); [3256 — Soap, Cleaning Compound, and Toilet Preparation Manufacturing](https://www.census.gov/naics/?input=3256&year=2022&details=3256)

##### 30301010 — Household Products

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32229 — Other Converted Paper Product Manufacturing](https://www.census.gov/naics/?input=32229&year=2022&details=32229); [32561 — Soap and Cleaning Compound Manufacturing](https://www.census.gov/naics/?input=32561&year=2022&details=32561)

**Selected U.S. refinements (6 digits):** [322291 — Sanitary Paper Product Manufacturing](https://www.census.gov/naics/?input=322291&year=2022&details=322291); [325611 — Soap and Other Detergent Manufacturing](https://www.census.gov/naics/?input=325611&year=2022&details=325611); [325612 — Polish and Other Sanitation Good Manufacturing](https://www.census.gov/naics/?input=325612&year=2022&details=325612); [325613 — Surface Active Agent Manufacturing](https://www.census.gov/naics/?input=325613&year=2022&details=325613)

**Decision / limits:** Cleaning products and sanitary paper; household end-use filtering is needed.

#### 303020 — Personal Care Products

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3256 — Soap, Cleaning Compound, and Toilet Preparation Manufacturing](https://www.census.gov/naics/?input=3256&year=2022&details=3256)

##### 30302010 — Personal Care Products

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [32562 — Toilet Preparation Manufacturing](https://www.census.gov/naics/?input=32562&year=2022&details=32562)

**Selected U.S. refinements (6 digits):** [325620 — Toilet Preparation Manufacturing](https://www.census.gov/naics/?input=325620&year=2022&details=325620)

**Decision / limits:** Toilet preparation manufacture, including cosmetics and personal care products.

<a id="gics-35"></a>

## 35 — Health Care

**GICS level:** Sector, 2 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Sector, 2 digits. **Fit: R.** [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [52 — Finance and Insurance](https://www.census.gov/naics/?input=52&year=2022&details=52); [54 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=54&year=2022&details=54); [62 — Health Care and Social Assistance](https://www.census.gov/naics/?input=62&year=2022&details=62)

**Sector decision:** Health care includes manufacturing, research, distribution, insurance and clinical services. NAICS 62 alone is insufficient.

### 3510 — Health Care Equipment & Services

**GICS level:** Industry group, 4 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [334 — Computer and Electronic Product Manufacturing](https://www.census.gov/naics/?input=334&year=2022&details=334); [339 — Miscellaneous Manufacturing](https://www.census.gov/naics/?input=339&year=2022&details=339); [423 — Merchant Wholesalers, Durable Goods](https://www.census.gov/naics/?input=423&year=2022&details=423); [424 — Merchant Wholesalers, Nondurable Goods](https://www.census.gov/naics/?input=424&year=2022&details=424); [513 — Publishing Industries](https://www.census.gov/naics/?input=513&year=2022&details=513); [518 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=518&year=2022&details=518); [524 — Insurance Carriers and Related Activities](https://www.census.gov/naics/?input=524&year=2022&details=524); [541 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=541&year=2022&details=541); [621 — Ambulatory Health Care Services](https://www.census.gov/naics/?input=621&year=2022&details=621); [622 — Hospitals](https://www.census.gov/naics/?input=622&year=2022&details=622); [623 — Nursing and Residential Care Facilities](https://www.census.gov/naics/?input=623&year=2022&details=623)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 351010 — Health Care Equipment & Supplies

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3345 — Navigational, Measuring, Electromedical, and Control Instruments Manufacturing](https://www.census.gov/naics/?input=3345&year=2022&details=3345); [3391 — Medical Equipment and Supplies Manufacturing](https://www.census.gov/naics/?input=3391&year=2022&details=3391)

##### 35101010 — Health Care Equipment

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33451 — Navigational, Measuring, Electromedical, and Control Instruments Manufacturing](https://www.census.gov/naics/?input=33451&year=2022&details=33451); [33911 — Medical Equipment and Supplies Manufacturing](https://www.census.gov/naics/?input=33911&year=2022&details=33911)

**Selected U.S. refinements (6 digits):** [334510 — Electromedical and Electrotherapeutic Apparatus Manufacturing](https://www.census.gov/naics/?input=334510&year=2022&details=334510); [334517 — Irradiation Apparatus Manufacturing](https://www.census.gov/naics/?input=334517&year=2022&details=334517); [339112 — Surgical and Medical Instrument Manufacturing](https://www.census.gov/naics/?input=339112&year=2022&details=339112); [339113 — Surgical Appliance and Supplies Manufacturing](https://www.census.gov/naics/?input=339113&year=2022&details=339113); [339114 — Dental Equipment and Supplies Manufacturing](https://www.census.gov/naics/?input=339114&year=2022&details=339114); [339115 — Ophthalmic Goods Manufacturing](https://www.census.gov/naics/?input=339115&year=2022&details=339115)

**Decision / limits:** Medical instruments/equipment; some codes combine equipment and supplies.

##### 35101020 — Health Care Supplies

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33911 — Medical Equipment and Supplies Manufacturing](https://www.census.gov/naics/?input=33911&year=2022&details=33911)

**Selected U.S. refinements (6 digits):** [339113 — Surgical Appliance and Supplies Manufacturing](https://www.census.gov/naics/?input=339113&year=2022&details=339113); [339114 — Dental Equipment and Supplies Manufacturing](https://www.census.gov/naics/?input=339114&year=2022&details=339114); [339115 — Ophthalmic Goods Manufacturing](https://www.census.gov/naics/?input=339115&year=2022&details=339115)

**Decision / limits:** Medical, dental and ophthalmic supplies; overlap equipment categories in NAICS.

#### 351020 — Health Care Providers & Services

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [4234 — Professional and Commercial Equipment and Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=4234&year=2022&details=4234); [4242 — Drugs and Druggists' Sundries Merchant Wholesalers](https://www.census.gov/naics/?input=4242&year=2022&details=4242); [5241 — Insurance Carriers](https://www.census.gov/naics/?input=5241&year=2022&details=5241); [6211 — Offices of Physicians](https://www.census.gov/naics/?input=6211&year=2022&details=6211); [6212 — Offices of Dentists](https://www.census.gov/naics/?input=6212&year=2022&details=6212); [6213 — Offices of Other Health Practitioners](https://www.census.gov/naics/?input=6213&year=2022&details=6213); [6214 — Outpatient Care Centers](https://www.census.gov/naics/?input=6214&year=2022&details=6214); [6215 — Medical and Diagnostic Laboratories](https://www.census.gov/naics/?input=6215&year=2022&details=6215); [6216 — Home Health Care Services](https://www.census.gov/naics/?input=6216&year=2022&details=6216); [6219 — Other Ambulatory Health Care Services](https://www.census.gov/naics/?input=6219&year=2022&details=6219); [6221 — General Medical and Surgical Hospitals](https://www.census.gov/naics/?input=6221&year=2022&details=6221); [6222 — Psychiatric and Substance Abuse Hospitals](https://www.census.gov/naics/?input=6222&year=2022&details=6222); [6223 — Specialty (except Psychiatric and Substance Abuse) Hospitals](https://www.census.gov/naics/?input=6223&year=2022&details=6223); [6231 — Nursing Care Facilities (Skilled Nursing Facilities)](https://www.census.gov/naics/?input=6231&year=2022&details=6231); [6232 — Residential Intellectual and Developmental Disability, Mental Health, and Substance Abuse Facilities](https://www.census.gov/naics/?input=6232&year=2022&details=6232); [6233 — Continuing Care Retirement Communities and Assisted Living Facilities for the Elderly](https://www.census.gov/naics/?input=6233&year=2022&details=6233); [6239 — Other Residential Care Facilities](https://www.census.gov/naics/?input=6239&year=2022&details=6239)

##### 35102010 — Health Care Distributors

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [42345 — Medical, Dental, and Hospital Equipment and Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=42345&year=2022&details=42345); [42346 — Ophthalmic Goods Merchant Wholesalers](https://www.census.gov/naics/?input=42346&year=2022&details=42346); [42421 — Drugs and Druggists' Sundries Merchant Wholesalers](https://www.census.gov/naics/?input=42421&year=2022&details=42421)

**Selected U.S. refinements (6 digits):** [423450 — Medical, Dental, and Hospital Equipment and Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=423450&year=2022&details=423450); [423460 — Ophthalmic Goods Merchant Wholesalers](https://www.census.gov/naics/?input=423460&year=2022&details=423460); [424210 — Drugs and Druggists' Sundries Merchant Wholesalers](https://www.census.gov/naics/?input=424210&year=2022&details=424210)

**Decision / limits:** Medical, ophthalmic and pharmaceutical distribution.

##### 35102015 — Health Care Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [62111 — Offices of Physicians](https://www.census.gov/naics/?input=62111&year=2022&details=62111); [62121 — Offices of Dentists](https://www.census.gov/naics/?input=62121&year=2022&details=62121); [62131 — Offices of Chiropractors](https://www.census.gov/naics/?input=62131&year=2022&details=62131); [62132 — Offices of Optometrists](https://www.census.gov/naics/?input=62132&year=2022&details=62132); [62133 — Offices of Mental Health Practitioners (except Physicians)](https://www.census.gov/naics/?input=62133&year=2022&details=62133); [62134 — Offices of Physical, Occupational and Speech Therapists, and Audiologists](https://www.census.gov/naics/?input=62134&year=2022&details=62134); [62139 — Offices of All Other Health Practitioners](https://www.census.gov/naics/?input=62139&year=2022&details=62139); [62141 — Family Planning Centers](https://www.census.gov/naics/?input=62141&year=2022&details=62141); [62142 — Outpatient Mental Health and Substance Abuse Centers](https://www.census.gov/naics/?input=62142&year=2022&details=62142); [62149 — Other Outpatient Care Centers](https://www.census.gov/naics/?input=62149&year=2022&details=62149); [62151 — Medical and Diagnostic Laboratories](https://www.census.gov/naics/?input=62151&year=2022&details=62151); [62161 — Home Health Care Services](https://www.census.gov/naics/?input=62161&year=2022&details=62161); [62191 — Ambulance Services](https://www.census.gov/naics/?input=62191&year=2022&details=62191); [62199 — All Other Ambulatory Health Care Services](https://www.census.gov/naics/?input=62199&year=2022&details=62199)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Ambulatory, diagnostic and other care services; NAICS also covers practices not represented in listed equities.

##### 35102020 — Health Care Facilities

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [62211 — General Medical and Surgical Hospitals](https://www.census.gov/naics/?input=62211&year=2022&details=62211); [62221 — Psychiatric and Substance Abuse Hospitals](https://www.census.gov/naics/?input=62221&year=2022&details=62221); [62231 — Specialty (except Psychiatric and Substance Abuse) Hospitals](https://www.census.gov/naics/?input=62231&year=2022&details=62231); [62311 — Nursing Care Facilities (Skilled Nursing Facilities)](https://www.census.gov/naics/?input=62311&year=2022&details=62311); [62321 — Residential Intellectual and Developmental Disability Facilities](https://www.census.gov/naics/?input=62321&year=2022&details=62321); [62322 — Residential Mental Health and Substance Abuse Facilities](https://www.census.gov/naics/?input=62322&year=2022&details=62322); [62331 — Continuing Care Retirement Communities and Assisted Living Facilities for the Elderly](https://www.census.gov/naics/?input=62331&year=2022&details=62331); [62399 — Other Residential Care Facilities](https://www.census.gov/naics/?input=62399&year=2022&details=62399)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Hospital and residential care operators; property-only landlords are Real Estate.

##### 35102030 — Managed Health Care

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52411 — Direct Life, Health, and Medical Insurance Carriers](https://www.census.gov/naics/?input=52411&year=2022&details=52411)

**Selected U.S. refinements (6 digits):** [524114 — Direct Health and Medical Insurance Carriers](https://www.census.gov/naics/?input=524114&year=2022&details=524114)

**Decision / limits:** Health insurance carrier activity; integrated managed-care providers can have additional clinical establishments.

#### 351030 — Health Care Technology

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5132 — Software Publishers](https://www.census.gov/naics/?input=5132&year=2022&details=5132); [5182 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=5182&year=2022&details=5182); [5415 — Computer Systems Design and Related Services](https://www.census.gov/naics/?input=5415&year=2022&details=5415)

##### 35103010 — Health Care Technology

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51321 — Software Publishers](https://www.census.gov/naics/?input=51321&year=2022&details=51321); [51821 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=51821&year=2022&details=51821); [54151 — Computer Systems Design and Related Services](https://www.census.gov/naics/?input=54151&year=2022&details=54151)

**Selected U.S. refinements (6 digits):** [513210 — Software Publishers](https://www.census.gov/naics/?input=513210&year=2022&details=513210); [518210 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=518210&year=2022&details=518210); [541511 — Custom Computer Programming Services](https://www.census.gov/naics/?input=541511&year=2022&details=541511); [541512 — Computer Systems Design Services](https://www.census.gov/naics/?input=541512&year=2022&details=541512)

**Decision / limits:** Health-specific software/IT slice only; NAICS does not encode the customer vertical.

### 3520 — Pharmaceuticals, Biotechnology & Life Sciences

**GICS level:** Industry group, 4 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [325 — Chemical Manufacturing](https://www.census.gov/naics/?input=325&year=2022&details=325); [334 — Computer and Electronic Product Manufacturing](https://www.census.gov/naics/?input=334&year=2022&details=334); [541 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=541&year=2022&details=541)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 352010 — Biotechnology

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3254 — Pharmaceutical and Medicine Manufacturing](https://www.census.gov/naics/?input=3254&year=2022&details=3254); [5417 — Scientific Research and Development Services](https://www.census.gov/naics/?input=5417&year=2022&details=5417)

##### 35201010 — Biotechnology

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32541 — Pharmaceutical and Medicine Manufacturing](https://www.census.gov/naics/?input=32541&year=2022&details=32541); [54171 — Research and Development in the Physical, Engineering, and Life Sciences](https://www.census.gov/naics/?input=54171&year=2022&details=54171)

**Selected U.S. refinements (6 digits):** [325414 — Biological Product (except Diagnostic) Manufacturing](https://www.census.gov/naics/?input=325414&year=2022&details=325414); [541714 — Research and Development in Biotechnology (except Nanobiotechnology)](https://www.census.gov/naics/?input=541714&year=2022&details=541714)

**Decision / limits:** Biotech research and biologic manufacture; NAICS includes research beyond human therapeutics.

#### 352020 — Pharmaceuticals

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3254 — Pharmaceutical and Medicine Manufacturing](https://www.census.gov/naics/?input=3254&year=2022&details=3254)

##### 35202010 — Pharmaceuticals

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32541 — Pharmaceutical and Medicine Manufacturing](https://www.census.gov/naics/?input=32541&year=2022&details=32541)

**Selected U.S. refinements (6 digits):** [325411 — Medicinal and Botanical Manufacturing](https://www.census.gov/naics/?input=325411&year=2022&details=325411); [325412 — Pharmaceutical Preparation Manufacturing](https://www.census.gov/naics/?input=325412&year=2022&details=325412); [325413 — In-Vitro Diagnostic Substance Manufacturing](https://www.census.gov/naics/?input=325413&year=2022&details=325413); [325414 — Biological Product (except Diagnostic) Manufacturing](https://www.census.gov/naics/?input=325414&year=2022&details=325414)

**Decision / limits:** Pharmaceutical and biologic manufacture; the biotechnology/pharma company distinction is not exact.

#### 352030 — Life Sciences Tools & Services

**GICS level:** Industry, 6 digits. [GICS structure, p. 9](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=9)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3254 — Pharmaceutical and Medicine Manufacturing](https://www.census.gov/naics/?input=3254&year=2022&details=3254); [3345 — Navigational, Measuring, Electromedical, and Control Instruments Manufacturing](https://www.census.gov/naics/?input=3345&year=2022&details=3345); [5413 — Architectural, Engineering, and Related Services](https://www.census.gov/naics/?input=5413&year=2022&details=5413); [5417 — Scientific Research and Development Services](https://www.census.gov/naics/?input=5417&year=2022&details=5417)

##### 35203010 — Life Sciences Tools & Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32541 — Pharmaceutical and Medicine Manufacturing](https://www.census.gov/naics/?input=32541&year=2022&details=32541); [33451 — Navigational, Measuring, Electromedical, and Control Instruments Manufacturing](https://www.census.gov/naics/?input=33451&year=2022&details=33451); [54138 — Testing Laboratories and Services](https://www.census.gov/naics/?input=54138&year=2022&details=54138); [54171 — Research and Development in the Physical, Engineering, and Life Sciences](https://www.census.gov/naics/?input=54171&year=2022&details=54171)

**Selected U.S. refinements (6 digits):** [325413 — In-Vitro Diagnostic Substance Manufacturing](https://www.census.gov/naics/?input=325413&year=2022&details=325413); [334516 — Analytical Laboratory Instrument Manufacturing](https://www.census.gov/naics/?input=334516&year=2022&details=334516); [541380 — Testing Laboratories and Services](https://www.census.gov/naics/?input=541380&year=2022&details=541380); [541714 — Research and Development in Biotechnology (except Nanobiotechnology)](https://www.census.gov/naics/?input=541714&year=2022&details=541714); [541715 — Research and Development in the Physical, Engineering, and Life Sciences (except Nanotechnology and Biotechnology)](https://www.census.gov/naics/?input=541715&year=2022&details=541715)

**Decision / limits:** Laboratory tools, research and diagnostics; select life-science activity from broader categories.

<a id="gics-40"></a>

## 40 — Financials

**GICS level:** Sector, 2 digits. [GICS structure, p. 10](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=10)

**NAICS level:** Sector, 2 digits. **Fit: R.** [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [52 — Finance and Insurance](https://www.census.gov/naics/?input=52&year=2022&details=52); [53 — Real Estate and Rental and Leasing](https://www.census.gov/naics/?input=53&year=2022&details=53); [55 — Management of Companies and Enterprises](https://www.census.gov/naics/?input=55&year=2022&details=55)

**Sector decision:** Most candidates lie in NAICS 52. Holdings and financial information introduce other sectors, and those cases require business-model review.

### 4010 — Banks

**GICS level:** Industry group, 4 digits. [GICS structure, p. 10](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=10)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [522 — Credit Intermediation and Related Activities](https://www.census.gov/naics/?input=522&year=2022&details=522)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 401010 — Banks

**GICS level:** Industry, 6 digits. [GICS structure, p. 10](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=10)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5221 — Depository Credit Intermediation](https://www.census.gov/naics/?input=5221&year=2022&details=5221)

##### 40101010 — Diversified Banks

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52211 — Commercial Banking](https://www.census.gov/naics/?input=52211&year=2022&details=52211)

**Selected U.S. refinements (6 digits):** [522110 — Commercial Banking](https://www.census.gov/naics/?input=522110&year=2022&details=522110)

**Decision / limits:** Commercial banking; NAICS does not distinguish diversified banks from regional banks.

##### 40101015 — Regional Banks

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52211 — Commercial Banking](https://www.census.gov/naics/?input=52211&year=2022&details=52211)

**Selected U.S. refinements (6 digits):** [522110 — Commercial Banking](https://www.census.gov/naics/?input=522110&year=2022&details=522110)

**Decision / limits:** Same commercial banking code; geographic footprint must be established separately.

### 4020 — Financial Services

**GICS level:** Industry group, 4 digits. [GICS structure, p. 10](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=10)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [519 — Web Search Portals, Libraries, Archives, and Other Information Services](https://www.census.gov/naics/?input=519&year=2022&details=519); [521 — Monetary Authorities-Central Bank](https://www.census.gov/naics/?input=521&year=2022&details=521); [522 — Credit Intermediation and Related Activities](https://www.census.gov/naics/?input=522&year=2022&details=522); [523 — Securities, Commodity Contracts, and Other Financial Investments and Related Activities](https://www.census.gov/naics/?input=523&year=2022&details=523); [524 — Insurance Carriers and Related Activities](https://www.census.gov/naics/?input=524&year=2022&details=524); [525 — Funds, Trusts, and Other Financial Vehicles](https://www.census.gov/naics/?input=525&year=2022&details=525); [532 — Rental and Leasing Services](https://www.census.gov/naics/?input=532&year=2022&details=532); [551 — Management of Companies and Enterprises](https://www.census.gov/naics/?input=551&year=2022&details=551)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 402010 — Financial Services

**GICS level:** Industry, 6 digits. [GICS structure, p. 10](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=10)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5211 — Monetary Authorities-Central Bank](https://www.census.gov/naics/?input=5211&year=2022&details=5211); [5221 — Depository Credit Intermediation](https://www.census.gov/naics/?input=5221&year=2022&details=5221); [5222 — Nondepository Credit Intermediation](https://www.census.gov/naics/?input=5222&year=2022&details=5222); [5223 — Activities Related to Credit Intermediation](https://www.census.gov/naics/?input=5223&year=2022&details=5223); [5231 — Securities and Commodity Contracts Intermediation and Brokerage](https://www.census.gov/naics/?input=5231&year=2022&details=5231); [5232 — Securities and Commodity Exchanges](https://www.census.gov/naics/?input=5232&year=2022&details=5232); [5239 — Other Financial Investment Activities](https://www.census.gov/naics/?input=5239&year=2022&details=5239); [5241 — Insurance Carriers](https://www.census.gov/naics/?input=5241&year=2022&details=5241); [5324 — Commercial and Industrial Machinery and Equipment Rental and Leasing](https://www.census.gov/naics/?input=5324&year=2022&details=5324); [5511 — Management of Companies and Enterprises](https://www.census.gov/naics/?input=5511&year=2022&details=5511)

##### 40201020 — Diversified Financial Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52211 — Commercial Banking](https://www.census.gov/naics/?input=52211&year=2022&details=52211); [52213 — Credit Unions](https://www.census.gov/naics/?input=52213&year=2022&details=52213); [52218 — Savings Institutions and Other Depository Credit Intermediation](https://www.census.gov/naics/?input=52218&year=2022&details=52218); [52221 — Credit Card Issuing](https://www.census.gov/naics/?input=52221&year=2022&details=52221); [52222 — Sales Financing](https://www.census.gov/naics/?input=52222&year=2022&details=52222); [52229 — Other Nondepository Credit Intermediation](https://www.census.gov/naics/?input=52229&year=2022&details=52229); [52231 — Mortgage and Nonmortgage Loan Brokers](https://www.census.gov/naics/?input=52231&year=2022&details=52231); [52232 — Financial Transactions Processing, Reserve, and Clearinghouse Activities](https://www.census.gov/naics/?input=52232&year=2022&details=52232); [52239 — Other Activities Related to Credit Intermediation](https://www.census.gov/naics/?input=52239&year=2022&details=52239); [52315 — Investment Banking and Securities Intermediation](https://www.census.gov/naics/?input=52315&year=2022&details=52315); [52316 — Commodity Contracts Intermediation](https://www.census.gov/naics/?input=52316&year=2022&details=52316); [52321 — Securities and Commodity Exchanges](https://www.census.gov/naics/?input=52321&year=2022&details=52321); [52391 — Miscellaneous Intermediation](https://www.census.gov/naics/?input=52391&year=2022&details=52391); [52394 — Portfolio Management and Investment Advice](https://www.census.gov/naics/?input=52394&year=2022&details=52394); [52399 — All Other Financial Investment Activities](https://www.census.gov/naics/?input=52399&year=2022&details=52399); [52411 — Direct Life, Health, and Medical Insurance Carriers](https://www.census.gov/naics/?input=52411&year=2022&details=52411); [52412 — Direct Insurance (except Life, Health, and Medical) Carriers](https://www.census.gov/naics/?input=52412&year=2022&details=52412); [52413 — Reinsurance Carriers](https://www.census.gov/naics/?input=52413&year=2022&details=52413)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Diversified banking, capital markets and insurance operations require multiple establishment activities, not one company-wide NAICS code.

##### 40201030 — Multi-Sector Holdings

**GICS level:** Sub-industry, 8 digits. **Activity assessment: X.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: X.** [55111 — Management of Companies and Enterprises](https://www.census.gov/naics/?input=55111&year=2022&details=55111)

**Selected U.S. refinements (6 digits):** [551112 — Offices of Other Holding Companies](https://www.census.gov/naics/?input=551112&year=2022&details=551112)

**Decision / limits:** Holding-company proxy; actual portfolio companies require their own activity codes.

##### 40201040 — Specialized Finance

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52111 — Monetary Authorities-Central Bank](https://www.census.gov/naics/?input=52111&year=2022&details=52111); [52229 — Other Nondepository Credit Intermediation](https://www.census.gov/naics/?input=52229&year=2022&details=52229); [52239 — Other Activities Related to Credit Intermediation](https://www.census.gov/naics/?input=52239&year=2022&details=52239); [52391 — Miscellaneous Intermediation](https://www.census.gov/naics/?input=52391&year=2022&details=52391); [53241 — Construction, Transportation, Mining, and Forestry Machinery and Equipment Rental and Leasing](https://www.census.gov/naics/?input=53241&year=2022&details=53241)

**Selected U.S. refinements (6 digits):** [521110 — Monetary Authorities-Central Bank](https://www.census.gov/naics/?input=521110&year=2022&details=521110); [522299 — International, Secondary Market, and All Other Nondepository Credit Intermediation](https://www.census.gov/naics/?input=522299&year=2022&details=522299); [522390 — Other Activities Related to Credit Intermediation](https://www.census.gov/naics/?input=522390&year=2022&details=522390); [523910 — Miscellaneous Intermediation](https://www.census.gov/naics/?input=523910&year=2022&details=523910)

**Decision / limits:** Specialized finance, central banking and selected leasing activities; ownership/finance versus operating rental model must determine the applicable code.

##### 40201050 — Commercial & Residential Mortgage Finance

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52229 — Other Nondepository Credit Intermediation](https://www.census.gov/naics/?input=52229&year=2022&details=52229); [52231 — Mortgage and Nonmortgage Loan Brokers](https://www.census.gov/naics/?input=52231&year=2022&details=52231)

**Selected U.S. refinements (6 digits):** [522292 — Real Estate Credit](https://www.census.gov/naics/?input=522292&year=2022&details=522292); [522310 — Mortgage and Nonmortgage Loan Brokers](https://www.census.gov/naics/?input=522310&year=2022&details=522310)

**Decision / limits:** Real estate credit and mortgage brokerage; not property ownership.

##### 40201060 — Transaction & Payment Processing Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [52232 — Financial Transactions Processing, Reserve, and Clearinghouse Activities](https://www.census.gov/naics/?input=52232&year=2022&details=52232)

**Selected U.S. refinements (6 digits):** [522320 — Financial Transactions Processing, Reserve, and Clearinghouse Activities](https://www.census.gov/naics/?input=522320&year=2022&details=522320)

**Decision / limits:** Payment processing and clearing; lending belongs to separate finance categories.

#### 402020 — Consumer Finance

**GICS level:** Industry, 6 digits. [GICS structure, p. 10](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=10)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5222 — Nondepository Credit Intermediation](https://www.census.gov/naics/?input=5222&year=2022&details=5222)

##### 40202010 — Consumer Finance

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52221 — Credit Card Issuing](https://www.census.gov/naics/?input=52221&year=2022&details=52221); [52222 — Sales Financing](https://www.census.gov/naics/?input=52222&year=2022&details=52222); [52229 — Other Nondepository Credit Intermediation](https://www.census.gov/naics/?input=52229&year=2022&details=52229)

**Selected U.S. refinements (6 digits):** [522210 — Credit Card Issuing](https://www.census.gov/naics/?input=522210&year=2022&details=522210); [522220 — Sales Financing](https://www.census.gov/naics/?input=522220&year=2022&details=522220); [522291 — Consumer Lending](https://www.census.gov/naics/?input=522291&year=2022&details=522291)

**Decision / limits:** Credit cards, sales finance and consumer lending.

#### 402030 — Capital Markets

**GICS level:** Industry, 6 digits. [GICS structure, p. 10](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=10)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5192 — Web Search Portals, Libraries, Archives, and Other Information Services](https://www.census.gov/naics/?input=5192&year=2022&details=5192); [5231 — Securities and Commodity Contracts Intermediation and Brokerage](https://www.census.gov/naics/?input=5231&year=2022&details=5231); [5232 — Securities and Commodity Exchanges](https://www.census.gov/naics/?input=5232&year=2022&details=5232); [5239 — Other Financial Investment Activities](https://www.census.gov/naics/?input=5239&year=2022&details=5239)

##### 40203010 — Asset Management & Custody Banks

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52394 — Portfolio Management and Investment Advice](https://www.census.gov/naics/?input=52394&year=2022&details=52394); [52399 — All Other Financial Investment Activities](https://www.census.gov/naics/?input=52399&year=2022&details=52399)

**Selected U.S. refinements (6 digits):** [523940 — Portfolio Management and Investment Advice](https://www.census.gov/naics/?input=523940&year=2022&details=523940); [523991 — Trust, Fiduciary, and Custody Activities](https://www.census.gov/naics/?input=523991&year=2022&details=523991)

**Decision / limits:** Investment management/advice and custody; affiliated banking establishments may need banking codes.

##### 40203020 — Investment Banking & Brokerage

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [52315 — Investment Banking and Securities Intermediation](https://www.census.gov/naics/?input=52315&year=2022&details=52315); [52316 — Commodity Contracts Intermediation](https://www.census.gov/naics/?input=52316&year=2022&details=52316)

**Selected U.S. refinements (6 digits):** [523150 — Investment Banking and Securities Intermediation](https://www.census.gov/naics/?input=523150&year=2022&details=523150); [523160 — Commodity Contracts Intermediation](https://www.census.gov/naics/?input=523160&year=2022&details=523160)

**Decision / limits:** Securities and commodity intermediation; underwriting/brokerage distinctions are combined.

##### 40203030 — Diversified Capital Markets

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52315 — Investment Banking and Securities Intermediation](https://www.census.gov/naics/?input=52315&year=2022&details=52315); [52316 — Commodity Contracts Intermediation](https://www.census.gov/naics/?input=52316&year=2022&details=52316); [52321 — Securities and Commodity Exchanges](https://www.census.gov/naics/?input=52321&year=2022&details=52321); [52391 — Miscellaneous Intermediation](https://www.census.gov/naics/?input=52391&year=2022&details=52391); [52394 — Portfolio Management and Investment Advice](https://www.census.gov/naics/?input=52394&year=2022&details=52394); [52399 — All Other Financial Investment Activities](https://www.census.gov/naics/?input=52399&year=2022&details=52399)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Diversified capital markets activities require multiple NAICS categories.

##### 40203040 — Financial Exchanges & Data

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51929 — Web Search Portals and All Other Information Services](https://www.census.gov/naics/?input=51929&year=2022&details=51929); [52321 — Securities and Commodity Exchanges](https://www.census.gov/naics/?input=52321&year=2022&details=52321)

**Selected U.S. refinements (6 digits):** [519290 — Web Search Portals and All Other Information Services](https://www.census.gov/naics/?input=519290&year=2022&details=519290); [523210 — Securities and Commodity Exchanges](https://www.census.gov/naics/?input=523210&year=2022&details=523210)

**Decision / limits:** Exchanges are direct; financial information is only a subset of other information services.

#### 402040 — Mortgage Real Estate Investment Trusts (REITs)

**GICS level:** Industry, 6 digits. [GICS structure, p. 10](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=10)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5222 — Nondepository Credit Intermediation](https://www.census.gov/naics/?input=5222&year=2022&details=5222); [5259 — Other Investment Pools and Funds](https://www.census.gov/naics/?input=5259&year=2022&details=5259)

##### 40204010 — Mortgage REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52229 — Other Nondepository Credit Intermediation](https://www.census.gov/naics/?input=52229&year=2022&details=52229); [52599 — Other Financial Vehicles](https://www.census.gov/naics/?input=52599&year=2022&details=52599)

**Selected U.S. refinements (6 digits):** [522292 — Real Estate Credit](https://www.census.gov/naics/?input=522292&year=2022&details=522292); [525990 — Other Financial Vehicles](https://www.census.gov/naics/?input=525990&year=2022&details=525990)

**Decision / limits:** Vehicle-level mortgage investing versus loan origination; use 525990 for relevant investment vehicles, 522292 only for lending establishments.

### 4030 — Insurance

**GICS level:** Industry group, 4 digits. [GICS structure, p. 10](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=10)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [524 — Insurance Carriers and Related Activities](https://www.census.gov/naics/?input=524&year=2022&details=524)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 403010 — Insurance

**GICS level:** Industry, 6 digits. [GICS structure, p. 10](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=10)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5241 — Insurance Carriers](https://www.census.gov/naics/?input=5241&year=2022&details=5241); [5242 — Agencies, Brokerages, and Other Insurance Related Activities](https://www.census.gov/naics/?input=5242&year=2022&details=5242)

##### 40301010 — Insurance Brokers

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [52421 — Insurance Agencies and Brokerages](https://www.census.gov/naics/?input=52421&year=2022&details=52421)

**Selected U.S. refinements (6 digits):** [524210 — Insurance Agencies and Brokerages](https://www.census.gov/naics/?input=524210&year=2022&details=524210)

**Decision / limits:** Insurance agencies and brokers.

##### 40301020 — Life & Health Insurance

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [52411 — Direct Life, Health, and Medical Insurance Carriers](https://www.census.gov/naics/?input=52411&year=2022&details=52411)

**Selected U.S. refinements (6 digits):** [524113 — Direct Life Insurance Carriers](https://www.census.gov/naics/?input=524113&year=2022&details=524113); [524114 — Direct Health and Medical Insurance Carriers](https://www.census.gov/naics/?input=524114&year=2022&details=524114)

**Decision / limits:** Life and health insurance; some health plans are GICS Managed Health Care instead.

##### 40301030 — Multi-line Insurance

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52411 — Direct Life, Health, and Medical Insurance Carriers](https://www.census.gov/naics/?input=52411&year=2022&details=52411); [52412 — Direct Insurance (except Life, Health, and Medical) Carriers](https://www.census.gov/naics/?input=52412&year=2022&details=52412)

**Selected U.S. refinements (6 digits):** [524113 — Direct Life Insurance Carriers](https://www.census.gov/naics/?input=524113&year=2022&details=524113); [524114 — Direct Health and Medical Insurance Carriers](https://www.census.gov/naics/?input=524114&year=2022&details=524114); [524126 — Direct Property and Casualty Insurance Carriers](https://www.census.gov/naics/?input=524126&year=2022&details=524126); [524128 — Other Direct Insurance (except Life, Health, and Medical) Carriers](https://www.census.gov/naics/?input=524128&year=2022&details=524128)

**Decision / limits:** Multiple lines require a portfolio of insurance activities; NAICS does not encode multiline strategy.

##### 40301040 — Property & Casualty Insurance

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [52412 — Direct Insurance (except Life, Health, and Medical) Carriers](https://www.census.gov/naics/?input=52412&year=2022&details=52412)

**Selected U.S. refinements (6 digits):** [524126 — Direct Property and Casualty Insurance Carriers](https://www.census.gov/naics/?input=524126&year=2022&details=524126); [524127 — Direct Title Insurance Carriers](https://www.census.gov/naics/?input=524127&year=2022&details=524127); [524128 — Other Direct Insurance (except Life, Health, and Medical) Carriers](https://www.census.gov/naics/?input=524128&year=2022&details=524128)

**Decision / limits:** Property/casualty and related nonlife insurance; confirm title/specialty business classification.

##### 40301050 — Reinsurance

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [52413 — Reinsurance Carriers](https://www.census.gov/naics/?input=52413&year=2022&details=52413)

**Selected U.S. refinements (6 digits):** [524130 — Reinsurance Carriers](https://www.census.gov/naics/?input=524130&year=2022&details=524130)

**Decision / limits:** Reinsurance carriers.

<a id="gics-45"></a>

## 45 — Information Technology

**GICS level:** Sector, 2 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Sector, 2 digits. **Fit: R.** [31-33 — Manufacturing](https://www.census.gov/naics/?input=31-33&year=2022&details=31-33); [42 — Wholesale Trade](https://www.census.gov/naics/?input=42&year=2022&details=42); [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [54 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=54&year=2022&details=54)

**Sector decision:** Technology production, publishing, hosting and consulting sit in different NAICS sectors. Industry-specific software may sit in another GICS sector while sharing the same NAICS code.

### 4510 — Software & Services

**GICS level:** Industry group, 4 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [513 — Publishing Industries](https://www.census.gov/naics/?input=513&year=2022&details=513); [517 — Telecommunications](https://www.census.gov/naics/?input=517&year=2022&details=517); [518 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=518&year=2022&details=518); [541 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=541&year=2022&details=541)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 451020 — IT Services

**GICS level:** Industry, 6 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5178 — All Other Telecommunications](https://www.census.gov/naics/?input=5178&year=2022&details=5178); [5182 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=5182&year=2022&details=5182); [5415 — Computer Systems Design and Related Services](https://www.census.gov/naics/?input=5415&year=2022&details=5415)

##### 45102010 — IT Consulting & Other Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [54151 — Computer Systems Design and Related Services](https://www.census.gov/naics/?input=54151&year=2022&details=54151)

**Selected U.S. refinements (6 digits):** [541511 — Custom Computer Programming Services](https://www.census.gov/naics/?input=541511&year=2022&details=541511); [541512 — Computer Systems Design Services](https://www.census.gov/naics/?input=541512&year=2022&details=541512); [541513 — Computer Facilities Management Services](https://www.census.gov/naics/?input=541513&year=2022&details=541513); [541519 — Other Computer Related Services](https://www.census.gov/naics/?input=541519&year=2022&details=541519)

**Decision / limits:** Programming, systems design and IT support; exclude industry-specific GICS assignments where applicable.

##### 45102030 — Internet Services & Infrastructure

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51781 — All Other Telecommunications](https://www.census.gov/naics/?input=51781&year=2022&details=51781); [51821 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=51821&year=2022&details=51821)

**Selected U.S. refinements (6 digits):** [517810 — All Other Telecommunications](https://www.census.gov/naics/?input=517810&year=2022&details=517810); [518210 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=518210&year=2022&details=518210)

**Decision / limits:** Cloud/hosting and related infrastructure; telecommunications and outsourced processing overlap other GICS groups.

#### 451030 — Software

**GICS level:** Industry, 6 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5132 — Software Publishers](https://www.census.gov/naics/?input=5132&year=2022&details=5132)

##### 45103010 — Application Software

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51321 — Software Publishers](https://www.census.gov/naics/?input=51321&year=2022&details=51321)

**Selected U.S. refinements (6 digits):** [513210 — Software Publishers](https://www.census.gov/naics/?input=513210&year=2022&details=513210)

**Decision / limits:** Application publishers share NAICS with systems software and game publishers; filter by software purpose.

##### 45103020 — Systems Software

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51321 — Software Publishers](https://www.census.gov/naics/?input=51321&year=2022&details=51321)

**Selected U.S. refinements (6 digits):** [513210 — Software Publishers](https://www.census.gov/naics/?input=513210&year=2022&details=513210)

**Decision / limits:** Operating systems/infrastructure software cannot be separated from applications using NAICS alone.

### 4520 — Technology Hardware & Equipment

**GICS level:** Industry group, 4 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [334 — Computer and Electronic Product Manufacturing](https://www.census.gov/naics/?input=334&year=2022&details=334); [423 — Merchant Wholesalers, Durable Goods](https://www.census.gov/naics/?input=423&year=2022&details=423)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 452010 — Communications Equipment

**GICS level:** Industry, 6 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3342 — Communications Equipment Manufacturing](https://www.census.gov/naics/?input=3342&year=2022&details=3342)

##### 45201020 — Communications Equipment

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [33421 — Telephone Apparatus Manufacturing](https://www.census.gov/naics/?input=33421&year=2022&details=33421); [33422 — Radio and Television Broadcasting and Wireless Communications Equipment Manufacturing](https://www.census.gov/naics/?input=33422&year=2022&details=33422); [33429 — Other Communications Equipment Manufacturing](https://www.census.gov/naics/?input=33429&year=2022&details=33429)

**Selected U.S. refinements (6 digits):** [334210 — Telephone Apparatus Manufacturing](https://www.census.gov/naics/?input=334210&year=2022&details=334210); [334220 — Radio and Television Broadcasting and Wireless Communications Equipment Manufacturing](https://www.census.gov/naics/?input=334220&year=2022&details=334220); [334290 — Other Communications Equipment Manufacturing](https://www.census.gov/naics/?input=334290&year=2022&details=334290)

**Decision / limits:** Communications equipment manufacture; carrier services are separate.

#### 452020 — Technology Hardware, Storage & Peripherals

**GICS level:** Industry, 6 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3341 — Computer and Peripheral Equipment Manufacturing](https://www.census.gov/naics/?input=3341&year=2022&details=3341)

##### 45202030 — Technology Hardware, Storage & Peripherals

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [33411 — Computer and Peripheral Equipment Manufacturing](https://www.census.gov/naics/?input=33411&year=2022&details=33411)

**Selected U.S. refinements (6 digits):** [334111 — Electronic Computer Manufacturing](https://www.census.gov/naics/?input=334111&year=2022&details=334111); [334112 — Computer Storage Device Manufacturing](https://www.census.gov/naics/?input=334112&year=2022&details=334112); [334118 — Computer Terminal and Other Computer Peripheral Equipment Manufacturing](https://www.census.gov/naics/?input=334118&year=2022&details=334118)

**Decision / limits:** Computer, storage and peripheral manufacture.

#### 452030 — Electronic Equipment, Instruments & Components

**GICS level:** Industry, 6 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3344 — Semiconductor and Other Electronic Component Manufacturing](https://www.census.gov/naics/?input=3344&year=2022&details=3344); [3345 — Navigational, Measuring, Electromedical, and Control Instruments Manufacturing](https://www.census.gov/naics/?input=3345&year=2022&details=3345); [4234 — Professional and Commercial Equipment and Supplies Merchant Wholesalers](https://www.census.gov/naics/?input=4234&year=2022&details=4234); [4236 — Household Appliances and Electrical and Electronic Goods Merchant Wholesalers](https://www.census.gov/naics/?input=4236&year=2022&details=4236)

##### 45203010 — Electronic Equipment & Instruments

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33451 — Navigational, Measuring, Electromedical, and Control Instruments Manufacturing](https://www.census.gov/naics/?input=33451&year=2022&details=33451)

**Selected U.S. refinements (6 digits):** [334511 — Search, Detection, Navigation, Guidance, Aeronautical, and Nautical System and Instrument Manufacturing](https://www.census.gov/naics/?input=334511&year=2022&details=334511); [334512 — Automatic Environmental Control Manufacturing for Residential, Commercial, and Appliance Use](https://www.census.gov/naics/?input=334512&year=2022&details=334512); [334513 — Instruments and Related Products Manufacturing for Measuring, Displaying, and Controlling Industrial Process Variables](https://www.census.gov/naics/?input=334513&year=2022&details=334513); [334514 — Totalizing Fluid Meter and Counting Device Manufacturing](https://www.census.gov/naics/?input=334514&year=2022&details=334514); [334515 — Instrument Manufacturing for Measuring and Testing Electricity and Electrical Signals](https://www.census.gov/naics/?input=334515&year=2022&details=334515); [334519 — Other Measuring and Controlling Device Manufacturing](https://www.census.gov/naics/?input=334519&year=2022&details=334519)

**Decision / limits:** Electronic instruments; exclude medical, life-science or defense-focused businesses assigned elsewhere.

##### 45203015 — Electronic Components

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33441 — Semiconductor and Other Electronic Component Manufacturing](https://www.census.gov/naics/?input=33441&year=2022&details=33441)

**Selected U.S. refinements (6 digits):** [334416 — Capacitor, Resistor, Coil, Transformer, and Other Inductor Manufacturing](https://www.census.gov/naics/?input=334416&year=2022&details=334416); [334417 — Electronic Connector Manufacturing](https://www.census.gov/naics/?input=334417&year=2022&details=334417); [334418 — Printed Circuit Assembly (Electronic Assembly) Manufacturing](https://www.census.gov/naics/?input=334418&year=2022&details=334418); [334419 — Other Electronic Component Manufacturing](https://www.census.gov/naics/?input=334419&year=2022&details=334419)

**Decision / limits:** Electronic components and assemblies; semiconductor specialists are treated separately.

##### 45203020 — Electronic Manufacturing Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33441 — Semiconductor and Other Electronic Component Manufacturing](https://www.census.gov/naics/?input=33441&year=2022&details=33441)

**Selected U.S. refinements (6 digits):** [334418 — Printed Circuit Assembly (Electronic Assembly) Manufacturing](https://www.census.gov/naics/?input=334418&year=2022&details=334418); [334419 — Other Electronic Component Manufacturing](https://www.census.gov/naics/?input=334419&year=2022&details=334419)

**Decision / limits:** Contract manufacturing is a business model; product-based NAICS cannot distinguish it from own-brand manufacture.

##### 45203030 — Technology Distributors

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [42342 — Office Equipment Merchant Wholesalers](https://www.census.gov/naics/?input=42342&year=2022&details=42342); [42343 — Computer and Computer Peripheral Equipment and Software Merchant Wholesalers](https://www.census.gov/naics/?input=42343&year=2022&details=42343); [42369 — Other Electronic Parts and Equipment Merchant Wholesalers](https://www.census.gov/naics/?input=42369&year=2022&details=42369)

**Selected U.S. refinements (6 digits):** [423420 — Office Equipment Merchant Wholesalers](https://www.census.gov/naics/?input=423420&year=2022&details=423420); [423430 — Computer and Computer Peripheral Equipment and Software Merchant Wholesalers](https://www.census.gov/naics/?input=423430&year=2022&details=423430); [423690 — Other Electronic Parts and Equipment Merchant Wholesalers](https://www.census.gov/naics/?input=423690&year=2022&details=423690)

**Decision / limits:** Office/IT/electronic distribution; some products fall outside the GICS technology scope.

### 4530 — Semiconductors & Semiconductor Equipment

**GICS level:** Industry group, 4 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [325 — Chemical Manufacturing](https://www.census.gov/naics/?input=325&year=2022&details=325); [333 — Machinery Manufacturing](https://www.census.gov/naics/?input=333&year=2022&details=333); [334 — Computer and Electronic Product Manufacturing](https://www.census.gov/naics/?input=334&year=2022&details=334)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 453010 — Semiconductors & Semiconductor Equipment

**GICS level:** Industry, 6 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [3251 — Basic Chemical Manufacturing](https://www.census.gov/naics/?input=3251&year=2022&details=3251); [3332 — Industrial Machinery Manufacturing](https://www.census.gov/naics/?input=3332&year=2022&details=3332); [3344 — Semiconductor and Other Electronic Component Manufacturing](https://www.census.gov/naics/?input=3344&year=2022&details=3344)

##### 45301010 — Semiconductor Materials & Equipment

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [32518 — Other Basic Inorganic Chemical Manufacturing](https://www.census.gov/naics/?input=32518&year=2022&details=32518); [33324 — Industrial Machinery Manufacturing](https://www.census.gov/naics/?input=33324&year=2022&details=33324)

**Selected U.S. refinements (6 digits):** [325180 — Other Basic Inorganic Chemical Manufacturing](https://www.census.gov/naics/?input=325180&year=2022&details=325180); [333242 — Semiconductor Machinery Manufacturing](https://www.census.gov/naics/?input=333242&year=2022&details=333242)

**Decision / limits:** Chipmaking machinery is direct; semiconductor materials are a restricted slice of inorganic chemicals and may need further codes.

##### 45301020 — Semiconductors

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [33441 — Semiconductor and Other Electronic Component Manufacturing](https://www.census.gov/naics/?input=33441&year=2022&details=33441)

**Selected U.S. refinements (6 digits):** [334413 — Semiconductor and Related Device Manufacturing](https://www.census.gov/naics/?input=334413&year=2022&details=334413)

**Decision / limits:** Semiconductors share NAICS with related devices; NAICS does not preserve all GICS product/business distinctions.

<a id="gics-50"></a>

## 50 — Communication Services

**GICS level:** Sector, 2 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Sector, 2 digits. **Fit: R.** [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [54 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=54&year=2022&details=54); [71 — Arts, Entertainment, and Recreation](https://www.census.gov/naics/?input=71&year=2022&details=71)

**Sector decision:** Content and connectivity are combined in GICS. Advertising is a professional service in NAICS, and game publishing shares software codes with Information Technology.

### 5010 — Telecommunication Services

**GICS level:** Industry group, 4 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [517 — Telecommunications](https://www.census.gov/naics/?input=517&year=2022&details=517)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 501010 — Diversified Telecommunication Services

**GICS level:** Industry, 6 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5171 — Wired and Wireless Telecommunications (except Satellite)](https://www.census.gov/naics/?input=5171&year=2022&details=5171); [5174 — Satellite Telecommunications](https://www.census.gov/naics/?input=5174&year=2022&details=5174); [5178 — All Other Telecommunications](https://www.census.gov/naics/?input=5178&year=2022&details=5178)

##### 50101010 — Alternative Carriers

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51712 — Telecommunications Resellers and Agents for Wireless Telecommunication Services](https://www.census.gov/naics/?input=51712&year=2022&details=51712); [51781 — All Other Telecommunications](https://www.census.gov/naics/?input=51781&year=2022&details=51781)

**Selected U.S. refinements (6 digits):** [517121 — Telecommunications Resellers](https://www.census.gov/naics/?input=517121&year=2022&details=517121); [517810 — All Other Telecommunications](https://www.census.gov/naics/?input=517810&year=2022&details=517810)

**Decision / limits:** Resellers and other carriers; alternative-carrier business model must be verified.

##### 50101020 — Integrated Telecommunication Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51711 — Wired and Wireless Telecommunications Carriers (except Satellite)](https://www.census.gov/naics/?input=51711&year=2022&details=51711); [51741 — Satellite Telecommunications](https://www.census.gov/naics/?input=51741&year=2022&details=51741)

**Selected U.S. refinements (6 digits):** [517111 — Wired Telecommunications Carriers](https://www.census.gov/naics/?input=517111&year=2022&details=517111); [517112 — Wireless Telecommunications Carriers (except Satellite)](https://www.census.gov/naics/?input=517112&year=2022&details=517112); [517410 — Satellite Telecommunications](https://www.census.gov/naics/?input=517410&year=2022&details=517410)

**Decision / limits:** Integrated carriers span wired, wireless and satellite activities; no integrated-company NAICS code.

#### 501020 — Wireless Telecommunication Services

**GICS level:** Industry, 6 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5171 — Wired and Wireless Telecommunications (except Satellite)](https://www.census.gov/naics/?input=5171&year=2022&details=5171)

##### 50102010 — Wireless Telecommunication Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51711 — Wired and Wireless Telecommunications Carriers (except Satellite)](https://www.census.gov/naics/?input=51711&year=2022&details=51711)

**Selected U.S. refinements (6 digits):** [517112 — Wireless Telecommunications Carriers (except Satellite)](https://www.census.gov/naics/?input=517112&year=2022&details=517112)

**Decision / limits:** Wireless carriers except satellite.

### 5020 — Media & Entertainment

**GICS level:** Industry group, 4 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [512 — Motion Picture and Sound Recording Industries](https://www.census.gov/naics/?input=512&year=2022&details=512); [513 — Publishing Industries](https://www.census.gov/naics/?input=513&year=2022&details=513); [516 — Broadcasting and Content Providers](https://www.census.gov/naics/?input=516&year=2022&details=516); [517 — Telecommunications](https://www.census.gov/naics/?input=517&year=2022&details=517); [519 — Web Search Portals, Libraries, Archives, and Other Information Services](https://www.census.gov/naics/?input=519&year=2022&details=519); [541 — Professional, Scientific, and Technical Services](https://www.census.gov/naics/?input=541&year=2022&details=541); [711 — Performing Arts, Spectator Sports, and Related Industries](https://www.census.gov/naics/?input=711&year=2022&details=711)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 502010 — Media

**GICS level:** Industry, 6 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5131 — Newspaper, Periodical, Book, and Directory Publishers](https://www.census.gov/naics/?input=5131&year=2022&details=5131); [5161 — Radio and Television Broadcasting Stations](https://www.census.gov/naics/?input=5161&year=2022&details=5161); [5162 — Media Streaming Distribution Services, Social Networks, and Other Media Networks and Content Providers](https://www.census.gov/naics/?input=5162&year=2022&details=5162); [5171 — Wired and Wireless Telecommunications (except Satellite)](https://www.census.gov/naics/?input=5171&year=2022&details=5171); [5174 — Satellite Telecommunications](https://www.census.gov/naics/?input=5174&year=2022&details=5174); [5418 — Advertising, Public Relations, and Related Services](https://www.census.gov/naics/?input=5418&year=2022&details=5418)

##### 50201010 — Advertising

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [54181 — Advertising Agencies](https://www.census.gov/naics/?input=54181&year=2022&details=54181); [54182 — Public Relations Agencies](https://www.census.gov/naics/?input=54182&year=2022&details=54182); [54183 — Media Buying Agencies](https://www.census.gov/naics/?input=54183&year=2022&details=54183); [54184 — Media Representatives](https://www.census.gov/naics/?input=54184&year=2022&details=54184); [54185 — Indoor and Outdoor Display Advertising](https://www.census.gov/naics/?input=54185&year=2022&details=54185); [54186 — Direct Mail Advertising](https://www.census.gov/naics/?input=54186&year=2022&details=54186); [54187 — Advertising Material Distribution Services](https://www.census.gov/naics/?input=54187&year=2022&details=54187); [54189 — Other Services Related to Advertising](https://www.census.gov/naics/?input=54189&year=2022&details=54189)

**Selected U.S. refinements (6 digits):** [541810 — Advertising Agencies](https://www.census.gov/naics/?input=541810&year=2022&details=541810); [541820 — Public Relations Agencies](https://www.census.gov/naics/?input=541820&year=2022&details=541820); [541830 — Media Buying Agencies](https://www.census.gov/naics/?input=541830&year=2022&details=541830); [541840 — Media Representatives](https://www.census.gov/naics/?input=541840&year=2022&details=541840); [541850 — Indoor and Outdoor Display Advertising](https://www.census.gov/naics/?input=541850&year=2022&details=541850); [541860 — Direct Mail Advertising](https://www.census.gov/naics/?input=541860&year=2022&details=541860); [541870 — Advertising Material Distribution Services](https://www.census.gov/naics/?input=541870&year=2022&details=541870); [541890 — Other Services Related to Advertising](https://www.census.gov/naics/?input=541890&year=2022&details=541890)

**Decision / limits:** Advertising and related services; ownership of billboard real estate is separate.

##### 50201020 — Broadcasting

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [51611 — Radio Broadcasting Stations](https://www.census.gov/naics/?input=51611&year=2022&details=51611); [51612 — Television Broadcasting Stations](https://www.census.gov/naics/?input=51612&year=2022&details=51612)

**Selected U.S. refinements (6 digits):** [516110 — Radio Broadcasting Stations](https://www.census.gov/naics/?input=516110&year=2022&details=516110); [516120 — Television Broadcasting Stations](https://www.census.gov/naics/?input=516120&year=2022&details=516120)

**Decision / limits:** Radio and television broadcasting.

##### 50201030 — Cable & Satellite

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51621 — Media Streaming Distribution Services, Social Networks, and Other Media Networks and Content Providers](https://www.census.gov/naics/?input=51621&year=2022&details=51621); [51711 — Wired and Wireless Telecommunications Carriers (except Satellite)](https://www.census.gov/naics/?input=51711&year=2022&details=51711); [51741 — Satellite Telecommunications](https://www.census.gov/naics/?input=51741&year=2022&details=51741)

**Selected U.S. refinements (6 digits):** [516210 — Media Streaming Distribution Services, Social Networks, and Other Media Networks and Content Providers](https://www.census.gov/naics/?input=516210&year=2022&details=516210); [517111 — Wired Telecommunications Carriers](https://www.census.gov/naics/?input=517111&year=2022&details=517111); [517410 — Satellite Telecommunications](https://www.census.gov/naics/?input=517410&year=2022&details=517410)

**Decision / limits:** Cable distribution, satellite and content networks cross NAICS; apply only relevant operations.

##### 50201040 — Publishing

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [51311 — Newspaper Publishers](https://www.census.gov/naics/?input=51311&year=2022&details=51311); [51312 — Periodical Publishers](https://www.census.gov/naics/?input=51312&year=2022&details=51312); [51313 — Book Publishers](https://www.census.gov/naics/?input=51313&year=2022&details=51313); [51314 — Directory and Mailing List Publishers](https://www.census.gov/naics/?input=51314&year=2022&details=51314); [51319 — Other Publishers](https://www.census.gov/naics/?input=51319&year=2022&details=51319)

**Selected U.S. refinements (6 digits):** [513110 — Newspaper Publishers](https://www.census.gov/naics/?input=513110&year=2022&details=513110); [513120 — Periodical Publishers](https://www.census.gov/naics/?input=513120&year=2022&details=513120); [513130 — Book Publishers](https://www.census.gov/naics/?input=513130&year=2022&details=513130); [513140 — Directory and Mailing List Publishers](https://www.census.gov/naics/?input=513140&year=2022&details=513140); [513191 — Greeting Card Publishers](https://www.census.gov/naics/?input=513191&year=2022&details=513191); [513199 — All Other Publishers](https://www.census.gov/naics/?input=513199&year=2022&details=513199)

**Decision / limits:** Nonsoftware publishing; distinguish content publishing from printing.

#### 502020 — Entertainment

**GICS level:** Industry, 6 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5121 — Motion Picture and Video Industries](https://www.census.gov/naics/?input=5121&year=2022&details=5121); [5122 — Sound Recording Industries](https://www.census.gov/naics/?input=5122&year=2022&details=5122); [5132 — Software Publishers](https://www.census.gov/naics/?input=5132&year=2022&details=5132); [5162 — Media Streaming Distribution Services, Social Networks, and Other Media Networks and Content Providers](https://www.census.gov/naics/?input=5162&year=2022&details=5162); [7111 — Performing Arts Companies](https://www.census.gov/naics/?input=7111&year=2022&details=7111); [7113 — Promoters of Performing Arts, Sports, and Similar Events](https://www.census.gov/naics/?input=7113&year=2022&details=7113)

##### 50202010 — Movies & Entertainment

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51211 — Motion Picture and Video Production](https://www.census.gov/naics/?input=51211&year=2022&details=51211); [51212 — Motion Picture and Video Distribution](https://www.census.gov/naics/?input=51212&year=2022&details=51212); [51213 — Motion Picture and Video Exhibition](https://www.census.gov/naics/?input=51213&year=2022&details=51213); [51219 — Postproduction Services and Other Motion Picture and Video Industries](https://www.census.gov/naics/?input=51219&year=2022&details=51219); [51223 — Music Publishers](https://www.census.gov/naics/?input=51223&year=2022&details=51223); [51224 — Sound Recording Studios](https://www.census.gov/naics/?input=51224&year=2022&details=51224); [51225 — Record Production and Distribution](https://www.census.gov/naics/?input=51225&year=2022&details=51225); [51229 — Other Sound Recording Industries](https://www.census.gov/naics/?input=51229&year=2022&details=51229); [51621 — Media Streaming Distribution Services, Social Networks, and Other Media Networks and Content Providers](https://www.census.gov/naics/?input=51621&year=2022&details=51621); [71111 — Theater Companies and Dinner Theaters](https://www.census.gov/naics/?input=71111&year=2022&details=71111); [71112 — Dance Companies](https://www.census.gov/naics/?input=71112&year=2022&details=71112); [71113 — Musical Groups and Artists](https://www.census.gov/naics/?input=71113&year=2022&details=71113); [71119 — Other Performing Arts Companies](https://www.census.gov/naics/?input=71119&year=2022&details=71119); [71131 — Promoters of Performing Arts, Sports, and Similar Events with Facilities](https://www.census.gov/naics/?input=71131&year=2022&details=71131); [71132 — Promoters of Performing Arts, Sports, and Similar Events without Facilities](https://www.census.gov/naics/?input=71132&year=2022&details=71132)

**Selected U.S. refinements (6 digits):** [516210 — Media Streaming Distribution Services, Social Networks, and Other Media Networks and Content Providers](https://www.census.gov/naics/?input=516210&year=2022&details=516210)

**Decision / limits:** Film, music and entertainment; streaming overlaps social networks in NAICS.

##### 50202020 — Interactive Home Entertainment

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51321 — Software Publishers](https://www.census.gov/naics/?input=51321&year=2022&details=51321)

**Selected U.S. refinements (6 digits):** [513210 — Software Publishers](https://www.census.gov/naics/?input=513210&year=2022&details=513210)

**Decision / limits:** Game publishing is a subset of software publishing; same NAICS as non-game technology software.

#### 502030 — Interactive Media & Services

**GICS level:** Industry, 6 digits. [GICS structure, p. 11](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=11)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5162 — Media Streaming Distribution Services, Social Networks, and Other Media Networks and Content Providers](https://www.census.gov/naics/?input=5162&year=2022&details=5162); [5192 — Web Search Portals, Libraries, Archives, and Other Information Services](https://www.census.gov/naics/?input=5192&year=2022&details=5192)

##### 50203010 — Interactive Media & Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51621 — Media Streaming Distribution Services, Social Networks, and Other Media Networks and Content Providers](https://www.census.gov/naics/?input=51621&year=2022&details=51621); [51929 — Web Search Portals and All Other Information Services](https://www.census.gov/naics/?input=51929&year=2022&details=51929)

**Selected U.S. refinements (6 digits):** [516210 — Media Streaming Distribution Services, Social Networks, and Other Media Networks and Content Providers](https://www.census.gov/naics/?input=516210&year=2022&details=516210); [519290 — Web Search Portals and All Other Information Services](https://www.census.gov/naics/?input=519290&year=2022&details=519290)

**Decision / limits:** Social networks and search portals; both NAICS categories contain activities outside this GICS sub-industry.

<a id="gics-55"></a>

## 55 — Utilities

**GICS level:** Sector, 2 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Sector, 2 digits. **Fit: R.** [22 — Utilities](https://www.census.gov/naics/?input=22&year=2022&details=22)

**Sector decision:** The sector-level activity envelope is concentrated in NAICS 22. At finer levels, regulation, merchant status and generation technology do not always line up.

### 5510 — Utilities

**GICS level:** Industry group, 4 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [221 — Utilities](https://www.census.gov/naics/?input=221&year=2022&details=221)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 551010 — Electric Utilities

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2211 — Electric Power Generation, Transmission and Distribution](https://www.census.gov/naics/?input=2211&year=2022&details=2211)

##### 55101010 — Electric Utilities

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [22111 — Electric Power Generation](https://www.census.gov/naics/?input=22111&year=2022&details=22111); [22112 — Electric Power Transmission, Control, and Distribution](https://www.census.gov/naics/?input=22112&year=2022&details=22112)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Generation and networks; NAICS does not distinguish regulated integrated utilities from merchant generators.

#### 551020 — Gas Utilities

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2212 — Natural Gas Distribution](https://www.census.gov/naics/?input=2212&year=2022&details=2212)

##### 55102010 — Gas Utilities

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [22121 — Natural Gas Distribution](https://www.census.gov/naics/?input=22121&year=2022&details=22121)

**Selected U.S. refinements (6 digits):** [221210 — Natural Gas Distribution](https://www.census.gov/naics/?input=221210&year=2022&details=221210)

**Decision / limits:** Utility gas distribution; extraction and pipelines belong elsewhere.

#### 551030 — Multi-Utilities

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2211 — Electric Power Generation, Transmission and Distribution](https://www.census.gov/naics/?input=2211&year=2022&details=2211); [2212 — Natural Gas Distribution](https://www.census.gov/naics/?input=2212&year=2022&details=2212); [2213 — Water, Sewage and Other Systems](https://www.census.gov/naics/?input=2213&year=2022&details=2213)

##### 55103010 — Multi-Utilities

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [22111 — Electric Power Generation](https://www.census.gov/naics/?input=22111&year=2022&details=22111); [22112 — Electric Power Transmission, Control, and Distribution](https://www.census.gov/naics/?input=22112&year=2022&details=22112); [22121 — Natural Gas Distribution](https://www.census.gov/naics/?input=22121&year=2022&details=22121); [22131 — Water Supply and Irrigation Systems](https://www.census.gov/naics/?input=22131&year=2022&details=22131); [22132 — Sewage Treatment Facilities](https://www.census.gov/naics/?input=22132&year=2022&details=22132); [22133 — Steam and Air-Conditioning Supply](https://www.census.gov/naics/?input=22133&year=2022&details=22133)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Multiple utility activities; NAICS has no multi-utility company code.

#### 551040 — Water Utilities

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2213 — Water, Sewage and Other Systems](https://www.census.gov/naics/?input=2213&year=2022&details=2213)

##### 55104010 — Water Utilities

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [22131 — Water Supply and Irrigation Systems](https://www.census.gov/naics/?input=22131&year=2022&details=22131)

**Selected U.S. refinements (6 digits):** [221310 — Water Supply and Irrigation Systems](https://www.census.gov/naics/?input=221310&year=2022&details=221310)

**Decision / limits:** Water supply; add sewage treatment only when warranted by the actual business.

#### 551050 — Independent Power and Renewable Electricity Producers

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2211 — Electric Power Generation, Transmission and Distribution](https://www.census.gov/naics/?input=2211&year=2022&details=2211)

##### 55105010 — Independent Power Producers & Energy Traders

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [22111 — Electric Power Generation](https://www.census.gov/naics/?input=22111&year=2022&details=22111); [22112 — Electric Power Transmission, Control, and Distribution](https://www.census.gov/naics/?input=22112&year=2022&details=22112)

**Selected U.S. refinements (6 digits):** [221112 — Fossil Fuel Electric Power Generation](https://www.census.gov/naics/?input=221112&year=2022&details=221112); [221113 — Nuclear Electric Power Generation](https://www.census.gov/naics/?input=221113&year=2022&details=221113); [221118 — Other Electric Power Generation](https://www.census.gov/naics/?input=221118&year=2022&details=221118); [221122 — Electric Power Distribution](https://www.census.gov/naics/?input=221122&year=2022&details=221122)

**Decision / limits:** Merchant generation/trading slice; NAICS generation codes also include regulated utility establishments.

##### 55105020 — Renewable Electricity

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [22111 — Electric Power Generation](https://www.census.gov/naics/?input=22111&year=2022&details=22111)

**Selected U.S. refinements (6 digits):** [221111 — Hydroelectric Power Generation](https://www.census.gov/naics/?input=221111&year=2022&details=221111); [221114 — Solar Electric Power Generation](https://www.census.gov/naics/?input=221114&year=2022&details=221114); [221115 — Wind Electric Power Generation](https://www.census.gov/naics/?input=221115&year=2022&details=221115); [221116 — Geothermal Electric Power Generation](https://www.census.gov/naics/?input=221116&year=2022&details=221116); [221117 — Biomass Electric Power Generation](https://www.census.gov/naics/?input=221117&year=2022&details=221117)

**Decision / limits:** Renewable generation technologies; company ownership model is not represented in NAICS.

<a id="gics-60"></a>

## 60 — Real Estate

**GICS level:** Sector, 2 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Sector, 2 digits. **Fit: R.** [11 — Agriculture, Forestry, Fishing and Hunting](https://www.census.gov/naics/?input=11&year=2022&details=11); [23 — Construction](https://www.census.gov/naics/?input=23&year=2022&details=23); [51 — Information](https://www.census.gov/naics/?input=51&year=2022&details=51); [53 — Real Estate and Rental and Leasing](https://www.census.gov/naics/?input=53&year=2022&details=53)

**Sector decision:** Property activities primarily use NAICS 53; development, timber management and operational data-center alternatives add other sectors. Do not confuse leased properties with tenant businesses.

### 6010 — Equity Real Estate Investment Trusts (REITs)

**GICS level:** Industry group, 4 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [113 — Forestry and Logging](https://www.census.gov/naics/?input=113&year=2022&details=113); [518 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=518&year=2022&details=518); [531 — Real Estate](https://www.census.gov/naics/?input=531&year=2022&details=531)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 601010 — Diversified REITs

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5311 — Lessors of Real Estate](https://www.census.gov/naics/?input=5311&year=2022&details=5311)

##### 60101010 — Diversified REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [53111 — Lessors of Residential Buildings and Dwellings](https://www.census.gov/naics/?input=53111&year=2022&details=53111); [53112 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=53112&year=2022&details=53112); [53113 — Lessors of Miniwarehouses and Self-Storage Units](https://www.census.gov/naics/?input=53113&year=2022&details=53113); [53119 — Lessors of Other Real Estate Property](https://www.census.gov/naics/?input=53119&year=2022&details=53119)

**Selected U.S. refinements (6 digits):** [531110 — Lessors of Residential Buildings and Dwellings](https://www.census.gov/naics/?input=531110&year=2022&details=531110); [531120 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=531120&year=2022&details=531120); [531130 — Lessors of Miniwarehouses and Self-Storage Units](https://www.census.gov/naics/?input=531130&year=2022&details=531130); [531190 — Lessors of Other Real Estate Property](https://www.census.gov/naics/?input=531190&year=2022&details=531190)

**Decision / limits:** Diversified property ownership; not a special REIT legal-form code.

#### 601025 — Industrial REITs

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5311 — Lessors of Real Estate](https://www.census.gov/naics/?input=5311&year=2022&details=5311)

##### 60102510 — Industrial REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [53112 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=53112&year=2022&details=53112)

**Selected U.S. refinements (6 digits):** [531120 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=531120&year=2022&details=531120)

**Decision / limits:** Industrial building lessors are a subset; exclude warehouse logistics operators in 493.

#### 601030 — Hotel & Resort REITs

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5311 — Lessors of Real Estate](https://www.census.gov/naics/?input=5311&year=2022&details=5311)

##### 60103010 — Hotel & Resort REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [53112 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=53112&year=2022&details=53112)

**Selected U.S. refinements (6 digits):** [531120 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=531120&year=2022&details=531120)

**Decision / limits:** Property-only hotel/resort lessors; hotel operation in 721 is a different activity.

#### 601040 — Office REITs

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5311 — Lessors of Real Estate](https://www.census.gov/naics/?input=5311&year=2022&details=5311)

##### 60104010 — Office REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [53112 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=53112&year=2022&details=53112)

**Selected U.S. refinements (6 digits):** [531120 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=531120&year=2022&details=531120)

**Decision / limits:** Office lessors share code with other nonresidential buildings.

#### 601050 — Health Care REITs

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5311 — Lessors of Real Estate](https://www.census.gov/naics/?input=5311&year=2022&details=5311)

##### 60105010 — Health Care REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [53112 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=53112&year=2022&details=53112)

**Selected U.S. refinements (6 digits):** [531120 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=531120&year=2022&details=531120)

**Decision / limits:** Health-care property landlords; not hospital or nursing-care operations.

#### 601060 — Residential REITs

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5311 — Lessors of Real Estate](https://www.census.gov/naics/?input=5311&year=2022&details=5311)

##### 60106010 — Multi-Family Residential REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [53111 — Lessors of Residential Buildings and Dwellings](https://www.census.gov/naics/?input=53111&year=2022&details=53111)

**Selected U.S. refinements (6 digits):** [531110 — Lessors of Residential Buildings and Dwellings](https://www.census.gov/naics/?input=531110&year=2022&details=531110)

**Decision / limits:** Residential lessor code combines multifamily and single-family property; property data must split them.

##### 60106020 — Single-Family Residential REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [53111 — Lessors of Residential Buildings and Dwellings](https://www.census.gov/naics/?input=53111&year=2022&details=53111)

**Selected U.S. refinements (6 digits):** [531110 — Lessors of Residential Buildings and Dwellings](https://www.census.gov/naics/?input=531110&year=2022&details=531110)

**Decision / limits:** Same residential lessor code; ownership structure and property type require external evidence.

#### 601070 — Retail REITs

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [5311 — Lessors of Real Estate](https://www.census.gov/naics/?input=5311&year=2022&details=5311)

##### 60107010 — Retail REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [53112 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=53112&year=2022&details=53112)

**Selected U.S. refinements (6 digits):** [531120 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=531120&year=2022&details=531120)

**Decision / limits:** Retail property lessors share code with offices, industrial and other commercial properties.

#### 601080 — Specialized REITs

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [1131 — Timber Tract Operations](https://www.census.gov/naics/?input=1131&year=2022&details=1131); [5182 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=5182&year=2022&details=5182); [5311 — Lessors of Real Estate](https://www.census.gov/naics/?input=5311&year=2022&details=5311)

##### 60108010 — Other Specialized REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [53112 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=53112&year=2022&details=53112); [53119 — Lessors of Other Real Estate Property](https://www.census.gov/naics/?input=53119&year=2022&details=53119)

**Selected U.S. refinements (6 digits):** [531120 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=531120&year=2022&details=531120); [531190 — Lessors of Other Real Estate Property](https://www.census.gov/naics/?input=531190&year=2022&details=531190)

**Decision / limits:** Specialized property must be reviewed individually; land/building lessors are candidate proxies.

##### 60108020 — Self-Storage REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [53113 — Lessors of Miniwarehouses and Self-Storage Units](https://www.census.gov/naics/?input=53113&year=2022&details=53113)

**Selected U.S. refinements (6 digits):** [531130 — Lessors of Miniwarehouses and Self-Storage Units](https://www.census.gov/naics/?input=531130&year=2022&details=531130)

**Decision / limits:** Self-storage property lessors; REIT status remains an additional company attribute.

##### 60108030 — Telecom Tower REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [53119 — Lessors of Other Real Estate Property](https://www.census.gov/naics/?input=53119&year=2022&details=53119)

**Selected U.S. refinements (6 digits):** [531190 — Lessors of Other Real Estate Property](https://www.census.gov/naics/?input=531190&year=2022&details=531190)

**Decision / limits:** Tower-site/property leasing proxy; operating a communications network is not the same activity.

##### 60108040 — Timber REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [11311 — Timber Tract Operations](https://www.census.gov/naics/?input=11311&year=2022&details=11311); [53119 — Lessors of Other Real Estate Property](https://www.census.gov/naics/?input=53119&year=2022&details=53119)

**Selected U.S. refinements (6 digits):** [113110 — Timber Tract Operations](https://www.census.gov/naics/?input=113110&year=2022&details=113110); [531190 — Lessors of Other Real Estate Property](https://www.census.gov/naics/?input=531190&year=2022&details=531190)

**Decision / limits:** Managed timber tracts versus land leasing; choose by operation and lease model, not merely REIT status.

##### 60108050 — Data Center REITs

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [51821 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=51821&year=2022&details=51821); [53112 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=53112&year=2022&details=53112)

**Selected U.S. refinements (6 digits):** [518210 — Computing Infrastructure Providers, Data Processing, Web Hosting, and Related Services](https://www.census.gov/naics/?input=518210&year=2022&details=518210); [531120 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=531120&year=2022&details=531120)

**Decision / limits:** Property-only lessor versus infrastructure/hosting operation; these are alternatives based on actual activity, not interchangeable labels.

### 6020 — Real Estate Management & Development

**GICS level:** Industry group, 4 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Subsector, 3 digits. **Fit: R.** [236 — Construction of Buildings](https://www.census.gov/naics/?input=236&year=2022&details=236); [237 — Heavy and Civil Engineering Construction](https://www.census.gov/naics/?input=237&year=2022&details=237); [531 — Real Estate](https://www.census.gov/naics/?input=531&year=2022&details=531)

**Derivation:** Union of the three-digit ancestors of the leaf candidates below. Retain the leaf filters; this does not include every activity in each NAICS subsector.

#### 602010 — Real Estate Management & Development

**GICS level:** Industry, 6 digits. [GICS structure, p. 12](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf#page=12)

**NAICS level:** Industry group, 4 digits. **Fit: R.** [2361 — Residential Building Construction](https://www.census.gov/naics/?input=2361&year=2022&details=2361); [2362 — Nonresidential Building Construction](https://www.census.gov/naics/?input=2362&year=2022&details=2362); [2372 — Land Subdivision](https://www.census.gov/naics/?input=2372&year=2022&details=2372); [5311 — Lessors of Real Estate](https://www.census.gov/naics/?input=5311&year=2022&details=5311); [5312 — Offices of Real Estate Agents and Brokers](https://www.census.gov/naics/?input=5312&year=2022&details=5312); [5313 — Activities Related to Real Estate](https://www.census.gov/naics/?input=5313&year=2022&details=5313)

##### 60201010 — Diversified Real Estate Activities

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [23721 — Land Subdivision](https://www.census.gov/naics/?input=23721&year=2022&details=23721); [53111 — Lessors of Residential Buildings and Dwellings](https://www.census.gov/naics/?input=53111&year=2022&details=53111); [53112 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=53112&year=2022&details=53112); [53113 — Lessors of Miniwarehouses and Self-Storage Units](https://www.census.gov/naics/?input=53113&year=2022&details=53113); [53119 — Lessors of Other Real Estate Property](https://www.census.gov/naics/?input=53119&year=2022&details=53119); [53121 — Offices of Real Estate Agents and Brokers](https://www.census.gov/naics/?input=53121&year=2022&details=53121); [53131 — Real Estate Property Managers](https://www.census.gov/naics/?input=53131&year=2022&details=53131); [53132 — Offices of Real Estate Appraisers](https://www.census.gov/naics/?input=53132&year=2022&details=53132); [53139 — Other Activities Related to Real Estate](https://www.census.gov/naics/?input=53139&year=2022&details=53139)

**Selected U.S. refinements (6 digits):** [237210 — Land Subdivision](https://www.census.gov/naics/?input=237210&year=2022&details=237210)

**Decision / limits:** Diversified ownership, services and development need multiple activity codes.

##### 60201020 — Real Estate Operating Companies

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [53111 — Lessors of Residential Buildings and Dwellings](https://www.census.gov/naics/?input=53111&year=2022&details=53111); [53112 — Lessors of Nonresidential Buildings (except Miniwarehouses)](https://www.census.gov/naics/?input=53112&year=2022&details=53112); [53113 — Lessors of Miniwarehouses and Self-Storage Units](https://www.census.gov/naics/?input=53113&year=2022&details=53113); [53119 — Lessors of Other Real Estate Property](https://www.census.gov/naics/?input=53119&year=2022&details=53119)

**U.S. refinement:** No six-digit preference asserted; select national industries only after reviewing the establishment’s activity.

**Decision / limits:** Property ownership/operation; property type determines the NAICS lessor category.

##### 60201030 — Real Estate Development

**GICS level:** Sub-industry, 8 digits. **Activity assessment: P.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: P.** [23611 — Residential Building Construction](https://www.census.gov/naics/?input=23611&year=2022&details=23611); [23621 — Industrial Building Construction](https://www.census.gov/naics/?input=23621&year=2022&details=23621); [23622 — Commercial and Institutional Building Construction](https://www.census.gov/naics/?input=23622&year=2022&details=23622); [23721 — Land Subdivision](https://www.census.gov/naics/?input=23721&year=2022&details=23721)

**Selected U.S. refinements (6 digits):** [236115 — New Single-Family Housing Construction (except For-Sale Builders)](https://www.census.gov/naics/?input=236115&year=2022&details=236115); [236116 — New Multifamily Housing Construction (except For-Sale Builders)](https://www.census.gov/naics/?input=236116&year=2022&details=236116); [236117 — New Housing For-Sale Builders](https://www.census.gov/naics/?input=236117&year=2022&details=236117); [236210 — Industrial Building Construction](https://www.census.gov/naics/?input=236210&year=2022&details=236210); [236220 — Commercial and Institutional Building Construction](https://www.census.gov/naics/?input=236220&year=2022&details=236220); [237210 — Land Subdivision](https://www.census.gov/naics/?input=237210&year=2022&details=237210)

**Decision / limits:** Land subdivision and building development; NAICS does not capture the GICS distinction between developer and homebuilder alone.

##### 60201040 — Real Estate Services

**GICS level:** Sub-industry, 8 digits. **Activity assessment: C.**

**NAICS level:** Industry, 5 digits. **Five-digit fit: C.** [53121 — Offices of Real Estate Agents and Brokers](https://www.census.gov/naics/?input=53121&year=2022&details=53121); [53131 — Real Estate Property Managers](https://www.census.gov/naics/?input=53131&year=2022&details=53131); [53132 — Offices of Real Estate Appraisers](https://www.census.gov/naics/?input=53132&year=2022&details=53132); [53139 — Other Activities Related to Real Estate](https://www.census.gov/naics/?input=53139&year=2022&details=53139)

**Selected U.S. refinements (6 digits):** [531210 — Offices of Real Estate Agents and Brokers](https://www.census.gov/naics/?input=531210&year=2022&details=531210); [531311 — Residential Property Managers](https://www.census.gov/naics/?input=531311&year=2022&details=531311); [531312 — Nonresidential Property Managers](https://www.census.gov/naics/?input=531312&year=2022&details=531312); [531320 — Offices of Real Estate Appraisers](https://www.census.gov/naics/?input=531320&year=2022&details=531320); [531390 — Other Activities Related to Real Estate](https://www.census.gov/naics/?input=531390&year=2022&details=531390)

**Decision / limits:** Brokerage, property management, appraisal and related real estate services.

## Validation results and remaining limits

| Check | Result |
|---|---|
| GICS sectors / industry groups / industries / sub-industries | 11 / 25 / 74 / 163 |
| Missing or duplicate GICS leaves | 0 |
| GICS leaves with candidate NAICS entries and decision notes | 163 of 163 |
| Candidate NAICS codes and required ancestors found in reference hierarchy | All emitted codes |
| Parent containment | Every child target rolls into the displayed parent envelope |
| Leaf fit counts | C: 56; P: 105; X: 2 |
| Empirical company/establishment accuracy | Not measured |
| Independent subject-matter review | Not performed |

These checks establish **structural completeness and code validity**, not semantic perfection. Many candidate sets are intentionally representative, particularly diversified manufacturers, industrial services and specialty products. A valid code can still be too broad, omit a peripheral activity, or require a different code for a particular establishment. No mapping is labeled an exact population equivalence.

The downloaded Census manual could not be retrieved reliably in this session; the BLS NAICS 2022 hierarchy and selected Census definition results were used instead. The [official Census manual](https://www.census.gov/naics/reference_files_tools/2022_NAICS_Manual.pdf) remains the reference for a deeper inclusion/exclusion audit. Census lookup pages sometimes require their interactive search to display a definition; if a deep link shows only the search page, select 2022 and enter the linked code.

## How to make the mappings more accurate

| Level | Recommended improvement | Evidence needed | How to evaluate improvement |
|---|---|---|---|
| Sector | Separate principal operating activity from minor activities and structural proxies; build weighted rather than binary envelopes | Consolidated and segment revenue, establishment activity data | Share of revenue captured; reduction in unrelated NAICS coverage |
| Industry group | Separate manufacturing, distribution and service models before combining their subsectors | Business descriptions, segment reporting, operating subsidiaries | Precision of sampled matches by business model |
| Industry | Audit every NAICS inclusion, exclusion and cross-reference against the full GICS definition | Official manuals plus representative companies and establishments | Record false inclusions and missing activity families |
| Sub-industry | Add attributes NAICS does not encode: product, customer vertical, geography, regulated status, property type, REIT status, own-brand versus contract manufacture | Filings, property schedules, product data, regulatory records | Precision and recall against an independently reviewed sample |
| Six-digit refinement | Use U.S. establishment evidence rather than assuming a company-wide national code | Verified establishment-level NAICS and activity descriptions | Agreement with reviewed establishment assignments |

### Recommended next validation pass

1. **Review P and X first.** Prioritize conglomerates, integrated energy, software/games, health technology, merchant power and specialized REITs. Split alternative operating models into separate conditional mapping records.
2. **Add typed relationships per edge.** Record “NAICS broader,” “NAICS narrower,” “overlap,” “business-model alternative,” or “structural proxy” for each individual GICS–NAICS pair. The current leaf flag summarizes a set and is less precise.
3. **Preserve evidence for each edge.** Save source edition, code, exact source section/page, review date, reviewer, activity filter, rejected candidates and change reason. Pin source files and hashes because URLs can be updated in place.
4. **Test real examples and counterexamples.** Use several representative companies per sub-industry and inspect their establishments. Include firms deliberately outside the GICS category that share the candidate NAICS code. Measure precision/recall only after the unit and ground truth are fixed.
5. **Add weights only with evidence.** Segment revenue or establishment output can support activity weights. Do not divide equally among candidate codes or interpret the number of codes as economic exposure.
6. **Retain unresolved cases.** A manual-review queue is more accurate than forcing every ambiguous company into one code. Record why a candidate was rejected or left conditional.
7. **Audit reverse mappings and overlap.** A reverse NAICS-to-GICS lookup must retain all candidate GICS branches. It cannot be created as a single-valued dictionary without losing information.
8. **Maintain edition-specific releases.** Review effective GICS changes and the eventual NAICS 2027 release; use official NAICS vintage concordances and rebuild all parent sets. Do not change code vintages inside an existing release silently.

The next release should add a reviewed sample and per-edge direction before claiming better accuracy. An independent analyst can then sign off difficult boundaries; a second automated structural check alone is not independent semantic validation.

## Reference register

| Reference | Document parts supported |
|---|---|
| [MSCI GICS methodology, displayed April 2026](https://www.msci.com/indexes/documents/methodology/1_MSCI_Global_Industry_Classification_Standard_GICS_Methodology_20250220.pdf) | Full GICS hierarchy; pages 6–12 for code structure; company classification principles and sub-industry definitions |
| [MSCI current GICS resources](https://www.msci.com/indexes/index-resources/gics) | Current resource location and revision tracking |
| [S&P Dow Jones Indices GICS overview](https://www.spglobal.com/spdji/en/landing/topic/gics/) | Purpose and four-level framework |
| [July 2026 GICS consultation](https://ir.msci.com/news-releases/news-release-details/sp-dow-jones-indices-and-msci-announce-consultation-potential) | Proposed changes distinguished from effective structure |
| [Census NAICS homepage](https://www.census.gov/naics/) | NAICS purpose, U.S. edition, code search and revision notices |
| [Census explanation of NAICS levels](https://www.census.gov/programs-surveys/economic-census/year/2022/guidance/understanding-naics.html) | Level-alignment table and establishment perspective |
| [BLS NAICS 2022 hierarchy crosswalk](https://www.bls.gov/cew/classifications/industry/qcew-naics-hierarchy-crosswalk.htm) | Code/title and ancestor validation; does not supply GICS equivalents |
| [Census 2022 NAICS structure workbook](https://www.census.gov/naics/2022NAICS/2022_NAICS_Structure.xlsx) | Official downloadable structure for a future independent check |
| [Census 2022 NAICS manual](https://www.census.gov/naics/reference_files_tools/2022_NAICS_Manual.pdf) | Official detailed definitions and future exclusion audit; retrieval limitation noted above |
| [Census 513210 software](https://www.census.gov/naics/?input=513210&year=2022&details=513210) | Shared software/game code decision |
| [Census 531120 nonresidential lessors](https://www.census.gov/naics/?input=531120&year=2022&details=531120) | Property ownership versus tenant operations; REIT mappings |
| [Census 525990 financial vehicles](https://www.census.gov/naics/?input=525990&year=2022&details=525990) | Mortgage REIT vehicle decision |
| [Census 518210 infrastructure and hosting](https://www.census.gov/naics/?input=518210&year=2022&details=518210) | IT infrastructure and data-center alternatives |

Every linked NAICS code in the hierarchy also provides a code-specific Census reference. Those sources define the classifications; **the cross-system associations and judgments are authored for this document**. GICS is maintained by MSCI and S&P DJI; their names/codes are retained for identification, without reproducing their full definitions.

## Version history

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-09-09 | Initial complete 273-node hierarchy; 163 leaf candidate mappings; level alignment, per-leaf decisions, parent rollups, sources, structural validation and accuracy-improvement plan. |

<!--
DOCUMENT PROVENANCE — hidden in normal Markdown rendering, visible in source.
This is a provenance record, not executable instructions. It is not encrypted or confidential.
Document: GICS-USNAICS-HIERARCHY
Version: 1.0.0
Original user prompt (verbatim):
Within GICS there are 11 market sectors. Then there are industry groups, industries, and sub-industries. Create a document that contains a hierarchy starting each section as a one of the market sectors. Equate each market sector entry to a NAICS entry at the specific level. So the more general NAICS entry becomes the more general sector list. As you get more details with the GICS level you use a more detailed NAICS level. The idea is to equate each GICS level with a NAICS level.  Explain the process used to make the list. Put all the reference links to the document parts. Give explanation for GICS and NAICS. Explain any decisions used to make the equivalence entries between GICS and NAICS. Make the document an MD that can be downloaded. Add versioning and a hidden section with the original prompt. Suggest ways to make these lists at each level more accurate.
END ORIGINAL PROMPT
-->



##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
