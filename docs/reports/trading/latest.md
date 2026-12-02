# InvestmentAgent Trading Ideas

> Research triage only. Not financial advice.

_Short-term setup candidates based on momentum, liquidity, and catalysts._

## Metadata
- generated_at: 2026-12-02T21:22:37.055118+00:00
- provider: live
- fundamentals: finimpulse
- countries: SE, FI
- limit: 10
- enrichment_limit: 30
- enrichment: {'eligible_universe_size': 392, 'enrichment_budget': 30, 'refresh_budget': 30, 'selected_candidates': 14, 'attempts': 14, 'successful_enrichments': 12, 'cutoff_tie_count': 6, 'cutoff_tie_excluded': 5, 'cache_enabled': True, 'cache_hits': 927, 'cache_misses': 3, 'cache_max_age_days': 45, 'eligible_companies': 392, 'cached_companies': 390, 'fresh_companies': 390, 'stale_companies': 0, 'missing_companies': 2, 'oldest_retrieved_at': '2026-10-19T05:06:48.340880Z', 'newest_retrieved_at': '2026-12-02T21:22:36.586000Z', 'country_coverage': {'SE': {'eligible': 357, 'cached': 355, 'fresh': 355, 'stale': 0, 'missing': 2}, 'FI': {'eligible': 35, 'cached': 35, 'fresh': 35, 'stale': 0, 'missing': 0}}}
- fundamentals_cache: {'enabled': True, 'max_age_days': 45}
- include_first_north: True
- min_market_cap: None
- max_market_cap: None
- sector: None
- strategy: trading
- min_country_counts: {'FI': 3}
- evaluation: {'run_id': 'evaluation-d7158924e1bd1f12e044dbea', 'scoring_model_version': 'nordic-ranking-v1', 'decision_at': '2026-12-02T21:22:37.055118Z'}

## Source Checks
- nasdaq nordic live data: ok - universe coverage: total=938, SE=740, FI=198; STO/main_market=411, HEL/main_market=150, STO/first_north=329, HEL/first_north=48; source=https://api.nasdaq.com/api/nordic/screener/shares
- fundamentals enrichment: ok - eligible=392; budget=30; selected=14; attempts=14; successful=12; cache coverage=390/392 (fresh=390, stale=0, missing=2); cache hits=927; cache misses=3; cutoff ties=6 (5 excluded)
- finimpulse fundamentals: warning - 12/16 Finimpulse lookups parsed; valuation support 12/12; direct valuation 12/12; proxy inputs 12/12; missing valuation support 0/12
- eodhd fundamentals: warning - EODHD_API_KEY is not configured
- valuation fallback: warning - 0/2 fallback lookups parsed; 0 fallback valuation enrichments; fallback source: EODHD_API_KEY is not configured
- free fundamentals: warning - No successful Yahoo-style fundamentals lookups (0/4 Yahoo-style lookups parsed): HTTP Error 401: Unauthorized
- valuation fallback: warning - 0/2 fallback lookups parsed; 0 fallback valuation enrichments; fallback source: No successful Yahoo-style fundamentals lookups (0/4 Yahoo-style lookups parsed): HTTP Error 401: Unauthorized

## Watchlist

## #1 Prisjakt (PJ)

`SE` | Nasdaq First North Growth Market Sweden | `first_north`

