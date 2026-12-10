# InvestmentAgent Trading Ideas

> Research triage only. Not financial advice.

_Short-term setup candidates based on momentum, liquidity, and catalysts._

## Metadata
- generated_at: 2026-12-10T14:17:04.661006+00:00
- provider: live
- fundamentals: finimpulse
- countries: SE, FI
- limit: 10
- enrichment_limit: 30
- enrichment: {'eligible_universe_size': 323, 'enrichment_budget': 30, 'refresh_budget': 30, 'selected_candidates': 18, 'attempts': 18, 'successful_enrichments': 17, 'cutoff_tie_count': 7, 'cutoff_tie_excluded': 0, 'cache_enabled': True, 'cache_hits': 927, 'cache_misses': 2, 'cache_max_age_days': 45, 'eligible_companies': 323, 'cached_companies': 322, 'fresh_companies': 322, 'stale_companies': 0, 'missing_companies': 1, 'oldest_retrieved_at': '2026-10-27T06:01:26.407188Z', 'newest_retrieved_at': '2026-12-10T14:17:03.322328Z', 'country_coverage': {'SE': {'eligible': 295, 'cached': 295, 'fresh': 295, 'stale': 0, 'missing': 0}, 'FI': {'eligible': 28, 'cached': 27, 'fresh': 27, 'stale': 0, 'missing': 1}}}
- fundamentals_cache: {'enabled': True, 'max_age_days': 45}
- include_first_north: True
- min_market_cap: None
- max_market_cap: None
- sector: None
- strategy: trading
- min_country_counts: {'FI': 3}
- evaluation: {'run_id': 'evaluation-86ad4b1ce48deeb6f08caff7', 'scoring_model_version': 'nordic-ranking-v1', 'decision_at': '2026-12-10T14:17:04.661006Z'}

## Source Checks
- nasdaq nordic live data: ok - universe coverage: total=937, SE=738, FI=199; STO/main_market=411, HEL/main_market=149, STO/first_north=327, HEL/first_north=50; source=https://api.nasdaq.com/api/nordic/screener/shares
- fundamentals enrichment: ok - eligible=323; budget=30; selected=18; attempts=18; successful=17; cache coverage=322/323 (fresh=322, stale=0, missing=1); cache hits=927; cache misses=2; cutoff ties=7 (0 excluded)
- finimpulse fundamentals: warning - 17/18 Finimpulse lookups parsed; valuation support 17/17; direct valuation 17/17; proxy inputs 17/17; missing valuation support 0/17
- eodhd fundamentals: warning - EODHD_API_KEY is not configured
- valuation fallback: warning - 0/1 fallback lookups parsed; 0 fallback valuation enrichments; fallback source: EODHD_API_KEY is not configured
- free fundamentals: warning - No successful Yahoo-style fundamentals lookups (0/1 Yahoo-style lookups parsed): HTTP Error 401: Unauthorized
- valuation fallback: warning - 0/1 fallback lookups parsed; 0 fallback valuation enrichments; fallback source: No successful Yahoo-style fundamentals lookups (0/1 Yahoo-style lookups parsed): HTTP Error 401: Unauthorized

## Watchlist

## #1 Elicera Therapeutics (ELIC)

`SE` | Nasdaq First North Growth Market Sweden | `first_north`

**What the company does:** Elicera Therapeutics AB (publ), a clinical stage immuno-oncology company, develops cell and gene therapies for immune-based cancer treatments in Sweden. The company's portfolio products in pipeline includes ELC-100 that is in Phase I/IIa clinical trial for neuroendocrine tumors; and ELC-201, which is in preclinical stage for the treatment of various forms of solid cancer. It is also developing ELC-301, a CAR T-cell therapy that is in Phase I/IIa clinical trial for the treatment of Non-Hodgkin's B-cell lymphoma; and ELC-401, a CAR T-cell therapy, which is in late preclinical evaluation stage for the treatment of brain tumors. Elicera Therapeutics AB (publ) has collaboration with the Vecura R&D division at Karolinska University Hospital and Uppsala University to develop a fully automated production flow of ELC-401 for use in future clinical trials. The company was incorporated in 2014 and is based in Gothenburg, Sweden.

**Score:** 12.75
**Data quality:** partial

### Reasons
- Strong intraday momentum (+11.33%)
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- Thin liquidity

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (ELIC.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #2 Stillfront Group (SF)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Stillfront Group AB (publ), together with its subsidiaries, designs, develops, markets, publishes, and sells digital games in Europe, North America, the Middle East and North Africa, and the Asia-Pacific. Its games portfolio include Supremacy 1914, Call of War: World War 2, Adult Coloring Book, Goodgame Empire, BitLife, Conflict of Nations: World War 3, Goodgame Big Farm, Sunshine Island Adventure Farm, Jawaker, Warhammer, Shishinogotoku, Empire, and Imperia. The company's games portfolio include Ellen's Garden Restoration, Too Hot to Handle 2 NETFLIX, Winked, Parchis Club, Hollywood Story, Big Farm: Mobile Harvest, Shakes & Fidget, Word Collect Word Puzzle Game, Trivia Star, Albion Online, Home Design Makeover, Property Brothers Home Design, The Grand Frontier, Nida Harb 3, and Ludo Club. The company was founded in 2010 and is headquartered in Stockholm, Sweden.

**Score:** 10
**Data quality:** partial

### Reasons
- Positive intraday momentum (+9.9%)
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (SF.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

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

## #4 Modulight Oyj (MODU)

`FI` | Nasdaq First North Growth Market Finland | `first_north`

**What the company does:** Modulight Oyj designs, manufactures, and markets lasers products for medical and other diagnostic applications. The company offers laser products for clinical applications, biomedical illumination, and ophthalmology; plug and play laser systems; laser modules and components; and diode laser chips, bars, and wafers. The company was incorporated in 2000 and is based in Tampere, Finland.

**Score:** 8.75
**Data quality:** partial

### Reasons
- Strong intraday momentum (+11.73%)
- Moderate live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- Negative operating margin

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (MODU.HE)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #5 Surgical Science Sweden (SUS)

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

## #6 Dustin Group (DUST)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Dustin Group AB (publ) engages in online information technology business in Sweden, Finland, Denmark, the Netherlands, Norway, and Belgium. The company offers various hardware, software, financing solutions, subscription services, and other related services and solutions. It serves large companies and the public sector. The company was founded in 1984 and is headquartered in Nacka, Sweden. Dustin Group AB (publ) operates as a subsidiary of AxMedia AB.

**Score:** 7
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (DUST.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #7 Enity Holding (ENITY)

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

## #8 HEBA B (HEBA B)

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

## #9 T-Drill Oyj (TDRILL)

`FI` | Nasdaq First North Growth Market Finland | `first_north`

**What the company does:** T-Drill Oyj is a Finland-listed First North Industrials company on Nasdaq First North Growth Market Finland.

**Score:** 3.5
**Data quality:** thin

### Reasons
- Strong intraday momentum (+13.4%)
- Moderate live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)

## #10 Outokumpu Oyj (OUT1V)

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
