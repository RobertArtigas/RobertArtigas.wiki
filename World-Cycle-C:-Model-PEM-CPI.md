## National Power Cycle Scoring Model (Mapped to PEM + CPI)

### Metrics → Scores → Cycle Phase Classification

This document turns the **National Power Cycle metrics** into a **quantitative scoring model** mapped directly to:

- **PSS** — Political System Score (0–10)
- **ESS** — Economic System Score (0–10)
- **MOS** — Monetary Order Score (0–10)
- **CPI** — Concentrated Power Index (0–100)

It also produces:
- **Cycle Phase Score** (0–100)
- **Cycle Phase Classification** (1–6)
- **Transition risk flags** (early warnings)

This is designed for real-world monitoring using public statistics.

---

## 1) Model Philosophy

> **Cycle phase is a pattern of monetary credibility, productive strength, institutional legitimacy, and global position — modified by elite capture (CPI).**

The model uses:
- **Direct metrics** (inflation, debt, reserves, growth, inequality)
- **Derived indicators** (debt dynamics, external balance stress, volatility)
- **Trend weighting** (direction matters more than level)

---

## 2) Data Inputs (Metric Groups)

### A. Monetary Order Metrics (MOS drivers)
- Inflation level and volatility
- FX volatility / depreciation rate
- Policy credibility proxies (inflation expectations, rate volatility)
- External liquidity (reserves adequacy)
- Banking stress (NPLs, credit spreads, deposit outflows)
- Dollarization / currency substitution (where applicable)

### B. Economic System Metrics (ESS drivers)
- Real GDP per capita growth (trend)
- Productivity (TFP or proxies)
- Investment rate (gross capital formation % GDP)
- Export competitiveness (exports % GDP, diversification)
- Informality proxies (tax-to-GDP gap, employment informality)
- Market functioning proxies (credit allocation, business entry)

### C. Political System Metrics (PSS drivers)
- Government effectiveness
- Rule of law / judicial independence proxies
- Control of corruption
- Political stability / violence indicators
- Civil liberties / media freedom proxies
- State capacity proxies (tax collection effectiveness)

### D. World Order Metrics (WO drivers, mapped into PEM via ESS/MOS/PSS)
- Reserve currency share (if applicable)
- International financial center indicators
- Sovereign risk premium / borrowing cost
- Current account balance
- Net capital flows
- Trade share and geopolitical alignment stability proxies

### E. Concentrated Power Metrics (CPI drivers)
- Political finance concentration / opacity
- Procurement concentration and contracting opacity
- Beneficial ownership transparency
- Enforcement asymmetry (impunity indicators)
- Market concentration (top-firm shares)
- Media ownership concentration

---

## 3) Mapping Metrics to PEM + CPI (Scorecards)

### 3.1 Monetary Order Score (MOS) — 0 to 10
Score each dimension 0–10, then average.

| Dimension (MOS) | Suggested Metrics | Scoring Intuition |
|---|---|---|
| Inflation Control (ICPS) | CPI inflation, inflation volatility | Low & stable = high score |
| Monetary–Fiscal Coordination (MFC) | deficit trend, debt interest burden, monetization | discipline + credibility = high |
| FX Regime Coherence (ERRC) | FX volatility, parallel rates | stable and unified = high |
| External Liquidity | reserves/months imports, short-term debt coverage | adequate buffers = high |
| Financial Soundness | NPLs, bank capital, stress indices | resilient system = high |
| Monetary Trust (MTD) | dollarization, velocity shocks | stable demand for currency = high |

**MOS = average of the 6 MOS dimensions (0–10).**

---

### 3.2 Economic System Score (ESS) — 0 to 10
Score each dimension 0–10, then average.

| Dimension (ESS) | Suggested Metrics | Scoring Intuition |
|---|---|---|
| Productive Growth | GDPpc growth trend, output gap | sustained growth = high |
| Productivity | TFP / labor productivity growth | rising efficiency = high |
| Investment Capacity | GCF % GDP, FDI quality | strong reinvestment = high |
| Trade Competitiveness | exports % GDP, diversification | competitive = high |
| Capital Allocation | credit to private sector, crowding out | efficient allocation = high |
| Informality & Enforcement | tax-to-GDP, informality rate | formalization = high |

**ESS = average of the 6 ESS dimensions (0–10).**

---

### 3.3 Political System Score (PSS) — 0 to 10
Score each dimension 0–10, then average.

| Dimension (PSS) | Suggested Metrics | Scoring Intuition |
|---|---|---|
| Rule of Law | WGI Rule of Law, judicial indicators | consistent enforcement = high |
| Government Effectiveness | WGI, service delivery proxies | capable state = high |
| Control of Corruption | WGI, CPI-like indices | low corruption = high |
| Stability & Security | violence index, coup risk | stable = high |
| Rights & Liberties | civil liberties/press indices | protected rights = high |
| State Capacity | tax collection, compliance | strong capacity = high |

**PSS = average of the 6 PSS dimensions (0–10).**

---

### 3.4 Concentrated Power Index (CPI) — 0 to 100
Score each dimension 0–100, then average (higher = more capture).

| Dimension (CPI) | Suggested Metrics | Scoring Intuition |
|---|---|---|
| Policy Capture | lobbying opacity, revolving-door indicators | higher capture = higher CPI |
| Political Finance Concentration | donor concentration, disclosure | more concentration = higher |
| Procurement Capture | single-bid awards, concentration | more capture = higher |
| Enforcement Asymmetry | elite impunity proxies | more impunity = higher |
| Market Concentration | top-firm shares, barriers | more concentration = higher |
| Narrative Concentration | media ownership concentration | less pluralism = higher |