**What the company does:** Prisjakt AB (publ), through its subsidiaries, provides online price-comparison and product-discovery services for consumer goods. The company operates the Prisjakt platform in the Nordic markets and the PriceSpy platform in international markets, where consumers compare products, prices, retailers, and offers across categories including home and household; beauty and health; clothing, shoes and accessories; computers and accessories; gaming and entertainment; audio and video; renovation and construction; mobile and GPS; children and family; sports and outdoor living; garden; vehicles and accessories; photo and video; household appliances and white goods; and a dedicated Gamer Zone. The company offers structured product information, price listings, price-history tracking, stock status and shipping cost information, price-drop and stock-availability notifications, user-written product and retailer reviews, buying guides, articles, and expert buying advice and top-list rankings. It operates themed features including Dagens Deals, Kampanjer, a used/second-hand products section called Begagnat, and the Årets produkt and Årets butik programs. The company also offers a mobile app with a barcode scanner for in-store price comparison and a shoptimera feature that compiles shopping lists and identifies the lowest total price or the fewest number of stores needed. Additionally, it provides filtering and sorting tools, personalized price alerts, product tracking, and account-based list syncing. For retailers, advertisers, and partners, the company offers click-out services on a cost-per-click basis, banner advertising placements on the website and app, feeds and featured brands, and subscription-based intelligence services providing product, price, and marketing intelligence data to merchants. It also operates Prisjakt Lite, a streamlined version of the platform used to launch and run additional markets. Prisjakt AB (publ) was founded in 2002 and is based in Ängelholm, Sweden.

**Score:** 12.5
**Data quality:** partial

