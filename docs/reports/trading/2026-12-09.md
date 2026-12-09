# InvestmentAgent Trading Ideas

> Research triage only. Not financial advice.

_Short-term setup candidates based on momentum, liquidity, and catalysts._

## Metadata
- generated_at: 2026-12-09T11:02:29.901894+00:00
- provider: live
- fundamentals: finimpulse
- countries: SE, FI
- limit: 10
- enrichment_limit: 30
- enrichment: {'eligible_universe_size': 284, 'enrichment_budget': 30, 'refresh_budget': 30, 'selected_candidates': 3, 'attempts': 3, 'successful_enrichments': 2, 'cutoff_tie_count': 19, 'cutoff_tie_excluded': 10, 'cache_enabled': True, 'cache_hits': 927, 'cache_misses': 2, 'cache_max_age_days': 45, 'eligible_companies': 284, 'cached_companies': 283, 'fresh_companies': 283, 'stale_companies': 0, 'missing_companies': 1, 'oldest_retrieved_at': '2026-10-26T06:06:25.415728Z', 'newest_retrieved_at': '2026-12-09T11:02:28.725764Z', 'country_coverage': {'SE': {'eligible': 263, 'cached': 263, 'fresh': 263, 'stale': 0, 'missing': 0}, 'FI': {'eligible': 21, 'cached': 20, 'fresh': 20, 'stale': 0, 'missing': 1}}}
- fundamentals_cache: {'enabled': True, 'max_age_days': 45}
- include_first_north: True
- min_market_cap: None
- max_market_cap: None
- sector: None
- strategy: trading
- min_country_counts: {'FI': 3}
- evaluation: {'run_id': 'evaluation-2de62ea0af26d107f8a1a18b', 'scoring_model_version': 'nordic-ranking-v1', 'decision_at': '2026-12-09T11:02:29.901894Z'}

## Source Checks
- nasdaq nordic live data: ok - universe coverage: total=937, SE=738, FI=199; STO/main_market=411, HEL/main_market=149, STO/first_north=327, HEL/first_north=50; source=https://api.nasdaq.com/api/nordic/screener/shares
- fundamentals enrichment: ok - eligible=284; budget=30; selected=3; attempts=3; successful=2; cache coverage=283/284 (fresh=283, stale=0, missing=1); cache hits=927; cache misses=2; cutoff ties=19 (10 excluded)
- finimpulse fundamentals: warning - 2/3 Finimpulse lookups parsed; valuation support 2/2; direct valuation 2/2; proxy inputs 2/2; missing valuation support 0/2
- eodhd fundamentals: warning - EODHD_API_KEY is not configured
- valuation fallback: warning - 0/1 fallback lookups parsed; 0 fallback valuation enrichments; fallback source: EODHD_API_KEY is not configured
- free fundamentals: warning - No successful Yahoo-style fundamentals lookups (0/1 Yahoo-style lookups parsed): HTTP Error 401: Unauthorized
- valuation fallback: warning - 0/1 fallback lookups parsed; 0 fallback valuation enrichments; fallback source: No successful Yahoo-style fundamentals lookups (0/1 Yahoo-style lookups parsed): HTTP Error 401: Unauthorized

## Watchlist

## #1 Modulight Oyj (MODU)

`FI` | Nasdaq First North Growth Market Finland | `first_north`

**What the company does:** Modulight Oyj designs, manufactures, and markets lasers products for medical and other diagnostic applications. The company offers laser products for clinical applications, biomedical illumination, and ophthalmology; plug and play laser systems; laser modules and components; and diode laser chips, bars, and wafers. The company was incorporated in 2000 and is based in Tampere, Finland.

**Score:** 8.75
**Data quality:** partial

### Reasons
- Strong intraday momentum (+39.93%)
- Moderate live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- Negative operating margin

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (MODU.HE)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #2 Surgical Science Sweden (SUS)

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

## #3 HEBA B (HEBA B)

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

