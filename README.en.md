# Atomic Layer Deposition (ALD): the Suntola ALE origin, self-limiting saturating half-reactions and high-k gate-dielectric mass manufacturing

- Date / 日期: 2026-12-10 22:07 (Asia/Shanghai)
- Field / 学科: Chemistry (thin-film / surface chemistry and semiconductor manufacturing)
- Status / 状态: Open — applied-chemistry and surface-deposition topic with a formalizable open-problem stub / 应用化学与表面沉积工艺议题，含可形式化的开放命题占位

## Background

Atomic layer deposition (ALD) builds ultra-thin films by means of alternated, saturating gas–solid half-reactions. Unlike conventional CVD, in which two precursors mix and react in the gas phase, ALD introduces the reactants in separated, alternating pulses: precursor A is first admitted and chemisorbs onto the reactive surface groups of the wafer or substrate until saturation, after which the reaction stops by itself (self-limiting); residual precursor and volatile by-products are purged away with an inert gas (Ar/N₂); precursor B is then admitted to react with the just-deposited surface layer and also saturates; another purge follows. One "pulse A — purge — pulse B — purge" cycle adds roughly one sub-monolayer increment (on the order of 0.1 nm), so thickness is set precisely by the number of cycles and decoupled from excess dose and time once the saturated regime is reached.

**Inventive origin (Suntola and ALE).** In 1974 the Finnish researcher Tuomo Suntola (born 1943 in Tampere, trained in electronics engineering and semiconductor physics) was hired by Instrumentarium Oy in Espoo to develop a reliable thin-film electroluminescent (TFEL) flat-panel display. Sputtering and vacuum evaporation could not deliver a uniform, controlled ZnS emissive layer. Starting from the symmetry of the periodic table, Suntola conceived "serving" the complementary elements of a compound sequentially, one at a time, onto the surface; if the complementary elements bond more strongly to each other than to their own kind, monoatomic layers result. The idea matured in June 1974 and was named atomic layer epitaxy (ALE). The first patent application was filed in November 1974, later granted as US 4,058,430 (Suntola & Antson, granted 1977, "Method for producing compound thin films"), initially depositing ZnS by alternating exposures to elemental Zn and S; molecular precursors (ZnCl₂/H₂S, and the more volatile diethylzinc) were adopted later so the process could run under viscous flow without high vacuum.

**Independent precursor: molecular layering.** As early as the 1960s, Valentin B. Aleskovskii and his student Stanislav I. Koltsov at the Leningrad (now Saint Petersburg) State Technological Institute independently developed "molecular layering," named in 1965; it grew out of Aleskovskii's 1950s "framework hypothesis" that surface chemical bonds differ from those in the bulk, so surface reactions have a nature independent of bulk reactions. The mainstream of modern ALD derives directly from the Finnish ALE route, but molecular layering is recognized as an independent precursor of the same principle.

**Core mechanism: self-limiting growth and the ALD window.** The defining feature of a "true ALD" process is that each half-reaction terminates on surface saturation; excess precursor does not thicken the film further. This yields sub-nanometer thickness control and exceptional conformality on high-aspect-ratio trenches. Each reaction system has an "ALD window" (a temperature range): at too low a temperature precursors may condense or adsorb insufficiently, while at too high a temperature precursor thermolysis and parasitic CVD compete with the surface reaction; both departures destroy the self-limiting growth mode.

**Application scenarios and production process.**
- **Advanced-logic high-k gate dielectrics (milestone).** As SiO₂ gate oxide shrank to a few atomic layers, leakage became the bottleneck and higher-permittivity (κ) materials were needed. In January 2007 Intel announced the first 45nm CMOS microprocessor (Penryn/Core 2) using a high-k (HfO₂/ZrO₂) plus metal gate, bringing ALD into advanced-logic high-volume manufacturing for the first time; typical hafnium precursors such as HfCl₄ and tetraethylmethylamino-hafnium (TDEAH) are cycled with ozone or water as oxidant to deposit a few nanometres of HfO₂ on monocrystalline silicon.
- **Other industrial scenarios:** high-κ dielectrics for DRAM storage capacitors, advanced-logic gate stacks and metal-interconnect barrier/liner layers, flat-panel-display films, solar cells, protective layers for lithium and solid-state batteries, anti-biofouling medical-device coatings, and atomic-scale catalyst encapsulation.
- **Industrialization:** ASM Microchemistry was founded in 1987 to bring ALE/ALD to production equipment; by the 2020s ALD had become an irreplaceable thin-film process in leading-edge chip manufacturing.

**Honors and Nobel status.** Suntola received the 2018 Millennium Technology Prize (€1 million, Technology Academy Finland) for "Enabling smart technology." It must be emphasized that ALD itself has not received the Nobel Prize in Chemistry; this repository only organizes public visibility and influence as a selection snapshot and makes no prize prediction.

## Open Question

Open question (placeholder, not proved): given a pair of gaseous precursors, can each reach a genuinely self-limiting, saturated surface half-reaction over a stable ALD temperature window, so that each cycle — regardless of excess pulse dose — adds exactly one self-limited monolayer increment, thereby making sub-nanometer thickness control and high-aspect-ratio conformality fully determined by precursor chemistry and temperature; and how do precursor thermolysis and parasitic CVD quantitatively set the upper bound of that window.