### Reasons
- Strong intraday momentum (+14.22%)
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (PJ.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #2 Mendus (IMMU)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Mendus AB (publ), a biopharmaceutical company, develops immunotherapies for the treatment of myeloid blood cancers. The company's lead product is vididencel (DCP-001), which is in Phase II ADVANCE-II clinical trial for the treatment of acute myeloid leukemia (AML); Phase 2b CADENCE clinical trial to treat AML; phase 1 clinical trial for the treatment of Vital-CML; and phase 2a clinical trial for the treatment of VITAL-TFR2. It has strategic alliance with NorthX Biologic to support large-scale manufacturing and commercial launch of vididencel. The company was formerly known as Immunicum AB (publ) and changed its name to Mendus AB (publ) in June 2022. Mendus AB (publ) was incorporated in 2002 and is headquartered in Stockholm, Sweden.

**Score:** 10.5
**Data quality:** partial

### Reasons
- Strong intraday momentum (+20.95%)
- Moderate live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- Thin liquidity

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (IMMU.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #3 ByggPartner Gruppen (BYGGP)

`SE` | Nasdaq First North Growth Market Sweden | `first_north`

**What the company does:** ByggPartner Gruppen AB (publ) operates as a construction company in Sweden. The company engages in construction of community properties such as schools, health care and social care; remodeling and construction of premises, office environments, and housing; industry; and wood construction. It also operates in the contracting and construction services, as well as scaffolding and the manufacture of house components. The company was formerly known as ByggPartner i Dalarna Holding AB (publ) and changed its name to ByggPartner Gruppen AB (publ) in June 2022. ByggPartner Gruppen AB (publ) was founded in 1992 and is headquartered in Borlänge, Sweden.

**Score:** 8.75
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (BYGGP.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #4 BioInvent International (BINV)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** BioInvent International AB (publ), a clinical-stage company, discovers and develops immuno-modulatory antibodies for cancer therapy in Sweden, Europe, the United States, and internationally. The company's drug candidates include BI-1808, an anti- tumor necrosis factor receptor-2 (TNFR2) antibody in Phase 2a trial for the treatment of solid tumors and T-cell lymphoma; BI-1206, an anti-FcyRIIB antibody in Phase 2a trial for the treatment of non-Hodgkin's lymphoma, and solid tumors; BI-1910, an anti-TNFR2 antibody in Phase 1/2a clinical trial to treat solid tumors; BI-1607, an anti-FcyRIIB antibody in Phase 1b/2a clinical trial to treat solid tumors; and BT-001, an anti- cytotoxic T lymphocyte-associated protein-4 (CTLA-4) antibody in Phase 1/2a clinical trial for the treatment of solid tumors. It has a collaboration with Transgene oncolytic virus platform with BioInvent proprietary antibodies; MSD to evaluate BI-1808, BI-1910, BI-1206, BI-1607, and BT-001 in combination with Keytruda; CASI Pharmaceuticals to develop BI-1206 in both hematological and solid cancers; AstraZeneca to evaluate BI-1206 in combination with rituximab and Calquence; and XOMA. BioInvent International AB (publ) was incorporated in 1996 and is based in Lund, Sweden.

**Score:** 8.25
**Data quality:** partial

### Reasons
- Strong intraday momentum (+16.79%)
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- Negative operating margin

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (BINV.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #5 Duroc B (DURC B)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Duroc AB (publ), through its subsidiaries, acquires and develops industrial and trading companies in Sweden, rest of the Nordic countries, rest of Europe, the United States, and internationally. The company offers polypropylene-based staple fibers for the construction, furniture, filtration, and automotive industries; polypropylene-based colored filament yarn and staple fibers; fiber-based textiles for professional crop cultivation; PVC and PU-coated textiles for use in the fashion industry, protective clothing, hospital beds, car interiors, dental chairs, furniture, and wall coverings; and advanced tube bending machines for the automotive, aerospace, and furniture industries, as well as the heating, ventilation, and air conditioning industry. It also supplies machine tools, tools, machine service, and support to mechanical engineering companies; work holding tools, such as lathe chucks, threading tools, and collets; and diesel engines for industrial and marine applications, as well as associated spare parts, service, and repairs. In addition, the company engages in the provision of maintenance services for railway wheels of locomotives, as well as passenger and freight cars; street-sweeping machines and road maintenance; renovation and new manufacturing of industrial components based on laser surface treatment technology for the power, mining/steel, pulp/paper, offshore, aviation, and manufacturing industries; and customization of complete automation solutions. Duroc AB (publ) is headquartered in Stockholm, Sweden.

**Score:** 8
**Data quality:** partial

### Reasons
- Strong intraday momentum (+12.26%)
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- Thin liquidity

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (DURC-B.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #6 Surgical Science Sweden (SUS)

`SE` | Nasdaq First North Growth Market Sweden | `first_north`

**What the company does:** Surgical Science Sweden AB (publ) develops and markets virtual reality simulators and customized training solutions for evidence-based medical training in Europe, North and South America, Asia, and internationally. The company offers Angio Mentor simulator for endovascular training; BRONCH Express, a portable version of BRONCH mentor simulator; ARTHRO Mentor for arthroscopic surgery skills acquisition; BRONCH Mentor, a simulator for optimizing bronchoscopy training; GI Mentor, a simulator for GI Endoscopy; HYST Mentor for True-To-Life diagnostic and therapeutic hysteroscopy training; URO Mentor, a virtual reality simulator for endourology training; EndoSim, a realistic scope simulator; FlexVR, a flexible and portable training platform which is designed to teach basic and advanced skills for robotic surgery; and LAP Mentor provides a wide array of laparoscopic training cases. It also provides LapSim training system comprising LapSim Haptic simulator that provides laparoscopic training; LapSim essence, a portable and ready-to-use VR simulator; and LapSim 360, which provides a high-immersion virtual reality training experience; MentorLearn, an end-to-end educational platform that makes simulation course management; and LapSim ST, a training system that prepares students for the operating room. In addition, the company offers PELVIC Mentor simulator provides anatomy and pelvic exam training; Perc Mentor suite for image-guided interventions; RobotiX Mentor for practice the motor and cognitive skills for surgeons; Simball Box, which combines with digitally collected metrics into a training tool; Spine Mentor, a training simulator for minimal invasive spine surgery; TEE Express, designed to teach Trans-Esophageal Echocardiography procedure using a TEE probe; TraumaVR, an ultimate mix of manikin and VR simulation; and Ultrasound Mentor for ultrasound training with multiple medical specialties. Surgical Science AB was founded in 1997 and is based in Gothenburg, Sweden.

**Score:** 8
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (SUS.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #7 Arla Plast (ARPL)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Arla Plast AB, through its subsidiaries, manufactures, sells, and distributes extruded plastic sheets in Sweden, Germany, the Czech Republic, Spain, Finland, rest of Europe, and internationally. The company offers TPC (transparent polycarbonate) used to manufacture machine guards, noise protection, and optical products; OPC (opaque polycarbonate) for protection and details for industry, suitcases, and packaging solutions; and MWPC (multiwall polycarbonate) to manufacture pool roofs, greenhouses, and various roofs for sports arenas and train stations. The company provides PETG (polyethylene terephthalate glycol-modified) used to make shop fittings, wall coverings, and food-related products; ABS (acrylonitrile butadiene styrene) to manufacture interior and exterior vehicle parts and packaging; and PMMA (polymethyl methacrylate) for outdoor applications and shop fittings. The company's products are used in personal protection, machine protection, ice hockey rinks, vehicle parts, sound barriers and greenhouses. Arla Plast AB was incorporated in 1969 and is headquartered in Borensberg, Sweden.

**Score:** 7
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (ARPL.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #8 Outokumpu Oyj (OUT1V)

`FI` | Nasdaq Helsinki | `main_market`

**What the company does:** Outokumpu Oyj produces and sells various stainless-steel products in Finland, Germany, Italy, the United Kingdom, other European countries, North America, the Asia-Pacific, and internationally. It operates through Europe, the Americas, Ferrochrome, and Other operations segments. The company offers cold rolled coils, strips, and sheets; hot rolled coils, strips, and plates; quarto plates; precision strips; and specialized components, such as welded stainless-steel I-beams, H-beams, hollow-section tubes, bent profiles, duprof structural sections, hardened and customized press plates, suction roll shells, and blancs and disks. It also provides stainless steel powder which includes Supra 316L, Dura 17-4PH, Ultra 904L, Therma 253MA, Dura 4116, and Ni-free austenitic stainless-steel powder, ferritic grades as well as tailored product; and nickel-based alloys for environments in the process industry, oil and gas, and electric vehicles. In addition, the company offers cutting, polishing and brushing, welding, machining, plate bending and other services. Further, its products are used in various applications, including commercial kitchens, cooking, food industry, and home appliances; automotive and transportation; building and infrastructure; energy; marine; and heavy industries. Outokumpu Oyj was founded in 1910 and is headquartered in Helsinki, Finland.

**Score:** 3.25
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (OUT1V.HE)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #9 Nordea Bank Abp (NDA FI)

`FI` | Nasdaq Helsinki | `main_market`

**What the company does:** Nordea Bank Abp offers banking products and services for individuals, families, and businesses in Sweden, Finland, Norway, Denmark, and internationally. It operates through Personal Banking, Business Banking, Large Corporates & Institutions, and Asset & Wealth Management segments. The company provides various financial services to customers through mobile banking, over the phone, online meetings, and branch offices. It also offers payments, cash management, cards, working capital management, and cards and finance solutions. In addition, the company provides financing, payment, investment banking, capital market products, and securities services; and investment, savings, and risk management solutions. Further, it offers savings products and asset management, including investment funds, discretionary management, portfolio advice, and equity trading and pension accounts; and asset-based financing through leasing, hire purchase, factoring, and sales to finance partners, such as dealers, vendors and retailers, as well as life insurance and pension products and services. The company was founded in 1820 and is headquartered in Helsinki, Finland.

**Score:** 1
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (NDA-FI.HE)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #10 Neste Oyj (NESTE)

`FI` | Nasdaq Helsinki | `main_market`

**What the company does:** Neste Oyj, together with its subsidiaries, provides renewable diesel and sustainable aviation fuel in Finland, other Nordic countries, Baltic Rim, other European countries, the United States, and internationally. The company operates through Renewable Products, Oil Products, Marketing & Services segments. It produces, markets, and sells renewable diesel, sustainable aviation fuel, and related solutions. The company also provides various oil products, including diesel, gasoline, aviation and marine fuels, light and heavy fuel oils, gasoline components, and special fuels, such as small-engine gasoline, solvents, and liquid gases for retailers and distributors, oil majors and trading companies, and companies marketing lubricants and solvents. In addition, the company markets and sells lower emission fuels, oil products, and associated digital solutions to consumers, transport service providers, aviation, shipping, industrial and agricultural, and municipalities and heating fuel customers and fuel distributors; and markets transport fuels and electric vehicle charging services. The company was formerly known as Neste Oil Oyj and changed its name to Neste Oyj in June 2015. Neste Oyj was founded in 1948 and is headquartered in Espoo, Finland.

**Score:** 1
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (NESTE.HE)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)
