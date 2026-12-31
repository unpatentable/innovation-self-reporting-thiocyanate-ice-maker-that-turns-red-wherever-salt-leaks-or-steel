# Self-Reporting Thiocyanate Ice Maker That Turns Red Wherever Salt Leaks or Steel Corrodes

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Energy Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=energy-materials)

---

### Why We Invented This Technology
Small-scale fishers and fish traders, many of them women, lose income when catches soften before sale for lack of ice, and nearby families lose good protein. A [2026 review](https://repository.up.ac.za/server/api/core/bitstreams/170c5204-2b43-4216-884a-06a95acb3b6c/content) puts Africa's post-harvest fish losses at about 32% of output, worth roughly USD 9 billion a year. [FAO case studies in five countries](https://www.fao.org/4/i1798e/i1798e00.pdf) attribute over 70% of losses to reduced quality, so much of this is fish sold cheaply rather than thrown away, and only part of it is due to missing ice. The harm per person is often modest but recurring: [one Lake Tana study](https://www.e-fas.org/archive/view_article?pid=fas-28-1-30) found about USD 102 a year per fisher from physical loss alone. Small-scale fisheries employ roughly 60 million people worldwide (a background figure not re-checked here), but I found no count of those without ice. If nothing changes, these losses recur every season. The best current answer is solar-electric ice. Where a hub exists it works well, at [about USD 0.07/kg by the sack on Lake Victoria](https://global.chinadaily.com.cn/a/202607/24/WS6a62cb03a310986e2b46718b.html), but [FAO lists off-grid solar ice machines at about USD 12,000-14,000](https://openknowledge.fao.org/server/api/core/bitstreams/7a3f05c9-8efe-4178-a6f3-e8ba15a40c50/content), likely out of reach for small landing sites. The new opening is a [sorption-driven dissolution refrigeration cycle (Nature Energy, March 2026)](https://www.nature.com/articles/s41560-026-01992-0), which runs on 80-150 °C heat, reached -25.4 °C in prototype tests and can store energy. It follows the [dissolution barocaloric effect (Nature, January 2026)](https://www.nature.com/articles/s41586-025-10013-1), which showed 26.8 K of cooling at room temperature in a salt solution. Together they suggest that dissolving salt could deliver freezing temperatures from modest heat, without a conventional vapour compressor. Low-cost, durable, village-scale ice making remains unproven.

### The Innovation
## Abstract
This electricity-free ice maker cools by dissolving potassium thiocyanate (KSCN) in water, then recovers the salt in a solar drying tent. Its central novelty is that the cooling salt is also the safety reagent. Thiocyanate turns blood-red with ferric iron, so a thin ferric layer between the salt and food walls of each ice cell exposes a leak of about 10 microlitres. The same reaction reveals rust contamination in the salt. Liquid levels push leaks away from food. Plant-breeding methods (linked visible markers, check plots, separate lines and rogueing) become simple rules for rejecting bad cells and salt. The target is 20 kg of ice per day from about USD 1,500 of repairable, mostly plastic parts (estimate).

## Background & Prior Work
Salt-dissolution cooling is known. [US 4,010,620](https://patents.google.com/patent/US4010620A/en) dries salt solution for building cooling, [KAUST's system](https://repository.kaust.edu.sa/server/api/core/bitstreams/8830bed1-5e8c-4e4c-ae90-568a1599df4f/content) regenerates ammonium nitrate with sunlight, and a [2026 article](https://www.nature.com/articles/s44286-026-00390-3) discusses KSCN with sorbent regeneration. In the material I saw, none uses the salt's own chemistry to protect food.

The incumbent is the solar-electric ice machine. This design should cost about one-seventh as much to buy, and it needs no compressor or electronics.

*Basis:* incumbent over $10,000 (problem statement); this design about $1,500 (estimate below); 10,000 ÷ 1,500 = 6.7. Capacities may differ: if the incumbent makes 50 kg/day (assumed), cost per daily kilogram is $200 versus $75, or 2.7 times lower.

## Competitive Landscape & Strategic Edge
Competitors include photovoltaic ice makers, ammonia or activated-carbon solar ice makers, and trucked block ice. Photovoltaic machines use less collector area but depend on compressors, controllers and refrigerant technicians. Ammonia units need pressure vessels. Trucked ice needs roads and a nearby plant. A home-built solar freezer may be cheaper than a commercial machine and is the toughest challenger. This design competes where electrical repair is unavailable, or where dry salt is preferred to batteries for storing cooling. The blind spot in dissolution-cooling research is salt selection by cooling power and solubility alone. Whether an untrained operator can *see* the salt in food or corrosion in the salt is rarely treated as a selection trait.

## Core Concept
**1. A salt chosen for a linked marker.** Plant breeders use visible traits, such as purple seedlings or coloured kernels, to spot off-types without a laboratory. The marker works because it is inherited with the genotype. Likewise, an added dye can fade, separate or be forgotten, but thiocyanate cannot be separated from KSCN by dissolving and drying. In acidic solution:

Fe³⁺ + SCN⁻ ⇌ FeSCN²⁺ (blood-red; K ≈ 130 M⁻¹, ε ≈ 5,000 M⁻¹cm⁻¹, typical recalled values)

KSCN also cools strongly. Classical freezing-mixture tables (recalled) list 150 g KSCN in 100 g water falling from about 10.8 to −23.7 °C. Assuming a brine heat capacity of 2.4 kJ/kg·K, that implies about 140 kJ/kg salt before losses; this design uses 150 kJ/kg.

**2. The three-layer ice cell.** Eight flat cells each have these parts:
- **Inner sleeve:** food-grade LDPE, 150 µm, holding potable water 40 mm thick and 300 mm wide.
- **Tell-tale layer:** 1–1.5 mm white polyester felt, wetted with 0.05 M ferric chloride in 0.05 M hydrochloric acid.
- **Outer sleeve:** LDPE, 150 µm, inside a polypropylene mesh cage that prevents bulging.

The bottom 250 mm sits in brine and yields about 2.7 kg of ice. Brine density is about 1.34, so 250 mm of brine exerts the pressure of 335 mm of water. The tell-tale liquid is therefore filled at least 90 mm above brine level, and potable water at least 110 mm above it. Pressure then falls from food water to tell-tale to brine, so a hole drives flow *away from food* while the contents are liquid. Unfrozen water above the brine line stays for the next batch.

Both leak directions give a signal:
- **Salt moving inward** turns the white felt red. A 0.1-absorbance stain across a 1 mm path needs about 13 mg/L SCN⁻. In a 0.2 L layer that is about 3 mg, or roughly 5–10 µL of brine containing 0.48 g SCN⁻/mL. Even if 10 µL all reached 2.7 kg of ice, the result would be about 2 mg/L.
- **Ferric liquid moving outward** reddens the brine, and that cell's level drops, identifying it.

For comparison, the Codex raw-milk preservation guideline (recalled) adds about 14 mg/L sodium thiocyanate, or 10 mg/L SCN⁻. This is a reference point, not an approval for ice.

**3. Making ice.** The nightly charge is 67 kg water and 100 kg dry KSCN in a 200 L insulated, HDPE-lined box. Add water precooled to about 5–8 °C, then add salt in 8–10 portions with a plastic paddle, holding −4 to −12 °C. A 40 mm slab at a 6–10 K temperature difference freezes in about 2.5–4 hours (Plank estimate). Rinse the outer sleeves before lifting out ice.

**4. Factorial cold recovery.** Without precooling, most of the cooling is wasted on chilling incoming materials. Split the spent brine at −4 °C into three portions. Split tomorrow's water cans, potable water and watertight 50 mm-thick salt sacks into three matching sets. As in a breeder's factorial cross, each brine portion meets each warm set once: nine pairings in five time steps of 1.5–2 hours, using three insulated drums. The first warm set always meets the coldest portion available. Ideal mixing calculations give 76% recovery, warming the brine to about 22 °C.

| Daily energy balance (30 °C reference) | MJ |
|---|---|
| Dissolution: 100 kg × 150 kJ/kg | 15.0 |
| Cold lost in discarded brine: 400 kJ/K × 8 K | −3.2 |
| Heat leaks (allowance) | −1.5 |
| Available | 10.3 |
| Needed: 20 kg × 466 kJ/kg | 9.3 |

**5. Regeneration.** Spread the brine about 5 mm deep on black HDPE liner in a 25 m² vented polyethylene tent at 60–75 °C. Removing 67 kg water needs about 174 MJ; 20 MJ/m²·day at 35% efficiency supplies 175 MJ. Flex the liner to break up the crust. KSCN absorbs moisture above roughly 47% relative humidity, so collect it hot, at 3% moisture or less, and seal it immediately. Dry salt then stores cooling without insulation. *Optional embodiment:* indirect 80–100 °C air from a fish-smoking kiln heat exchanger shortens drying. Flames or surfaces above 150 °C must never touch the salt, because overheating can release toxic gases.

**6. Check, rogue and refresh rules.**
1. **Daily ice check.** Melt 10 mL from each cell in a white cup 30 mm deep and add 1 mL of 0.2 M acidic ferric chloride. Compare it with two check cups: blank water and a 2 mg/L SCN⁻ standard. If the standard does not redden, the test is void. If a sample is as red as the standard, discard that cell's ice.
2. **Daily cell check.** Any red felt or falling level removes the cell from service. Replace the sleeve.
3. **Salt lines.** Keep the three salt portions permanently numbered, never mixed, each with its own tent bay. Contamination stays in one line and can be traced.
4. **Weekly iron check.** Acidify only a 5 mL brine sample, outdoors. Redness deeper than a 1 mg/L iron standard means rust, dust or a cell leak.
5. **Weekly cooling check.** Dissolve 75 g salt in 50 g water beside the same mixture made from a sealed reserve, the equivalent of breeder's seed. If the temperature drop is below 90% of the reserve's, redry or refresh that line.
6. **Refresh.** Raise the brine to pH 8–9 with lime, aerate, settle and cloth-filter the iron hydroxide, then dry.

## Physics & Logical Feasibility
The balance closes with about 1 MJ spare, a margin near 10%, so insulation and cold recovery are essential. Heat-to-ice efficiency is low: 9.3 ÷ 174 gives a coefficient of performance near 0.05. This is acceptable only because the collector is cheap film. Cooling comes from dissolution enthalpy, and solar heat restores the salt, so no thermodynamic law is violated.

Three assumptions need early measurement: 150 kJ/kg effective cooling at 60 wt% salt, near-complete dissolution at −4 to −12 °C, and drying to 3% moisture in humid air. At 65 °C, coastal air containing 3.4 kPa vapour has about 14% relative humidity, which favours drying. Ferric colour needs acid and can be masked by phosphate, fluoride or citrate, hence the positive check cup.

## Implementation Readiness & Key Constraints
All materials exist; integration is untested. An estimated 27-month human-led programme:
- **Months 0–6 ($60,000):** calorimetry, solubility and colour-threshold tests.
- **Months 6–12 ($90,000):** one full unit; deliberate pinhole tests in both sleeves.
- **Months 12–18 ($110,000):** 200 accelerated cycles, food-contact testing and toxicology review.
- **Months 18–27 ($170,000):** three landing-site pilots.

The total is $430,000, below the $500,000 ceiling. Stop or resize if net output is below 15 kg/day, or if any seeded leak passes 2 mg/L into ice without an alarm.

Key constraints are KSCN supply, rain-safe tent siting, 67 L/day of low-salinity make-up water plus potable ice water, and handling about 170 kg of brine daily in cans of 25 kg or less.

## Utility & Purpose
Fishers and traders without ice must sell immediately or accept spoilage. Twenty kilograms of ice per day can support about 20–40 kg of fish in insulated boxes, depending on starting temperature and holding time (estimate). That suits a small trader group, not a whole harbour; larger sites would add units. Operators can weld sleeves with a hot bar, patch the tent and judge safety by colour, without electricity or instruments beyond a thermometer. First users would be cooperatives with sun, make-up water and insulated boxes but no dependable ice delivery. Dry salt can be prepared before a landing and used when fish arrive.

## Potential Applications & Impact
The same cell could make ice for milk collection, produce markets and disaster kitchens. Vaccine cooling would require separate qualification and should not be assumed. The three-layer wall could also be used alone, as a retrofit for other thiocyanate-based cooling equipment near food or drinking water.

The broader idea is to select working fluids by *diagnosability* as well as performance. Researchers could score salts on cooling, solubility, toxicity and a chemically inseparable visible marker, much as breeders use a multi-trait index. If validated, this could make low-cost thermal equipment safer where sensors fail or cannot be replaced. Open test recipes and pinhole protocols would also let independent workshops compare builds.

## Market/Adoption Feasibility (If Applicable)
Estimated unit cost: KSCN, 110 kg at $2.50, $275; tent, $450; insulated vat, $200; drums and cans, $120; eight cells, $80; reagents and cups, $25; labour, $200. With 10% contingency, the total is about $1,485. Losing 0.2% of the salt per cycle costs about $0.50 daily, or $0.025 per kilogram of ice; film, reagents and labour are extra. KSCN price and delivery are the largest uncertainties, so cooperatives should buy in bulk. Main barriers are daily labour, 25 m² of space and food-safety acceptance. Local plastic fabricators can supply almost everything except the salt.

## Risk & Counterarguments
Falling solar-panel prices may make small electric freezers cheaper where repair is available; this design should not be deployed there. KSCN is harmful if swallowed, affects thyroid function and can harm aquatic life, so the vat and tent need bunds and spills must be recovered. **Bleach must never contact the salt**, because toxic cyanogen compounds can form; nor should bulk brine be acidified. Ferric reagent is corrosive and requires gloves and eye protection. A colour check can be skipped or misread, including by colour-blind users, so two people should check. Sleeves may tear, and cloudy weeks stop production unless spare salt is stocked. Food and environmental regulators must approve use.

## Open Questions & Future Research Directions
Which felt gives the fastest visible stain with the least thermal resistance? How do repeated freezing, sunlight and fish residues affect ferric colour? What thiocyanate limit should apply specifically to ice? Can condensate from the first, wetter drying stage replace make-up water? A breeder-style half-diallel, testing every pair among KSCN, urea, potassium chloride and ammonium chloride, could find blends that need less KSCN while retaining enough thiocyanate for detection. Tests should also compare flat cells with standard drinking-water sachets, measure real operator workload and determine whether 200 or more cycles alter crystal size, drying rate or cooling.

## Novelty Threshold Justification
**Medium Novelty**, a cross-domain synthesis with a specific new mechanism. The closest leak-detection art found is [US 5,759,857](https://patents.google.com/patent/US5759857), which uses chemical markers to reveal heat-exchanger leaks. [US 10,615,460](https://patents.google.com/patent/US10615460B2/en) uses iron–thiocyanate chemistry for battery leaks, but fluoride *removes* the colour. [CN1378638A](https://patents.google.com/patent/CN1378638A/en) covers leak-detectable double-walled tubes. What appears new is making the dissolution-cooling salt itself the reagent, paired with a ferric interlayer and outward pressure sequence, so that one reaction reports leaks in both directions and iron contamination. KSCN cooling, solar drying and double walls are not claimed individually. Only search excerpts were reviewed, so a full patent search is still advisable.

## References & Prior Art Checks
- Found by search: the links above, plus [endothermic salt testing](https://www.sciencedirect.com/science/article/pii/S2451904926004099) and [US 11,815,307](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11815307).
- Recalled: classical freezing-mixture tables; Codex lactoperoxidase milk guideline (CAC/GL 13-1991).

**Prior art searched:**
1. "salt dissolution endothermic cooling cycle regenerated by low-grade heat 80-150 °C sub-zero refrigeration ice making urea OR ammonium nitrate OR thiocyanate evaporation crystallization 2025 2026". Used: Nature Chemical Engineering article, US 4,010,620, US 11,815,307, ScienceDirect study.
2. "thiocyanate cooling salt solution leak detection ferric iron red color indicator double-wall heat exchanger interlayer refrigerant brine contamination food ice patent". Used: US 5,759,857, US 10,615,460, CN1378638A. The tool reported shortening this query, so the interlayer and food-ice terms were not fully tested.
3. "potassium thiocyanate KSCN dissolution cooling sorbent regeneration Si Wu Nature Chemical Engineering 2026 solar ice off-grid cooling temperature". Used: KAUST paper; the primary KSCN study was not found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/self-reporting-thiocyanate-ice-maker-that-turns-red-wherever-salt-leaks-or-steel-corrodes)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-self-reporting-thiocyanate-ice-maker-that-turns-red-wherever-salt-leaks-or-steel-corrodes)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-self-reporting-thiocyanate-ice-maker-that-turns-red-wherever-salt-leaks-or-steel-corrodes)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Self-Reporting-Thiocyanate-Ice-Maker-That-Turns-Red-Wherever-Salt-Leaks-or-Steel-Corrodes.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Self-Reporting-Thiocyanate-Ice-Maker-That-Turns-Red-Wherever-Salt-Leak.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Self-Reporting-Thiocyanate-Ice-Maker-That-Turns-Red-Wherever-Salt-Le.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/yTZ6M0xtS6oVYGR-QkMXetPjcTg6vFOEAfh8V9VU5So)
- [View Implementation Guide on Arweave](https://arweave.net/QRijV19blVChdSAk4QK4BZ8teppEWi8HiuvvOR8N22Y)

**Suggested Citation:**
> Unpatentable.org (2026). *Self-Reporting Thiocyanate Ice Maker That Turns Red Wherever Salt Leaks or Steel Corrodes.* Defensive Publication Series.
> https://unpatentable.org/innovation/self-reporting-thiocyanate-ice-maker-that-turns-red-wherever-salt-leaks-or-steel-corrodes

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Energy Materials",
  "published": "2026-12-31",
  "arweave_main_tx": "yTZ6M0xtS6oVYGR-QkMXetPjcTg6vFOEAfh8V9VU5So",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "QRijV19blVChdSAk4QK4BZ8teppEWi8HiuvvOR8N22Y",
  "value_unlocked": "$0.07B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
