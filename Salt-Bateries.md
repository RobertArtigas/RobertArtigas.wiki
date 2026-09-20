# Salt Battery Technologies, Companies, and Home-Power Products

**Version:** 1.0  
**Research date:** 2026-09-20  
**Scope:** Rechargeable electrical storage technologies commonly described as “salt,” “saltwater,” sodium, or molten-salt batteries, with emphasis on products capable of powering a house  
**Geographic scope:** Worldwide public market  
**Use:** Technical and purchasing research—not electrical, fire-code, engineering, or investment advice

## Executive findings

“Salt battery” is not one chemistry. It is an informal label covering several fundamentally different systems:

1. **Room-temperature sodium-ion batteries** resembling lithium-ion construction.
2. **Aqueous sodium-ion or “saltwater” batteries** using water-based electrolytes.
3. **Sodium–nickel-chloride batteries**, also called sodium-metal-halide, ZEBRA, or nickel-salt batteries, operating internally near 250–350°C.
4. **Sodium–sulfur batteries**, traditionally operating near 300–350°C.
5. **Iron–sodium and other solid-electrolyte sodium-metal systems**, generally aimed at commercial or grid storage.
6. **Saltwater flow batteries**, with external electrolyte tanks.
7. **Other molten-salt batteries and thermal batteries**, many of which are not rechargeable home-electricity products.

The practical residential market is much narrower than the research landscape. As of the research date, the strongest public evidence of a current or near-current home product was found for:

- **Heiwit HEIWIT-NA**, Italy: approximately 10 kWh and 5 kW; reservation/installer route.
- **Freen-BSL and Freen-BSH**, Estonia/EU: 7.6 kWh low-voltage and 10 kWh high-voltage; BSH listed for pre-order.
- **UNIGRID Na+Casa**, United States/Europe: 9.25 kWh; initial European deliveries announced, U.S. installations awaiting additional compliance work.
- **BIWATT PowerNest R5**, China/global partners: 4.5 kWh modules, scalable; quote/integrator sale.
- **Farasis Sodium M1**, China/Germany/global: 4.14, 8.28, and 12.43 kWh configurations in the 2026 catalog; procurement appears business-to-business.
- **AuroraCell residential ESS**, Bulgaria/EU distribution: 9.3 kWh; business-to-business supply and integration.
- **FZSoNick 48TL**, Switzerland: 3.65–9.6 kWh sodium–nickel-chloride modules; a technically mature high-temperature product offered for residential storage through inquiry/distributors.

None should be assumed legal, insurable, grid-connectable, or serviceable at a particular address merely because a cell, battery, or module has a test certificate. In North America, ask for the **complete ESS listing**, normally UL 9540, the exact inverter/PCS pairing, fire-test documentation, transfer equipment, and approval by the local authority having jurisdiction. UL 9540A is a **test method**, not a complete-system listing.

The two best near-term household categories are:

- **Room-temperature sodium-ion:** simplest operating model, high round-trip efficiency, good cold-weather potential, but a young supply and service ecosystem.
- **Sodium–nickel-chloride:** long field history and strong environmental tolerance, but the cell stack must remain hot, has warm-up and standby-energy requirements, and is heavier and less installer-familiar.

Traditional sodium–sulfur, iron–sodium, saltwater-flow, and most solid-state sodium systems are currently grid, commercial, pilot, or development products rather than ordinary home batteries.

## 1. Research boundaries and evidence labels

No public database contains every sodium or salt-battery company, model, regional variant, and private-label product. Companies enter, fail, rebrand, and change distributors quickly. This report therefore provides a **broad, source-linked public-market inventory**, not a legal claim of mathematical completeness.

Marketplace listings with no traceable manufacturer, datasheet, certification record, warranty entity, or compatible-inverter list were excluded from the “home products” table. Research laboratories are discussed only when they correspond to a commercialization company.

Availability labels:

| Label | Meaning |
|---|---|
| **Delivering** | Manufacturer reports delivered or operating customer units |
| **Order/reserve** | Manufacturer or authorized storefront accepts orders, reservations, or formal quotations |
| **Catalog/B2B** | Product appears in a current manufacturer catalog, but ordinary retail stock was not verified |
| **Pre-order** | Storefront accepts pre-orders; delivery timing and installer support need confirmation |
| **Pilot/development** | Demonstration, qualification, or planned manufacturing; not a normal household purchase |
| **Industrial/grid only** | Product scale or design is inappropriate for ordinary residential installation |
| **Discontinued/ceased** | New production, sales, or company operations ended |

All performance figures should be read as **supplier-reported** unless a source is explicitly identified as independent.

## 2. Technology taxonomy

### 2.1 Room-temperature sodium-ion

Sodium ions shuttle between an intercalation cathode and an anode through an electrolyte. Construction resembles lithium-ion, so coating, cell assembly, battery-management, and pack-manufacturing equipment can often be adapted.

Common cathode families:

- **Layered oxides:** generally higher energy density; may use nickel, manganese, iron, copper, chromium, or other transition metals.
- **Prussian blue/Prussian white analogues:** open crystal frameworks that can support high power and long life; water content, vacancies, and material consistency are important.
- **Polyanionic compounds:** phosphate-, pyrophosphate-, or fluorophosphate-based materials emphasizing stability and life. Farasis identifies its stationary chemistry as NFPP.