Note: the `Topic.lean` in this repository is a placeholder stub kept only for series layout; `candidateStatement` is set to `True`, and `sorry` marks "no proof attempted," not a completed or near-completed chemical/mathematical proof. The surface-chemistry proposition above is not formally developed here, and this file is not compiled or verified in the cloud.

## Expected Contribution

- Trace the Suntola 1974 ALE invention, the first US 4,058,430 (1977) patent, the evolution from elemental Zn/S to molecular precursors (ZnCl₂/H₂S, diethylzinc), and the parallel Soviet molecular-layering work of Aleskovskii/Koltsov, as a traceable fact base for Chemistry-prize assessment.
- Record the defining ALD criteria (alternating saturated half-reactions, self-limiting growth, ALD temperature window, sub-nanometer thickness, high-aspect-ratio conformality) and their correspondence to representative precursor/oxidant systems (HfCl₄, TDEAH, O₃/H₂O), providing a structured reference for comparison with CVD, PVD and sputtering.
- Present the application scenarios and production-process chain from TFEL displays to the 2007 Intel 45nm high-k mass launch and onward to DRAM, batteries and medical coatings, together with the engineering trade-offs among precursor volatility, reactivity and thermolysis.

## Limitations and Risks

- The Nobel Chemistry Prize rewards repeatable foundational breakthroughs and lasting impact; ALD is a mature engineering process whose "prize narrative" is often grouped with surface science/catalysis (2007 Ertl) or semiconductor-materials development. This repository does not predict attribution and does not equate industrial importance with prize expectation.
- This topic is a fact-organizing selection snapshot; it provides no actionable precursor recipe, temperature profile or equipment parameters, and real processing is strongly affected by substrate, precursor purity, chamber design and residual impurities.
- Years, patent numbers and journal details are taken from the original sources and granting bodies; reviews differ slightly on independent-invention priority and attribution, and this repository uses verifiable sources.
- This topic does not predict the Nobel Prize in Chemistry and does not represent original research or scholarly conclusions.

## References

- Puurunen, R. L. (2014) "A Short History of Atomic Layer Deposition: Tuomo Suntola's Atomic Layer Epitaxy," Chemical Vapor Deposition (1974 ALE invention, ZnS TFEL, first-patent lineage): https://onlinelibrary.wiley.com/doi/10.1002/cvde.201402012
- ACS Catalysis (2015) "Catalyst Design with Atomic Layer Deposition" (first ALE patent filed November 1974, ZnCl₂/H₂S molecular precursor, self-limiting growth and ALD-window definition): https://pubs.acs.org/doi/abs/10.1021/cs501862h
- IEEE Spectrum (2007) "The High-k Solution" (Intel's January 2007 first 45nm high-k + metal-gate processor, ALD single-layer self-stopping mechanism, Hf/Zr-based dielectrics): https://spectrum.ieee.org/amp/the-highk-solution-2650250656
- Millennium Technology Prize (2018) winner page: Tuomo Suntola, "Enabling smart technology" (Technology Academy Finland, €1 million): https://millenniumprize.org/winners/
- Aalto University (2025) "Invisible triumph: how a Finnish invention powers modern microelectronics" (1974 invention, semiconductor/battery/solar/medical-coating applications, 2018 Millennium Technology Prize): https://www.aalto.fi/en/news/invisible-triumph-how-a-finnish-invention-powers-modern-microelectronics
- MRS Bulletin (2011) "Progress and future directions for atomic layer deposition and ALD-based chemistry" (self-limiting conformality, high-k nanometer/sub-nanometer thickness control, molecular layer deposition): https://www.cambridge.org/core/journals/mrs-bulletin/article/progress-and-future-directions-for-atomic-layer-deposition-and-aldbased-chemistry/677C7EA34D0327433C620579CD43BC3D
- University of Helsinki / ASM International (2022) ALD Center of Excellence (ASM Microchemistry 1987, Helsinki ALD research since 1990, modern phone/computer chips contain ALD materials, 2018 Millennium Technology Prize): https://www.helsinki.fi/en/news/mathematics-and-science/university-helsinki-and-asm-international-nv-expand-collaboration-atomic-layer-deposition-ald-center-excellence
- NobelPrize.org full Chemistry-prize list (avoidance check: 2007 Ertl surface chemistry, 2019 lithium-ion battery, 2022 click chemistry): https://www.nobelprize.org/prizes/lists/all-prizes-in-chemistry/

## Repository Structure

- `README.md`: Chinese summary (this document's counterpart).
- `README.en.md`: English summary, aligned section by section with the Chinese version.
- `Topic.lean`: Lean 4 open-problem placeholder stub, namespace NobelDaily.
- `lakefile.toml`: Lake build configuration, library name `NobelDaily`.
- `lean-toolchain`: pinned Lean toolchain version.
- `.gitignore`: ignores Lean build artifacts.
- `CHANGELOG.md`: bilingual version changelog.

## License

The code and documentation in this repository are released under the Apache-2.0 license; copyright of writings, statements of individuals and institutional materials remains with their respective owners.

### Honesty Boundary

"Potential laureate" is a selection judgment based on public visibility and influence; **it is not a prize prediction and does not represent original research**. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a completed proof.