## #4 Humble Group (HUMBLE)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Humble Group AB (publ) develops, produces, and distributes fast-moving consumer goods in Sweden and internationally. It operates through four segments: Future Snacking, Sustainable Care, Quality Nutrition, and Nordic Distribution. The Future Snacking segment offers food, snack, and confectionery products. The Sustainable Care segment provides personal care and household products, such as skincare, oral care, hair care, and personal care products. The Quality Nutrition segment offers sports nutrition products and ingredients, as well as supplements for athletes and consumers. The Nordic Distribution segment provides a range of fast-moving consumer goods through a network of wholesalers and distributors. The company also sells ingredients and other raw materials. The company offers its products through grocery retailers, distributors, and online. The company was formerly known as Bayn Group AB (publ) and changed its name to Humble Group AB (publ) in April 2021. Humble Group AB (publ) was incorporated in 2009 and is based in Stockholm, Sweden.

**Score:** 7
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (HUMBLE.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #5 Pricer B (PRIC B)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Pricer AB (publ) provides in-store digital solutions in Europe, the Middle East and Africa, the Americas, and Asia and Pacific. The company provides electronic shelf labels, such as Pricer SmartTAG Color, Pricer Avenue, and Pricer HangTAG; Pricer Plaza, a cloud-based platform for scalable management, monitoring, and integration of a digital in-store system; and The Pricer platform, an in-store digital platform. It also offers attachment solutions for furniture, rails, adapters, and holders of shelf-edge; Pricer Shelf Vision, an artificial intelligence powered cloud cameras to monitor in-stores; and Pricer StoreLink provides optical access point to supports direct connection to Pricer Plaza. The company markets and sells its products through direct sales and resellers. Pricer AB (publ) was incorporated in 1991 and is headquartered in Stockholm, Sweden.

**Score:** 7
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (PRIC-B.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #6 Prisma Properties (PRISMA)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Prisma Properties AB (publ) owns, develops, and leases retail properties in discount retail, food and grocery retail, and quick service restaurant sectors in Sweden, Denmark, Finland, and Norway. It has a agreement to acquire a fully let grocery property in Værløse and retail property in Pietarsaari, Finland through a forward purchase transaction. The company was founded in 2016 and is based in Stockholm, Sweden.

**Score:** 7
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (PRISMA.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #7 Stillfront Group (SF)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Stillfront Group AB (publ), together with its subsidiaries, designs, develops, markets, publishes, and sells digital games in Europe, North America, the Middle East and North Africa, and the Asia-Pacific. Its games portfolio include Supremacy 1914, Call of War: World War 2, Adult Coloring Book, Goodgame Empire, BitLife, Conflict of Nations: World War 3, Goodgame Big Farm, Sunshine Island Adventure Farm, Jawaker, Warhammer, Shishinogotoku, Empire, and Imperia. The company's games portfolio include Ellen's Garden Restoration, Too Hot to Handle 2 NETFLIX, Winked, Parchis Club, Hollywood Story, Big Farm: Mobile Harvest, Shakes & Fidget, Word Collect Word Puzzle Game, Trivia Star, Albion Online, Home Design Makeover, Property Brothers Home Design, The Grand Frontier, Nida Harb 3, and Ludo Club. The company was founded in 2010 and is headquartered in Stockholm, Sweden.

**Score:** 7
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (SF.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

## #8 Stenhus Fastigheter i Norden (SFAST)

`SE` | Nasdaq Stockholm | `main_market`

**What the company does:** Stenhus Fastigheter i Norden AB (publ), a real estate company, that owns and manages public and commercial properties in Sweden. Stenhus Fastigheter i Norden AB (publ) was incorporated in 2020 and is headquartered in Stockholm, Sweden.

**Score:** 7
**Data quality:** partial

### Reasons
- High live turnover
- Trading strategy boost: liquidity and momentum signals make this more relevant for a short-term watchlist.

### Risks
- None provided.

### Evidence
- [Nasdaq Nordic listing source](https://api.nasdaq.com/api/nordic/screener/shares) (nasdaq)
- [Finimpulse fundamentals lookup (SFAST.ST)](https://developers.finimpulse.com/v1/statistics/general/) (finimpulse)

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