Common anodes include hard carbon, soft carbon, alloying materials, or proprietary composites. Sodium-ion is not automatically free of all critical minerals; the result depends on the exact cathode, anode, current collectors, and electrolyte.

Simplified charge/discharge description:

```text
Charge:    Na+ leaves cathode → crosses electrolyte → stores in anode
Discharge: Na+ leaves anode   → crosses electrolyte → returns to cathode
External electrons perform electrical work during discharge
```

The [IRENA sodium-ion technology brief](https://www.irena.org/Publications/2025/Nov/Sodium-ion-batteries-A-technology-brief) reported then-current sodium-ion ranges of roughly 90–160 Wh/kg, about 92% round-trip efficiency, 500–8,000 cycles, and broad working-temperature potential. Newer commercial claims reach approximately 175 Wh/kg and, for stationary products optimized for life rather than energy density, more than 10,000 cycles. These figures are not interchangeable: test temperature, C-rate, depth of discharge, and end-of-life threshold can change the result greatly.

**Best fit:** home, telecom, commercial, UPS, mobility, and grid storage, depending on cell design.  
**Home verdict:** commercially emerging and the most practical salt-based alternative to LFP.

### 2.2 Aqueous sodium-ion and aqueous hybrid-ion “saltwater” batteries

These systems use a water-based salt electrolyte rather than a flammable organic solvent. Aquion Energy's historical AHI design used a carbon anode, sodium-intercalation cathode, and aqueous electrolyte. The U.S. Department of Energy described it as using benign electrode and electrolyte materials in a stationary design.

Advantages can include low flammability, tolerance for deep discharge, and simpler material handling. Limitations include lower cell voltage because water decomposes outside a limited electrochemical window, lower energy density, and a difficult cost/volume position against mass-produced LFP.

**Best fit:** stationary systems where weight and volume matter less than fire behavior and deep cycling.  
**Home verdict:** technically appropriate, but no well-supported, widely available new residential saltwater product was verified. Aquion is historical, and Greenrock's old brochures do not prove current stock, warranty, or service.

### 2.3 Sodium–nickel-chloride / sodium-metal-halide / ZEBRA

These batteries use molten sodium at the negative electrode, a nickel/nickel-chloride positive electrode, a molten secondary salt such as sodium tetrachloroaluminate in the cathode, and a beta-alumina solid electrolyte.

Representative cell reaction:

```text
2 Na + NiCl2 ⇌ 2 NaCl + Ni
```

The cell stack normally operates near 250–350°C. Good insulation allows operation across cold and hot ambient conditions, but the battery consumes energy to maintain temperature, especially at low utilization. After a cold shutdown, warm-up can take many hours.

Advantages:

- Long calendar life and established field experience.
- No lithium or cobalt in the core chemistry.
- Strong ambient-temperature tolerance once hot.
- Cells commonly fail toward a conductive salt/aluminum state rather than sustaining an organic-electrolyte fire.

Limitations:

- Internal high temperature, heater load, warm-up delay, and specialized service.
- Lower ecosystem familiarity and limited inverter compatibility.
- Nickel cost and a ceramic electrolyte that must remain intact.
- Poor economics for infrequently used small systems if standby heat is material.

**Best fit:** daily-cycling stationary, telecom, harsh climate, marine, commercial, and specialized residential systems.  
**Home verdict:** usable today through FZSoNick and system integrators, but not a plug-and-play substitute for a mainstream home battery.

### 2.4 High-temperature sodium–sulfur (NaS)

Traditional NaS uses molten sodium, molten sulfur, and a beta-alumina solid electrolyte at approximately 300–350°C.

Representative reaction:

```text
2 Na + x S ⇌ Na2Sx      where approximately 3 ≤ x ≤ 5
```

DOE describes commercial NaS as long-duration, high-energy-density storage, historically around six to eight hours. It also notes that a breached ceramic separator can permit energetic contact between sodium and sulfur. System design and operating controls manage this risk, but the thermal system and scale make it unsuitable for an ordinary house.

NGK commercialized the leading megawatt-class product, but [NGK ended manufacturing and new sales](https://www.ngk-global.com/product/nas.html) after an October 31, 2025 decision. Its standard container was 800 kW/4,800 kWh—hundreds of times larger than a home system.

**Best fit:** historical grid and large industrial long-duration storage.  
**Home verdict:** no.

### 2.5 Low-temperature sodium–sulfur and sodium-polysulfide flow variants

Research programs seek lower operating temperatures and flow architectures using dissolved polysulfides and sodium-conducting ceramic membranes. DOE identified Enlighten Innovations as a developer of a sub-150°C NaS flow concept. These designs aim to retain abundant materials while reducing the traditional temperature burden.

**Home verdict:** development/pilot, not a verified residential purchase.

### 2.6 Iron–sodium and next-generation sodium-metal-chloride

Inlyte Energy is commercializing an iron–sodium system derived from sodium-metal-chloride technology for 4–48+ hour commercial and grid storage. LiNa Energy uses a planar ceramic electrolyte in a sodium-metal-chloride system operating internally near 250°C and reports system round-trip efficiency of 92% or above. Altech/Fraunhofer's CERENERGY is a sodium-nickel-chloride solid-state design being developed as 60 kWh packs and 1 MWh GridPacks.

**Home verdict:** LiNa names 10–50 kWh rooftop-solar systems as an intended application, but a normal orderable home model was not verified; Inlyte and CERENERGY are commercial/grid-scale development programs.

### 2.7 Saltwater redox-flow batteries

Flow batteries store electrolyte in external tanks and circulate it through an electrochemical stack. Power depends mainly on stack size; energy depends mainly on tank volume and electrolyte concentration.

```text
Energy capacity ≈ electrolyte volume × usable concentration × cell voltage × Faraday conversion
Power capacity ≈ active stack area × allowable current density × cell voltage
```

Salgenx describes a membrane-free platform with one brine electrolyte, but its public S3000 is a 3,000 kWh grid-scale/development system and the company says control technology is under development.

**Home verdict:** no verified turnkey home system.

### 2.8 Molten-salt thermal batteries and heat storage

“Molten-salt battery” may refer to:

- Primary thermal batteries activated by melting an electrolyte for military or emergency power; generally one-shot, not home rechargeable.
- Molten-salt **thermal energy storage** charged with heat and later used for heat or steam generation; not an electrochemical house battery.
- Liquid-metal batteries with a molten-salt electrolyte but non-sodium active metals; important grid research, but outside the sodium-home focus.

Do not confuse stored thermal kWh with usable electrical kWh.

## 3. Technology comparison

Ranges combine authoritative literature with current supplier disclosures and are deliberately broad.

| Technology | Typical operating state | Approx. cell/system characteristics | Strengths | Main limitations | House-ready? |
|---|---|---|---|---|---|
| Room-temperature sodium-ion | Ambient; organic or specialty electrolyte | Current cells roughly 90–175 Wh/kg; stationary systems often claim >90% efficiency and 5,000–15,000 cycles under specified tests | Familiar pack architecture, cold performance, abundant sodium, no lithium | Young supply chain, lower energy density than leading Li-ion, limited certified inverter ecosystem | **Yes, emerging** |
| Aqueous sodium/AHI | Ambient; water-based | Lower voltage and energy density; historical stationary focus | Nonflammable electrolyte, deep-discharge potential | Bulky; current residential vendor/service gap | **Not currently well supported** |
| Na–NiCl2/ZEBRA | Internal 250–350°C | Around 75–120 Wh/kg at module level; >3,000–4,500 cycles common in disclosed products | Long life, harsh-climate use, sealed cell | Heater/standby losses, warm-up, weight, specialist integration | **Yes, niche** |
| Traditional NaS | Internal 300–350°C | Literature approximately 150–240 Wh/kg, 75–90% efficiency, 6–8 hour grid designs | Long duration, mature grid history | High temperature, sodium/sulfur hazard, large scale, sales discontinued by principal vendor | **No** |
| Low-temperature NaS flow | Below traditional NaS temperature | Pilot-specific | Long-duration potential | Ceramic membrane, polysulfide management, development risk | **No** |
| Iron–sodium/advanced metal chloride | High temperature | Inlyte targets 4–48+ hours and >80% RTE; LiNa reports ≥92% system RTE | Long duration, abundant materials | Pilot-scale, thermal management, limited deployments | **Not yet** |
| Saltwater flow | Ambient or controlled | Project-specific; external tanks | Energy/power separability, potentially nonflammable | Large footprint, pumps, balance-of-plant, few validated products | **No verified turnkey product** |

## 4. Residential and near-residential products

### 4.1 Current product comparison

| Company/product | Base energy | Output | Chemistry | Scale and environmental data | Public availability evidence | Residential judgment |
|---|---:|---:|---|---|---|---|
| [Heiwit HEIWIT-NA-48V210Ah](https://www.heiwit.com/en/catalogo/heiwit-na-10kwh-sodium-ion-battery/) | 10.08 kWh rated/usable in compliance document | 5 kW nominal; 6 kW peak with stated system | Sodium-ion; supplier describes polyanionic generation | 48 V; up to 3 units; indoor/IP20; supplier states >95% battery efficiency, 6,500+ cycles to stated criterion, 10-year warranty | Manufacturer accepts reservations/installer inquiries; recommended battery price displayed as €4,900 on information page and €5,900 on booking page, so obtain a dated quote | **Most concrete EU retail path; confirm which price/spec generation applies** |
| [Freen-BSL](https://freen.com/wp-content/uploads/2026/04/Freen-BSL-Installation-and-User-Manual.pdf) | 7.6 kWh usable | 4.8 kW max | Layered-oxide sodium-ion | 48 V; 120 kg; indoor/IP20; charge 0–55°C; discharge −30–60°C; >97% battery efficiency; >10,000 cycles to 60% SOH claim | Current manual and manufacturer home pages; contact/store availability varies | **Viable EU low-voltage candidate; verify inverter list and stock** |
| [Freen-BSH](https://shop.freen.com/products/batteries/high-voltage-batteries/freen-bsh-energy-storage/) | 10 kWh usable | 5 kW max | Layered-oxide sodium-ion | 288 V nominal; 120 kg; indoor/IP20; claimed >97% efficiency and >10,000 cycles to 60% SOH; up to 4 units/40 kWh | Manufacturer store shows €4,500 and “Pre-order” | **Near-current EU candidate, not equivalent to stocked delivery** |
| [UNIGRID Na+Casa](https://unigridbattery.com/products/) | 9.25 kWh rated | Not published on accessible product page | Sodium-chromium-oxide sodium-ion | 48 V series; −40–60°C; passive cooling; claimed >10,000 cycles | Manufacturer announced first European residential deliveries in July 2026; U.S. installations expected after compliance work; quote required | **Delivering in Europe; U.S. eligibility still needs exact listing/AHJ confirmation** |
| [BIWATT PowerNest R5](https://www.biwattpower.com/r5) | 4.5 kWh/module; up to 16 modules stated | Current-limited; optional integrated 5.5 kW-class inverter family | NFPP sodium-ion | 58 V; IP65; floor/stack; charge −20–55°C; discharge −30–55°C; CE/IEC 62619 and supplier-stated UL 1973/9540A testing | Current product page and quote form; installed European case studies; no universal retail price | **Serious integrator product; verify exact module/inverter certification combination** |
| [Farasis Sodium M1 residential module](https://www.farasis-energy.com/app/uploads/2026/05/Farasis_Farasis_ESS_Catalogue_2026.pdf) | 4.14, 8.28, or 12.43 kWh | 2, 4, or 6 kW | NFPP sodium-ion | 28.8–54.4 V/module architecture; IP67; 82/162/242 kg; >10-year claim; catalog lists IEC 62619, UN 38.3, UL 1973, UL 9540A | Current 2026 catalog; normal residential retail channel not verified | **Strong B2B/catalog candidate, not confirmed consumer shelf stock** |
| [AuroraCell Residential ESS](https://aurora-cell.com/rt-portfolio/residential-energy-storage/) | 9.3 kWh | Obtain current datasheet | Sodium-ion | 48 V class; European B2B distribution; manufacturer/distributor states −40–60°C platform capability | Current site, inquiry-led supply; prior page described planned Q3 2026 availability | **B2B candidate; require final datasheet, certification, warranty, and installer** |
| [FZSoNick 48TL range](https://sites.google.com/fzsonick.com/the-salt-battery/applications/residential-energy-storage) | 3.65, 5.7, 7.7, or 9.6 kWh | Model-dependent; 48TL200 allows 150 A continuous discharge, approximately 7.2 kW at 48 V before voltage/thermal limits | Sodium–nickel-chloride | 48 V; 45–104 kg; supplier/distributor data state >4,500 cycles at 80% DoD, design life >20 years, continuous ambient −20–60°C; hot internal stack | Manufacturer promotes residential application; order by inquiry/distributor | **Technically usable and mature, but specialist system design is essential** |

Prices exclude or may exclude tax, freight, inverter, transfer switch, switchgear, electrician, permits, commissioning, communications, and structural/fire work. Web prices can change and are region-specific.

### 4.2 Products frequently mistaken for home batteries

| Product/company | What it actually is | Status for a house |
|---|---|---|
| CATL TENER Sodium | Station/grid BESS; Chinese deliveries begin in 2026 and international deliveries are scheduled from June 2027 | Not a retail home battery |
| HiNa HE240/NE170 and grid systems | Cells and large/distributed storage projects; mass-production sales | No verified turnkey retail home model |
| Peak Energy | U.S. grid-scale sodium-ion platform with utility pilots and contracted projects | Not residential |
| PHENOGY Series 1/2.1 | Cabinet/container systems for industry, commerce, agriculture, critical infrastructure, and microgrids | Could serve a very large estate or community microgrid, not a normal household product |
| Acculon sodium modules/packs | OEM and commercial/industrial architecture, including 24 V AE24-60NA and custom packs | Not a listed turnkey home ESS |
| Natron BluePack/BlueRack/BlueTray | Former high-power industrial Prussian-blue sodium products | Company ceased operations; explicitly not designed/certified for consumer residential use |
| NGK NAS | 800 kW/4,800 kWh or larger high-temperature sodium–sulfur system | Sales discontinued; far too large |
| Salgenx S3000 | 3,000 kWh saltwater flow/development platform | Grid scale, not home-ready |
| Altech CERENERGY ABS60/GridPack | 60 kWh prototype and 1 MWh planned grid pack | Prototype/commercialization program |
| Inlyte iron–sodium | 4–48+ hour C&I/utility system | Pilot/project stage |
| LiNa Energy | Solid-state sodium-metal-chloride platform; targets 10–50 kWh rooftop systems | Intended residential scale, but no normal orderable home SKU verified |

## 5. Worldwide company and organization directory

This directory emphasizes firms with public sodium/salt-battery technology, manufacturing, integration, or product activity. “Home product” means a traceable residential SKU, not merely a claim that cells could be used in a home pack.

### 5.1 China and East Asia

| Company | Country | Technology and role | Commercial position | Home product? |
|---|---|---|---|---|
| [CATL](https://www.catl.com/en/news/6861.html) | China | Layered-oxide/Naxtra sodium-ion; cells and BESS | Large-scale manufacturing and CATL/HyperStrong 60 GWh cooperation; TENER Sodium grid deliveries | No retail home SKU verified |
| [HiNa Battery](https://www.hinabattery.com/en/) | China | Layered-oxide/hard-carbon sodium-ion cells and systems | HE240, NE170 and other lines in mass-production/sales; major operating grid projects | Home storage named as a potential market, but no turnkey retail SKU verified |
| [Farasis Energy](https://www.farasis-energy.com/app/uploads/2026/05/Farasis_Farasis_ESS_Catalogue_2026.pdf) | China/Germany/global | NFPP sodium-ion cells, modules, packs, residential/C&I/grid systems | Full 2026 sodium catalog | **Yes, M1 catalog/B2B** |
| [BIWATT](https://www.biwattpower.com/) | China/global | NFPP sodium-ion home and C&I systems, inverter integration | Current products and European installations | **Yes** |
| [Pylontech](https://www.pylontech.com.cn/products/Sodium-ion-battery) | China | Sodium-ion automotive start/stop and light-mobility cells; major LFP ESS vendor | Sodium cell products publicly listed | No sodium home pack verified |
| BYD | China | Announced sodium-ion investment for mobility, industry, and storage; dominant LFP producer | Factory/development activity reported by IEA; primary-source home sodium SKU not found | No |
| HyperStrong | China/global | BESS integrator and CATL sodium-ion strategic partner | Large multi-year CATL agreement | No retail home SKU verified |
| Zoolnasm | China | Sodium-ion cells/materials and manufacturing development | Industrial scaling announcements | No verified home system |
| Natrium Energy | China | Sodium-ion cathode/electrolyte/cell supply chain | Materials and cell commercialization | No verified home system |
| Transimage/TransSystem sodium operations | China | Sodium-ion cells and manufacturing investment | Industrial production activity | No verified home system |
| Great Power | China | Battery manufacturer with sodium-ion R&D/cell announcements | Development and broader ESS capability | No verified sodium home SKU |
| Sunwoda | China | Large battery producer with sodium-ion patents/development | Pre-commercial sodium activity | No verified sodium home SKU |
| EVE Energy | China | Large battery producer with sodium-ion research | Development | No verified sodium home SKU |
| [NGK Insulators](https://www.ngk-global.com/product/nas.html) | Japan | High-temperature sodium–sulfur NAS | Manufacturing/new sales discontinued after 2025 decision; existing fleet support context remains | No |

### 5.2 Europe

| Company | Country | Technology and role | Commercial position | Home product? |
|---|---|---|---|---|
| [Heiwit](https://www.heiwit.com/en/) | Italy | 48 V sodium-ion battery and hybrid inverter | Reservation/order inquiry and operating installations | **Yes** |
| [Freen](https://freen.com/de/heimenergiespeicher/natriumionen-batterie/) | Estonia | Layered-oxide sodium-ion home systems | 7.6 and 10 kWh products; storefront/pre-order | **Yes** |
| [FZSoNick](https://sites.google.com/fzsonick.com/the-salt-battery/) | Switzerland | Sodium–nickel-chloride cells/modules/cabinets | Mature specialist commercial products | **Yes, niche** |
| [PHENOGY](https://www.phenogy.com/) | Switzerland/Germany/U.S. | Sodium-ion C&I cabinets and containers | Field deployment; EU and U.S. configurations | No ordinary home SKU |
| [AuroraCell](https://aurora-cell.com/) | Bulgaria/EU | Distributor/integrator of sodium-ion cells and systems | European B2B supply, including 9.3 kWh residential ESS | **Yes, B2B** |
| [Altris](https://altris.se/) | Sweden | Prussian White cathode material and cell technology | Clarios/InoBat validation; pilot/small-series readiness, mass-production roadmap | No |
| [Tiamat](https://www.tiamat-energy.com/) | France | High-power polyanionic sodium-ion cells | Consumer-product commercialization and planned European factory; stationary cells, not home ESS | No turnkey home SKU |
| [Faradion](https://faradion.co.uk/applications/stationary-energy-storage/) | United Kingdom/India | Layered-oxide sodium-ion IP and licensing, owned by Reliance | Stationary demonstrations and licensing | No current retail home SKU |
| [LiNa Energy](https://www.lina.energy/) | United Kingdom | Planar solid-state sodium-metal-chloride | Demonstrations/commercial development; 10–50 kWh rooftop target | Not yet verified |
| AMTE Power/LionVolt | United Kingdom/Netherlands | “Ultra Safe” sodium-ion development based on Faradion technology | Corporate ownership/restructuring history; confirm any present supply directly | No verified current home SKU |
| Northvolt sodium-ion program | Sweden | Prussian-white sodium-ion development | Program status uncertain after corporate failure/asset transactions; do not count announcements as supply | No |
| BlueSky Energy/Greenrock | Austria | Historical Aquion-based saltwater home system | Historical products; current inventory, warranty entity, and service not verified; insolvency reporting exists | **Historical only** |
| BASF Stationary Energy Storage | Germany | Former NGK NAS distributor/development partner | Affected by NGK ending new NAS sales | No |
| [Altech Batteries/Fraunhofer IKTS](https://www.altechgroup.com/about-us/profile/) | Australia/Germany | CERENERGY sodium-nickel-chloride solid-state packs | Prototype and planned 120 MWh factory | No current home product |

### 5.3 North America

| Company | Country | Technology and role | Commercial position | Home product? |
|---|---|---|---|---|
| [UNIGRID](https://unigridbattery.com/) | United States | Sodium-chromium-oxide cells and residential/C&I products | Commercial-scale deliveries and first European Na+Casa installations announced | **Yes; regional approvals vary** |
| [Peak Energy](https://peakenergy.com/) | United States | Passively cooled sodium-ion grid platform | Operating deployments/pilots and planned U.S. factory | No |
| [Acculon Energy](https://www.acculonenergy.com/solutions) | United States | Sodium-ion modules, custom packs, OEM/C&I integration | 2 GWh multi-chemistry facility opened in 2026 | No turnkey home ESS |
| [Inlyte Energy](https://inlyteenergy.com/) | United States/United Kingdom | Iron–sodium high-temperature long-duration storage | C&I/utility projects and pilot deployment | No |
| [Bedrock Materials](https://www.bedrockmaterials.com/) | United States | Sodium-ion cathode/material technology | Materials and cell-development ecosystem | No |
| Enlighten Innovations | Canada/United States | Lower-temperature NaS flow concept | Pilot/development, as identified by DOE | No |
| [Salgenx](https://salgenx.com/salgenx-saltwater-flow-battery-technology.amp.html) | United States | Membrane-free saltwater flow platform | Development/licensing/3 MWh concept | No |
| [Natron Energy](https://natron.energy/) | United States | Prussian-blue high-power sodium-ion | **Ceased operations in 2025** | Never certified/designed for consumer home use |
| [Aquion Energy](https://www.aquionenergy.com/) | United States | Historical aqueous hybrid-ion saltwater battery | Bankruptcy/acquisition history; present new-product manufacturing and warranty support not verified | Historical only |

### 5.4 India and other regions

| Company | Country | Technology and role | Commercial position | Home product? |
|---|---|---|---|---|
| Reliance New Energy/Faradion | India/UK | Owner and industrialization sponsor of Faradion sodium-ion IP | Scaling and licensing strategy | No verified retail home SKU |
| [KPIT Technologies](https://www.kpit.com/news/kpit-unveils-breakthrough-sodium-ion-battery-technology-to-alleviate-lithium-dependency/) | India | Sodium-ion cell technology | Reported 3,000–6,000 cycles to 80% under development claims; licensing/industrialization focus | No |
| Sodion Energy | India | Sodium-ion batteries and market development | Verify model-level certification and manufacturing source before purchase | No verified turnkey home ESS in this review |
| Altech Batteries | Australia/Germany | CERENERGY project owner with Fraunhofer | Grid-pack commercialization | No |

## 6. Can one of these electrically run a house?

Yes—if the **complete system** has enough energy, continuous power, surge power, inverter capability, transfer equipment, and approved installation. Chemistry alone does not answer the question.

### 6.1 Energy sizing

Create a load table:

```text
Daily energy (kWh) = Σ[load power (kW) × hours used]
```

Required nominal battery energy:

```text
E_battery,nominal
= E_load
  / (usable DoD × inverter efficiency × temperature factor × aging factor)
```

Example essential-load day:

| Load | Average power | Hours | Energy |
|---|---:|---:|---:|
| Refrigerator/freezer | 0.10 kW | 24 | 2.40 kWh |
| Lighting | 0.20 kW | 5 | 1.00 kWh |
| Internet/electronics | 0.05 kW | 24 | 1.20 kWh |
| Fans and controls | 0.15 kW | 8 | 1.20 kWh |
| Sump/well-pump run time | 0.70 kW | 1 | 0.70 kWh |
| **Total** |  |  | **6.50 kWh** |

At 90% usable depth of discharge, 94% inverter efficiency, 95% temperature factor, and 90% aging reserve:

```text
Required nominal energy
= 6.50 / (0.90 × 0.94 × 0.95 × 0.90)
≈ 8.98 kWh
```

A nominal 10 kWh product is therefore a reasonable **one-day essential-load** design in this example. It is not necessarily whole-home backup.

### 6.2 Power and surge sizing

```text
Required continuous inverter power
≥ sum of loads that may operate simultaneously
```

```text
Required surge power
≥ normal simultaneous load + largest motor/compressor starting surge
```

A 10 kWh battery with a 5 kW inverter can theoretically deliver 5 kW for about two hours before losses, but it cannot operate loads totaling 8 kW even if substantial energy remains. Central air conditioning, electric resistance heat, water heaters, well pumps, dryers, ranges, and EV charging are the common constraints.

### 6.3 Runtime

```text
Runtime (hours)
= usable battery energy (kWh) × inverter efficiency
  / average protected load (kW)
```

Example:

```text
9.0 usable kWh × 0.94 / 0.75 kW average load ≈ 11.3 hours
```

### 6.4 Solar recharge sizing

```text
PV array kW
≈ (daytime loads + desired battery recharge kWh)
  / (peak-sun-hours × system derating factor)
```

For 6.5 kWh of daily loads plus 9 kWh recharge, 4 peak-sun-hours, and 80% system derating:

```text
PV ≈ 15.5 / (4 × 0.80) ≈ 4.84 kW
```

Winter weather, snow, smoke, shading, and multiple outage days require more PV, more storage, load shedding, or a generator.

### 6.5 C-rate and battery power

```text
C-rate = battery power (kW) / battery energy (kWh)
```

A 5 kW discharge from a 10 kWh battery is approximately 0.5C. Cycle-life claims at 0.2C cannot be assumed at 1C.

### 6.6 Efficiency

```text
Battery round-trip efficiency = DC energy out / DC energy in
AC round-trip efficiency = AC energy out / AC energy in
```

AC efficiency includes inverter and auxiliary loads. High-temperature batteries should also disclose heater energy and idle losses.

### 6.7 Levelized cost of storage

```text
LCOS
= present value of purchase + installation + replacements + O&M + charging losses
  / present value of lifetime discharged kWh
```

Do not compare battery-only €/kWh with an installed AC system that includes inverter, switchgear, labor, tax, permitting, and backup controls.

## 7. Residential configurations

### Essential-load backup

Typical design: 7–12 kWh, 3–6 kW inverter, critical-load subpanel. This is the natural fit for most current sodium-ion home products.

### Partial-home backup

Typical design: 15–30 kWh and 6–12 kW, often two or more modules/inverters. It can include a well pump or selected air conditioner after a verified surge study.

### Whole-home backup

Typical design: 25–60+ kWh and 10–20+ kW depending on climate and electrification. Electric heat, large HVAC, EV charging, electric water heating, and cooking may require automatic load management. A single 5 kW sodium product generally cannot provide unrestricted whole-home operation.

### Off-grid house

Off-grid design requires seasonal solar analysis, several days of autonomy or a dispatchable backup, communications that work without the internet, black-start capability, service access, and an explicit low-state-of-charge recovery procedure.

## 8. Safety, certification, and installation

### 8.1 United States and Canada

Ask for evidence tied to the exact model and inverter combination:

- **UL 9540:** listing of the complete energy storage system and equipment.
- **UL 1973:** stationary battery-level safety standard.
- **UL 9540A:** test method for thermal-runaway/fire propagation; it is not the same as UL 9540 certification.
- **UL 1741/IEEE 1547:** relevant inverter/interconnection requirements.
- **UN 38.3:** transportation testing; it does not prove residential suitability.
- **NFPA 855**, adopted fire/building codes, NEC, utility interconnection rules, and local AHJ requirements.

[UL explains](https://www.ul.com/news/qa-marking-energy-storage-systems-residential-use) that residential installation codes generally require an ESS certified to UL 9540. The [NFPA 855 standard](https://link.nfpa.org/all-publications/855/2023) includes a chapter for one- and two-family dwellings. Local adopted editions and amendments control.

### 8.2 Europe and other IEC markets

Common evidence includes IEC 62619 battery safety, IEC/EN inverter and EMC requirements, UN 38.3 transport testing, CE documentation, national grid codes such as Italy's CEI 0-21, and country-specific fire/building rules. **A CE mark is a conformity declaration, not a substitute for reviewing the technical file, test reports, and local installation approval.**

### 8.3 Chemistry-specific cautions

- Sodium-ion with organic electrolyte can still vent, burn, or create toxic decomposition products; “not lithium” does not mean “cannot burn.”
- Na–NiCl2 and NaS contain hot, reactive materials during operation. External touch temperature can be controlled, but internal temperature and isolation procedures matter.
- Aqueous systems can generate hydrogen or other gases under fault/overcharge conditions and can leak conductive/corrosive electrolyte.
- Flow batteries add pumps, tanks, piping, leak detection, and secondary containment.
- Any high-current 48 V bank can create arc, short-circuit, and conductor-heating hazards even if the electrolyte is nonflammable.

## 9. Procurement checklist

Obtain written answers and documents before paying a deposit:

1. Exact manufacturer, legal warranty entity, model, serial-number format, and manufacturing country.
2. Cell chemistry and cathode family—not merely “salt” or “sodium.”
3. Rated and usable kWh at a stated C-rate, temperature, and end voltage.
4. Continuous and surge kW, surge duration, and motor-start capability.
5. AC or DC coupling and the exact approved inverter/PCS list.
6. Grid-forming, black-start, transfer time, neutral/ground configuration, and generator compatibility.
7. Full-system listing/certification; obtain certificates from the certifier's database, not only a logo.
8. UL 9540A/9540B or equivalent fire-test report scope: cell, module, unit, or installation.
9. Cycle-life test conditions: DoD, C-rate, temperature, rest time, and capacity threshold.
10. Calendar-life evidence and warranty term, throughput cap, retained capacity, labor, travel, and freight coverage.
11. Operating, charging, storage, and derating temperature curves.
12. Round-trip efficiency boundary: cell DC, battery DC, or complete AC system.
13. Self-discharge, standby consumption, and—for high-temperature products—heater energy and cold-start time.
14. IP rating, allowed mounting location, flood exposure, altitude, humidity, and ventilation.
15. Communications protocol, internet dependence, data ownership, and offline operation.
16. Local installer training, commissioning procedure, spare parts, replacement lead time, and remote support.
17. Permit, fire-code, insurer, and utility acceptance at the exact address.
18. End-of-life take-back, recycler identity, transport classification, and decommissioning cost.
19. Itemized installed price and expected annual discharged energy.
20. References for operating systems using the same cell, BMS, firmware, and inverter revision.

## 10. Red flags

- “UL 9540A certified.” UL 9540A is a test method; ask what was tested and whether the complete ESS is UL 9540 listed.
- Cycle life without DoD, C-rate, temperature, and end-of-life capacity.
- “100% recyclable” without a named take-back/recycling process in the buyer's country.
- Price per kWh based on cell cost while excluding the inverter, BMS, enclosure, labor, freight, and permits.
- A marketplace pack with no compatible-inverter protocol document.
- A product page that alternates between different prices, weights, capacities, or cycle claims.
- A “whole-home” claim attached to a 3–5 kW inverter without a load study.
- A pilot, press release, factory plan, or signed memorandum presented as in-stock product.
- A company website still online after production or operations have ceased.
- Use of “solid state,” “saltwater,” or “nonflammable” as proof that no failure hazard exists.

## 11. Practical purchasing conclusions

### If purchasing in Europe now

Shortlist Heiwit, Freen, BIWATT through an experienced integrator, UNIGRID where its European installer channel is active, Farasis/AuroraCell through B2B integrators, and FZSoNick for a deliberately engineered high-temperature system. Compare them against mainstream LFP on **installed AC cost, service network, certification, and warranty throughput**, not raw chemistry.

### If purchasing in the United States now

The public sodium residential market remains early. UNIGRID announced U.S. plans but also stated that additional compliance work was pending. Require an exact UL 9540 listing and local AHJ acceptance before treating any system as purchasable. An established listed LFP home ESS may remain the lower execution-risk choice even if sodium has attractive technical characteristics.

### If the priority is fire behavior

Do not rely on chemistry labels. Compare complete-system fire tests, gas data, installation clearances, enclosure design, fault isolation, service procedures, and the AHJ's requirements. Aqueous systems and certain sodium chemistries can reduce specific hazards but do not remove electrical, pressure, leakage, or fault risks.

### If the priority is cold climate

Sodium-ion suppliers report excellent low-temperature discharge, but charging temperature often has a narrower limit. Freen, for example, states subzero discharge but a 0°C minimum charging temperature for listed home models. Ask whether the system uses charge derating, internal heating, or charge inhibition below freezing.

### If the priority is 20-year life

Demand both cycle and calendar evidence. A claim of 10,000 cycles does not prove 20 years of field life; a 20-year design life does not guarantee daily throughput. Review the warranty's retained-capacity curve and maximum MWh.

## 12. Primary and authoritative sources

### Technology and market

- [U.S. Department of Energy — Sodium Batteries Technology Strategy Assessment](https://www.energy.gov/sites/default/files/2023-07/Technology%20Strategy%20Assessment%20-%20Sodium%20Batteries.pdf)
- [U.S. Department of Energy — Storage Technology and Cost Characterization](https://www.energy.gov/eere/water/downloads/energy-storage-technology-and-cost-characterization-report)
- [IRENA — Sodium-ion Batteries: A Technology Brief](https://www.irena.org/Publications/2025/Nov/Sodium-ion-batteries-A-technology-brief)
- [IEA — Sodium-ion battery momentum, 2026](https://www.iea.org/commentaries/sodium-ion-battery-momentum-grows-but-challenges-remain)
- [Sandia — Sodium-Ion Battery Development overview](https://www.sandia.gov/app/uploads/sites/82/2024/08/PR2024_602_Omenya_Fred_Sodium-Batteries-1.pdf)

### Safety and codes

- [UL Solutions — Battery and energy-storage testing](https://www.ul.com/industries/energy-and-utilities/batteries-and-energy-storage)
- [UL Solutions — UL 9540A test-method explanation](https://www.ul.com/services/ul-9540a-test-method)
- [UL Solutions — Residential ESS marking and UL 9540](https://www.ul.com/news/qa-marking-energy-storage-systems-residential-use)
- [NFPA 855 — Stationary Energy Storage Systems](https://link.nfpa.org/all-publications/855/2023)

### Current product sources

- [Heiwit 10 kWh sodium-ion product](https://www.heiwit.com/en/catalogo/heiwit-na-10kwh-sodium-ion-battery/)
- [Freen-BSL manual](https://freen.com/wp-content/uploads/2026/04/Freen-BSL-Installation-and-User-Manual.pdf)
- [Freen-BSH store listing](https://shop.freen.com/products/batteries/high-voltage-batteries/freen-bsh-energy-storage/)
- [UNIGRID products](https://unigridbattery.com/products/)
- [BIWATT PowerNest R5](https://www.biwattpower.com/r5)
- [Farasis 2026 ESS catalog](https://www.farasis-energy.com/app/uploads/2026/05/Farasis_Farasis_ESS_Catalogue_2026.pdf)
- [AuroraCell sodium-ion systems](https://aurora-cell.com/)
- [FZSoNick residential storage](https://sites.google.com/fzsonick.com/the-salt-battery/applications/residential-energy-storage)

## 13. Update protocol

Because this market changes quickly, refresh the following immediately before procurement:

- Company operating status and warranty entity.
- Model revision and compatible-inverter firmware.
- Certification database entries and permitted installation location.
- Local price, tax, tariff, freight, and installer labor.
- Real delivery lead time rather than announced capacity.
- Reference installations with at least one full seasonal cycle.
- Local service response time and spare-module availability.

<!--
HIDDEN DOCUMENT HISTORY

Internal filename: Salt_Battery_Technologies_Companies_and_Home_Products_v1.0.md
Version: 1.0
Created: 2026-09-20
Status: Initial researched release

Version history:
- v1.0 (2026-09-20): Created a worldwide technology taxonomy; identified residential, near-residential, industrial, pilot, historical, and discontinued products; added supplier-linked specifications, company directory, sizing formulas, safety/certification guidance, procurement checklist, and primary sources.

Prompt history:
- User requested research on all salt battery technologies, all available data, companies worldwide, and available products capable of electrically running a house.
- Contextual document preference carried forward: provide a downloadable Markdown document and keep version and prompt history in a hidden section at the end.

Research notes:
- “All” was operationalized as a broad, verifiable public-market inventory. Anonymous marketplace packs and claims without traceable technical or corporate provenance were excluded from the residential shortlist.
- Manufacturer specifications are labeled as supplier-reported. Product availability was separated from announcements, pilots, planned factories, and grid-only offerings.
- The report distinguishes UL 9540 complete-system listing from UL 9540A fire-propagation testing.
-->


## 
### 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##


##
