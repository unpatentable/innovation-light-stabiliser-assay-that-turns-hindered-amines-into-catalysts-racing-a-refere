# Light Stabiliser Assay That Turns Hindered Amines into Catalysts Racing a Reference Chip

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Polymer Science](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=polymer-science)

---

### Why We Invented This Technology
Root constraint: nobody at the point of purchase can see whether a plastic contains enough of the right UV stabiliser, typically well under a few percent of its weight, so sheeting that will crumble within months looks and feels the same as sheeting that will last years. Those who suffer are displaced families (about 120 million people are forcibly displaced worldwide, though only a portion live under plastic sheeting), plus smallholders and low-income households who buy unbranded tarps, water tanks, pipe and film in high-sun regions. That plausibly means tens to hundreds of millions of exposed buyers, but this is an estimate, as no global count of failures was found. The harm is moderate for most (repeat purchases, lost water or crops) and severe for families whose roof fails in the rains. In lab ageing, an ICRC/IFRC/UNHCR project estimated about 4 months before a locally bought sheet fragmented, while the agencies' standard sheet kept 90% of its strength ([project newsletter](https://s3.eu-west-1.amazonaws.com/logcluster-web-prod-files/public/2023-04/Ecodesign%20Tarpaulin%20project%20newsletter_2022-12-short%20version.pdf)). Expected service life ranges from weeks or months for bad sheeting to at least a year for good ([Shelter Projects](https://www.shelterprojects.org/shelterprojects2017-2018/SP17-18_B02-TarpaulinDevelopment.pdf)). The best existing answer is agency specification with lab testing: UNHCR caps tensile loss at 5% after 1,500 hours of UVB exposure, roughly two months of continuous lamp time ([UNHCR specification](https://www.unhcr.org/uk/sites/uk/files/2024-05/environmentally-friendly-product-specifications-plastic-tarpaulin-with-logo.pdf)). That works for bulk agency buyers but not for a market trader, farmer, local NGO or family, who rely on brand, thickness, colour or a printed 'UV treated' claim. It remains unsolved because honest makers cannot prove their quality cheaply, dishonest ones profit from the ambiguity, additive recipes are trade secrets, and the failure is split across shelter, water, farming and energy, so no one owns it. If nothing changes, buyers keep paying repeatedly for plastic that fails early and sheds fragments into soil and water.

### The Innovation
# Light Stabiliser Assay That Turns Hindered Amines into Catalysts Racing a Reference Chip

## Abstract
Hindered amine light stabilisers (HALS) keep outdoor polyolefins alive but are invisible to the buyer. This assay inverts their role: the additive that stops oxidation in the plastic is made to drive an oxidation in a vial. A 15 mg sample is dissolved in lamp oil and its HALS is stripped into acid and converted to nitroxyl. The nitroxyl then catalytically consumes a fixed chlorine dose, metered by a self-correcting bromide loop. A reference chip of known HALS content runs alongside, and whichever spot stops turning paper blue first holds more convertible stabiliser. The estimated cost is US$0.60 and 30 minutes, with no instrument. The method is a design, not yet laboratory-tested.

## Background & Prior Work
The incumbent is accelerated weathering or laboratory extraction with chromatography; most buyers simply trust the label. **Expected margin: about 3,000 times faster than weathering and 250 times cheaper than laboratory analysis.**
*Basis: a 1,500 h lamp exposure, as in relief-tarpaulin specifications (recalled), ÷ 0.5 h = 3,000; about US$150 per laboratory sample (recalled, typically $100–300) ÷ $0.60 (own estimate) = 250.*

Weathering measures durability directly, whereas this assay measures only convertible HALS.

