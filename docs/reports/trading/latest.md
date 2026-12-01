# InvestmentAgent Trading Ideas

> Research triage only. Not financial advice.

_Short-term setup candidates based on momentum, liquidity, and catalysts._

## Metadata
- generated_at: 2026-12-01T15:50:50.133080+00:00
- provider: live
- fundamentals: finimpulse
- countries: SE, FI
- limit: 10
- enrichment_limit: 30
- enrichment: {'eligible_universe_size': 384, 'enrichment_budget': 30, 'refresh_budget': 30, 'selected_candidates': 30, 'attempts': 30, 'successful_enrichments': 28, 'cutoff_tie_count': 6, 'cutoff_tie_excluded': 4, 'cache_enabled': True, 'cache_hits': 927, 'cache_misses': 3, 'cache_max_age_days': 45, 'eligible_companies': 384, 'cached_companies': 382, 'fresh_companies': 370, 'stale_companies': 12, 'missing_companies': 2, 'oldest_retrieved_at': '2026-10-15T05:01:45.897632Z', 'newest_retrieved_at': '2026-12-01T15:50:49.661300Z', 'country_coverage': {'SE': {'eligible': 349, 'cached': 347, 'fresh': 345, 'stale': 2, 'missing': 2}, 'FI': {'eligible': 35, 'cached': 35, 'fresh': 25, 'stale': 10, 'missing': 0}}}
- fundamentals_cache: {'enabled': True, 'max_age_days': 45}
- include_first_north: True
- min_market_cap: None
- max_market_cap: None
- sector: None
- strategy: trading
- min_country_counts: {'FI': 3}
- evaluation: {'run_id': 'evaluation-2f89a4132df3bf6da8221358', 'scoring_model_version': 'nordic-ranking-v1', 'decision_at': '2026-12-01T15:50:50.133080Z'}

## Source Checks
- nasdaq nordic live data: ok - universe coverage: total=938, SE=740, FI=198; STO/main_market=411, HEL/main_market=150, STO/first_north=329, HEL/first_north=48; source=https://api.nasdaq.com/api/nordic/screener/shares
- fundamentals enrichment: ok - eligible=384; budget=30; selected=30; attempts=30; successful=28; cache coverage=382/384 (fresh=370, stale=12, missing=2); cache hits=927; cache misses=3; cutoff ties=6 (4 excluded)
- finimpulse fundamentals: warning - 28/32 Finimpulse lookups parsed; valuation support 28/28; direct valuation 28/28; proxy inputs 28/28; missing valuation support 0/28
- eodhd fundamentals: warning - EODHD_API_KEY is not configured
- valuation fallback: warning - 0/2 fallback lookups parsed; 0 fallback valuation enrichments; fallback source: EODHD_API_KEY is not configured
- free fundamentals: warning - No successful Yahoo-style fundamentals lookups (0/4 Yahoo-style lookups parsed): HTTP Error 401: Unauthorized
- valuation fallback: warning - 0/2 fallback lookups parsed; 0 fallback valuation enrichments; fallback source: No successful Yahoo-style fundamentals lookups (0/4 Yahoo-style lookups parsed): HTTP Error 401: Unauthorized

## Watchlist

## #1 ByggPartner Gruppen (BYGGP)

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

## #2 Guldbrev Holding (GULD)

`SE` | Nasdaq First North Growth Market Sweden | `first_north`

**What the company does:** Guldbrev Holding AB (publ) purchases and recycles gold and jewelry from private individuals primarily in Sweden, Norway, and Finland. It offers a digitalized process for consumers to sell their gold by mail. The company was founded in 2009 and is based in Stockholm, Sweden.

**Score:** 8.75
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (GULD.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #3 Surgical Science Sweden (SUS)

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

## #4 Bonava B (BONAV B)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Bonava AB (publ), together with its subsidiaries, operates as a residential developer in Germany, Sweden, Finland, Estonia, Latvia, and Lithuania. The company constructs, develops, and sells multi-family and single-family homes, as well as semi-detached houses. It serves consumers and institutional investors. The company was founded in 1930 and is headquartered in Stockholm, Sweden.

**Score:** 7
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (BONAV-B.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #5 Enity Holding (ENITY)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Enity Holding AB (publ) operates as a mortgage bank to individuals and communities in Sweden, Norway, and Finland. The company cloud-based technology platform. It also offers mortgage products that include first and second charge mortgages and equity release loans, as well as savings accounts and deposit products. The company was formerly known as Bluestep Bank AB (publ) and changed its name to Enity Holding AB (publ) in December 2024. Enity Holding AB (publ) was incorporated in 2004 and is headquartered in Stockholm, Sweden.

**Score:** 7
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (ENITY.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #6 Fortinova Fastigheter ser. B (FNOVA B)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Fortinova Fastigheter AB (Publ) engages in acquisition, development, and management of residential properties in Sweden. The company was incorporated in 2010 and is headquartered in Varberg, Sweden.

**Score:** 7
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (FNOVA-B.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #7 HEBA B (HEBA B)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Heba Fastighets AB (publ), together with its subsidiaries, engages in the real estate business in Sweden. It also develops, owns, manages, and leases youth housing, rental housing, nursing homes, and community properties in the Stockholm region and Mälardalen Valley. The company was incorporated in 1952 and is headquartered in Stockholm, Sweden.

**Score:** 7
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (HEBA-B.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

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

## #9 Tieto Oyj (TIETO)

`FI` | Nasdaq Helsinki | `main_market`

**What the company does:** Tieto Oyj operates as a software and digital engineering company in Norway, Sweden, Finland, and internationally. It operates through four segments: Tieto Tech Consulting, Tieto Banktech, Tieto Caretech, and Tieto Indtech Services. The Tieto Tech Consulting segment provides business advisory and design, data engineering, and other software research and development services. The Tieto Banktech segment offers Banking-as-a-Service platform and software products for payments, cards, wealth management, financial crime prevention, and credit domains. The Tieto Caretech segment provides modular, open, and interoperable software for customers in the health and social care sectors. The Tieto Indtech segment offers software and services to various industries, such as case management, pulp, paper, and fiber; and supports processes, including billing and invoicing and industry messaging, as well as purchase-to-pay process automation. It serves automotive, banking and financial services, education, energy and utilities, healthcare and welfare, manufacturing, public sector, pulp, paper, fibre, packaging and tissue, and telecom sectors. The company was formerly known as TietoEVRY Oyj and changed its name to Tieto Oyj in March 2026. Tieto Oyj was incorporated in 1968 and is headquartered in Espoo, Finland.

**Score:** 1
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (TIETO.HE)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #10 Lumo Kodit Oyj (LUMO)

`FI` | Nasdaq Helsinki | `main_market`

**What the company does:** Lumo Kodit Oyj operates as a private housing investment company in Finland. The company rents apartments and offers housing services under the Lumo brand name. It also offers broadband internet connection services, as well as car sharing services. The company was formerly known as Kojamo Oyj and changed its name to Lumo Kodit Oyj in March 2026. Lumo Kodit Oyj was founded in 1969 and is headquartered in Helsinki, Finland.

**Score:** 0.25
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (LUMO.HE)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)