**CPI = average of the 6 CPI dimensions (0–100).**

---

## 4) Trend Adjustments (Critical)

Cycles are defined by **direction**.

For each primary score (PSS/ESS/MOS/CPI), compute:
- **Δ1** = change vs last period (e.g., YoY)
- **Δ3** = average change over last 3 periods

Apply a trend modifier:

- If MOS is falling fast: **MOS_adj = MOS − 0.5**
- If PSS is falling fast: **PSS_adj = PSS − 0.5**
- If CPI is rising fast: **CPI_adj = CPI + 5**
- If metrics are improving consistently: inverse adjustments

(Keep bounds: MOS/PSS/ESS in 0–10; CPI in 0–100.)

---

## 5) Cycle Phase Scoring (0–100)

Compute the **Cycle Phase Score (CPS)** as a weighted combination of PEM and global position, then apply CPI penalty.

### 5.1 Convert PEM to 0–100 “strength”
- P_strength = PSS_adj × 10
- E_strength = ESS_adj × 10
- M_strength = MOS_adj × 10

### 5.2 World Position Proxy (WP) — 0–100
World power is not a separate score here; it is proxied by measurable global finance/trade signals.

Compute WP from (normalize each 0–100, then average):
- current account sustainability (better = higher)
- sovereign borrowing cost advantage (lower spreads = higher)
- capital inflow stability (stable inflows = higher)
- trade centrality (trade share + diversification = higher)
- reserve-currency / financial-center share (if applicable)

**WP = average (0–100).**

### 5.3 Base Cycle Score (BCS)
```
BCS = 0.25·M_strength + 0.25·E_strength + 0.25·P_strength + 0.25·WP
```
Range 0–100.

### 5.4 CPI Penalty (elite capture reduces durability)
Define CPI penalty factor:
- If CPI ≤ 45: penalty = 0
- 46–60: penalty = 5
- 61–75: penalty = 12
- 76–100: penalty = 20

Also add **+5** if CPI ≥ 60 and PSS ≥ 6.5 (captured democracy risk).

Final:
```
CPS = clamp(BCS − penalty, 0, 100)
```

---

## 6) Cycle Phase Classification (1–6)

Use CPS plus MOS/PSS trends and WP position to classify phase.

### Phase 1 — Emergence from Disorder
**Signature**
- CPS: 20–45 and rising
- MOS improving from low levels (≤5 → rising)
- PSS improving (institutions rebuilding)
- WP low but improving

### Phase 2 — Productivity and Trade Expansion
**Signature**
- CPS: 45–65 and rising
- ESS strong and improving (≥6)
- MOS stable or improving
- WP improving via trade and investment

### Phase 3 — Financial Center / Reserve Dominance
**Signature**
- CPS: 65–85
- MOS high (≥7.5), stable
- WP very high (capital inflows, low borrowing costs)
- PSS stable, credibility high
- CPI determines “open dominance” vs “captured dominance”

### Phase 4 — Peak Power and Overreach
**Signature**
- CPS: 65–85 but flat/declining
- Debt rising faster than GDP (trend flags)
- Current account deficits persistent (for non-commodity issuers)
- Asset inflation and financialization rising
- MOS may still look strong (lagging indicator)

### Phase 5 — Debt, Inequality, and Internal Conflict
**Signature**
- CPS: 40–70 and falling
- CPI rising and/or high (≥60 common)
- PSS deteriorating (polarization, governance decay)
- Monetary stimulus reliance increases (MFC/ICPS stress)

### Phase 6 — Decline and Replacement
**Signature**
- CPS: 0–45 and falling
- MOS low or collapsing (≤4.5)
- WP falling (capital outflows, higher spreads)
- Loss of reserve/financial dominance (if previously held)

---

## 7) Transition Warning Flags (Early Signals)

Trigger warnings when any are true:

### Monetary break (fast transition risk)
- MOS_adj ≤ 4.5 OR ICPS ≤ 3 OR MFC ≤ 3
- FX volatility spike + reserve drawdown

### Overreach break (Phase 3 → 4)
- debt/GDP trend up for 3+ periods
- current account deficit persistent
- WP remains high but M_strength begins falling

### Legitimacy break (Phase 4/5 → crisis)
- PSS_adj drops ≥1 over 2–3 periods
- corruption and enforcement asymmetry rising
- CPI rising while PSS remains formally high (captured democracy pathway)

---

## 8) Recommended Data Sources (Practical)

**Monetary / Finance**
- Central banks (policy rates, inflation, reserves, money aggregates)
- IMF (IFS, WEO), BIS (banking, FX, payments)

**Economic**
- National statistical offices (GDP, investment, wages)
- World Bank WDI, OECD (productivity), UNCTAD (trade/FDI)

**Political / Governance**
- World Bank WGI (rule of law, effectiveness)
- Transparency/anti-corruption datasets (as inputs, not final truth)
- Election/civil liberties indices (for comparability)

**CPI (Capture)**
- Procurement transparency datasets
- Political finance disclosure and concentration measures
- Beneficial ownership registries (where available)
- Market concentration measures (competition authorities, sector reports)
- Media concentration datasets

---

## 9) Output Format (What You Report)

For each country and period, report:
- PSS, ESS, MOS (0–10), CPI (0–100)
- WP (0–100), BCS, CPS
- Cycle phase (1–6)
- Top 3 drivers of change (trend deltas + penalty flags)
- Transition warnings (if any)

---

## Closing Insight

> **PEM measures system performance. CPI measures system access.**  
The National Power Cycle is the long-run story produced by both.

This scoring model turns that story into measurable signals that can be monitored, compared, and acted upon.



## 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

## 