HALS oxidation to nitroxyl has been followed by electron spin resonance ([Geuskens & Nedelkos, 1987](https://hero.epa.gov/reference/8712313/)). Separately, Sheldon's group converted Chimassorb 944, a commercial HALS, into the alcohol-oxidation catalyst PIPO ([Dijksman et al., 2000](https://pubs.rsc.org/en/content/articlelanding/2000/cc/a909690f)). The searches found nobody using that catalysis to measure HALS in plastic goods.

## Competitive Landscape & Strategic Edge
Laboratories offer chromatography, UV spectroscopy and nitrogen analysis. Handheld infrared instruments cost thousands of dollars and struggle at 0.1–0.5 wt% additive. UV-transmission cards respond to absorbers and pigments, but HALS barely absorbs sunlight. Simple amine dyes can be misled by basic fillers and other amines. The blind spot is conceptual: analysts treat HALS as a trace substance to be detected, while catalyst chemists treat it as a cheap raw material. Joining the two views gives chemical amplification, because each active site consumes many oxidant molecules. Ordinary additives react once and stop. The assay therefore responds to the chemistry that matters, without optics, and uses commodity reagents that any regional kit-maker could pack.

## Core Concept
**Inversion and propulsion analogy.** Conventional tests ask how long plastic survives oxidation. This one asks how fast its extracted stabiliser can *cause* oxidation. Three ideas come from spacecraft propulsion. A catalyst is judged by propellant throughput, a regulated feed makes burn time depend on the catalyst alone, and a monopropellant catalyst bed destroys leftover peroxide. The chlorine dose is the tank, a bromide loop is the regulator, and nitroxyl is the catalyst.

**Step 1: Equal-mass sampling (2 min).** Cut or shave the sample until it balances a 15 mg reference chip on a pivoted-card see-saw. The chip is LDPE with 0.20 wt% Chimassorb 944, or another agreed minimum. Common HALS carry one hindered piperidine per roughly 240–350 g, so the chip holds about 30 µg ÷ 300 g/mol = 100 nmol of sites. Process sample and chip identically. Include one no-plastic blank per batch of up to eight samples.

**Step 2: Dissolve and strip (8 min).** Heat each piece in 0.3 mL C12–C16 paraffin lamp oil (flash point above 90 °C) at 115–125 °C for polyethylene, or 135–140 °C for polypropylene. Use a self-limiting PTC heater, whose resistance rises with temperature. Remove from heat and *wait until the liquid turns cloudy and has cooled below 90 °C*, since adding water to hotter oil can spatter. Add 1.0 mL of 0.1 M sodium bisulfate and shake for 2 min. Protonated HALS moves into the water. Phenolic antioxidants, slip agents, UV absorbers and carbon black largely stay with the oil and polymer gel. Draw off 0.8 mL of the lower layer through a cotton-tipped dropper.

**Step 3: Prime (5 min).** Add 21 mg sodium percarbonate (about 0.2 mmol H₂O₂), 5 mg sodium tungstate dihydrate and 25 mg sodium bicarbonate, giving pH near 9. Stand the loosely capped vial in water at 75–85 °C. Peroxotungstate converts hindered N–H to nitroxyl:

R₂NH → R₂NO•

**Step 4: Clear the peroxide (3 min).** Leftover peroxide would destroy the chlorine dose. Add 0.3 g of 0.5–1 mm MnO₂-coated ceramic granules to the *vented* vial and swirl until bubbling stops, then for one more minute. About 2.4 mL of oxygen escapes. Roughly twelve half-lives are needed to fall from 0.2 M to below 0.05 mM. At an estimated 6–12 s each, that takes 1.2–2.4 min. Cool to ambient temperature and transfer 0.6 mL to a clean vial.

**Step 5: Start the race (5–20 min).** Prepare one shared bottle of clock solution immediately before use and add 1.4 mL to every vial, so all lanes receive the same dose. Final conditions in 2.0 mL are:

| Component | Final amount | Function |
|---|---|---|
| Sodium dichloroisocyanurate | 1 µmol (2 µmol active chlorine, 1 mM) | Oxidant tank |
| Sodium bromide | 0.5 µmol (0.25 mM) | Regulator |
| Benzyl alcohol | 0.3 mmol (0.15 M) | Excess fuel |
| Bicarbonate/carbonate | 50 mM, pH 8.6–9.0 | Buffer |

**Negative feedback mechanism.** Hypochlorous acid converts bromide to hypobromous acid, which reoxidises the nitroxyl catalyst:

HOCl + Br⁻ → HOBr + Cl⁻
Refill rate = k[HOCl][Br⁻], with k ≈ 1.5 × 10³ M⁻¹s⁻¹ (recalled)

Active bromine can never exceed total bromide, which fixes the set-point. When the catalyst consumes HOBr, bromide is released, and that bromide is the reagent that drives the refill. Any deficit therefore creates its own proportional correction. Chlorinated cyanurate similarly releases HOCl as free chlorine falls. For a demand of 1.25 µM/s and 20 µM HOCl, about 42 µM bromide is exposed, a 17% droop from the set-point. Because oxidant supply and alcohol stay nearly constant, consumption is approximately linear:

t_end ≈ 0.8Q / (N × TOF)

Q is active chlorine, N is nitroxyl sites and TOF is turnovers per site per second. With 25% overall recovery, N = 25 nmol. At an assumed TOF of 0.1 s⁻¹ and Q = 2 µmol, t_end ≈ 640 s, or 11 min. A TOF range of 0.05–0.2 s⁻¹ gives 5–21 min. Manufacturers should tune Q within 1–4 µmol so the reference ends in 5–12 min.

**Readout.** Every minute, place 10 µL from each vial on starch–iodide paper preloaded with 4 nmol thiosulfate per spot. Blue means more than about 0.2 mM oxidant remains. White means the tank is at least 80% spent. Apply these rules:

1. *At 30 s all lanes must be blue.* An immediately white lane indicates leftover peroxide or another one-time reactant, so the result is invalid.
2. *The blank must remain blue* until the race ends.
3. *Sample white no later than the reference:* pass, meaning at least reference-equivalent HALS.
4. *Sample still blue when the reference turns white:* stabiliser not proven.
5. *Optional estimate:* c_sample ≈ c_reference × t_reference/t_sample, for the same HALS type.

**What makes this distinctive.** The *shape of the response over time* separates catalyst from contaminant. One-time reactants cause an early step, while nitroxyl causes a sustained linear decline. Running a matched chip also cancels most shared variation in temperature, reagent age, extraction and conversion.

## Physics & Logical Feasibility
Mass balance supports the amplification: 25 nmol of sites must consume 1,600 nmol of chlorine, or 64 turnovers each. PIPO is typically used at 1 mol%, which implies about 100. Even if all 75 nmol of unrecovered sites each took one chlorine, they would use under 4% of the tank. Acid capacity (100 µmol) covers up to 20% calcium carbonate in the sample (3 mg, 60 µmol of base). Peroxide decomposition releases about 20 J, warming 1 mL by roughly 5 °C.

Critical assumptions are fast oligomer extraction, at least 50% nitroxyl conversion in five minutes, and adequate turnover at ambient temperature. Tungstate/peroxide oxidation of hindered amines is recalled chemistry, and the searches did not confirm its rate. Conversion speed is therefore the first go/no-go experiment.

## Implementation Readiness & Key Constraints
Estimated readiness is TRL 2: the component reactions are established but the integrated assay is untested. A staged programme for human teams, costing about US$380,000 in total, could be:

- **Months 0–4 ($60,000):** Test pure Chimassorb 944, then measure conversion, turnover and peroxide clearance. Stop if the reference cannot finish within 25 min.
- **Months 4–12 ($120,000):** Test compounded films at 0, 0.05, 0.1, 0.2 and 0.4 wt% HALS, including fillers and carbon black.
- **Months 12–24 ($140,000):** Compare blind results with chromatography and artificial weathering.
- **Months 24–30 ($60,000):** Run user trials and package kits.

The main dependencies are uniform reference chips, moisture-proof reagent packs and safe hot-oil handling. Targets should be under 5% false passes at half the reference dose and correct readings by non-specialists at 15–40 °C.

## Utility & Purpose
The assay lets a buyer reject unprotected plastic before it becomes someone's roof, water supply or irrigation system. Aid agencies could check tarpaulin deliveries at the warehouse. Farmers' cooperatives could test greenhouse film and drip line before purchase, and retest offcuts during use. Water programmes could screen pale tanks and jerrycans. Recyclers could sort bales or determine how much fresh stabiliser to add. Solar installers could check uncrosslinked polyolefin cable jackets. One tester serves a whole consignment, so benefits reach people who never handle the kit. It needs hot water and a small USB power bank, but no laboratory, network connection or proprietary reader.

## Potential Applications & Impact
Beyond pass/fail screening, dilution series could guide restabilisation of recycled resin, replacing blanket overdosing. Compounders could check masterbatch mixing on the factory floor. Researchers could compare *convertible* HALS with total HALS during ageing, a functional measure that complements chromatography. Public procurement could specify a published reference chip, giving buyers and sellers the same physical benchmark.

The broader principle is functional inversion: identify a protective additive by making it catalyse a visible reaction. It may extend to other additives with catalytic redox cycles, although each would need its own chemistry. Long-term effects could include fewer premature replacements, less brittle sheeting shedding fragments, and better access for recycled polymer to durable goods. These benefits depend on test results changing purchasing decisions.

## Market/Adoption Feasibility (If Applicable)
Estimated consumables per sample are vials $0.18, droppers $0.06, reagents $0.10, granules $0.05, paper and oil $0.04, and shared controls $0.17, totalling $0.60. A reusable heater and balance might cost $15. Most ingredients are commodities used in laundry, water treatment, lamps or ceramics. Aid procurement is a sensible first market because one failed consignment affects many households and staff can be trained. Trader use should follow after packaging is simplified. Barriers include variable operator technique, chip certification and resistance from sellers of unstabilised goods. Open formulas and interchangeable chips would allow regional production, while independent reference laboratories could audit batches.

## Risk & Counterarguments
A pass is not a lifetime guarantee: thickness, pigments, heat and chemicals also govern failure. N-alkyl types such as Tinuvin 622, and N-alkoxy HALS, may read low, causing false failures. Mobile small-molecule HALS may read well yet leach later. Acid stripping can also revive HALS deactivated by sulfur pesticides, so used greenhouse film needs separate validation. Products protected only by carbon black or UV absorbers will read "not proven" and need another test. PVC and crosslinked or hydroxide-filled cable compounds are excluded initially. Hot oil can burn, and sealed peroxide vials can burst. Bulk chlorine tablets must be packed separately from acid, percarbonate and organics. Local chemical transport and disposal rules apply.

## Open Questions & Future Research Directions
Priority questions are the conversion rate of each HALS family, catalyst loss onto MnO₂, and turnover under field conditions. Does nitroxyl yield track remaining outdoor life better than total HALS? Can family-specific chips correct low N-alkyl readings? A stronger priming oxidant might broaden coverage if its residue can be removed safely. An optional ambitious embodiment would swell the surface and run the reaction directly on finished goods. It avoids cutting, but shallow extraction and variable contact could mislead users, so it should remain experimental. Combining this assay with a UV-transmission card and a carbon-black dispersion check could cover all major protection strategies.

## Novelty Threshold Justification
**Medium Novelty: a cross-domain synthesis with a new measurement mechanism.** The closest chemistry is [PIPO](https://pubs.rsc.org/en/content/articlelanding/2000/cc/a909690f), which makes a synthesis catalyst from purchased HALS. The closest analysis is [nitroxyl tracking by spin resonance](https://hero.epa.gov/reference/8712313/), which counts radicals with an instrument. Neither abstract describes extracting unknown HALS from finished plastic, activating it, and inferring its amount from catalytic oxidant burnout. The specific new combination is acid-strip selectivity, bromide-limited feedback metering, step-versus-slope rejection of interference, and a matched-chip race. Nitroxyl formation, alcohol oxidation and starch–iodide detection are not claimed individually. Three searches cannot establish absolute novelty, so a full patent search remains advisable.

## References & Prior Art Checks
- Dijksman, Arends & Sheldon, *Chem. Commun.*, 2000, 271: [PIPO](https://pubs.rsc.org/en/content/articlelanding/2000/cc/a909690f)
- Geuskens & Nedelkos, *Polym. Degrad. Stab.*, 1987, 19, 365: [HALS oxidation](https://hero.epa.gov/reference/8712313/)
- [Quantitative determination of HALS in polyolefins](https://www.sciencedirect.com/science/article/abs/pii/014139109090008U)
- [HALS determination review](https://www.researchgate.net/publication/303816439)
- Anelli et al., *J. Org. Chem.*, 1987: TEMPO/hypochlorite oxidation (recalled)

**Prior art searched:** Three queries were submitted; the tool reported shortening the second and third. Only abstracts and snippets were reviewed.

1. "determination of hindered amine light stabilizer HALS in polyolefin by oxidation to nitroxide, catalytic alcohol oxidation hypochlorite TEMPO assay, colorimetric". Used: Geuskens & Nedelkos, the determination paper and the review.
2. "patent rapid field test kit detect hindered amine light stabilizer in plastic film on-site color reaction UV stabilizer content". No matching kit was found; results were mainly stabiliser compositions, such as [US7538130B2](https://patents.google.com/patent/US7538130).
3. "Chimassorb 944 oxidized polymer immobilised TEMPO PIPO catalyst hypochlorite bromide-free alcohol oxidation Sheldon hydrogen peroxide tungstate". Used: the PIPO paper and [ACS GCI guide](https://reagents.acsgcipr.org/reagent-guides/oxidation-to-aldehyde-and-ketones/list-of-reagents/pipo-polymer-immobilised-tempo/). The tool omitted the peroxide and tungstate terms, so that step remains unchecked.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/light-stabiliser-assay-that-turns-hindered-amines-into-catalysts-racing-a-reference-chip)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-light-stabiliser-assay-that-turns-hindered-amines-into-catalysts-racing-a-reference-chip)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-light-stabiliser-assay-that-turns-hindered-amines-into-catalysts-racing-a-reference-chip)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Light-Stabiliser-Assay-That-Turns-Hindered-Amines-into-Catalysts-Racing-a-Reference-Chip.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Light-Stabiliser-Assay-That-Turns-Hindered-Amines-into-Catalysts-Racin.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Light-Stabiliser-Assay-That-Turns-Hindered-Amines-into-Catalysts-Rac.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/SO1AO0Mg1-ldgtIgigCkMffaceHYgNm9u74iO6OLwYk)
- [View Implementation Guide on Arweave](https://arweave.net/iO1Ej18T2jNn615w3MTG5v_RiCcl6_9K8tJQNfm2G-k)

**Suggested Citation:**
> Unpatentable.org (2026). *Light Stabiliser Assay That Turns Hindered Amines into Catalysts Racing a Reference Chip.* Defensive Publication Series.
> https://unpatentable.org/innovation/light-stabiliser-assay-that-turns-hindered-amines-into-catalysts-racing-a-reference-chip

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Polymer Science",
  "published": "2026-12-30",
  "arweave_main_tx": "SO1AO0Mg1-ldgtIgigCkMffaceHYgNm9u74iO6OLwYk",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "iO1Ej18T2jNn615w3MTG5v_RiCcl6_9K8tJQNfm2G-k",
  "value_unlocked": "$0.1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
