# Case Overview — MoBPS_Pook2025_maize_rapidcycle

**Case name:** Coordinated multi-lever design of a maize rapid-cycle (pre-breeding) genomic
recurrent-selection program for sustained long-term genetic gain with maintained diversity.

**Simulation software:** MoBPS v1.9.06 (Modular Breeding Program Simulator; Pook et al. 2020), R
package for stochastic simulation of animal/plant breeding programs, run via the MoBPSweb interactive
environment (Pook et al. 2021a). Optimum-contribution mating allocation (one of the design levers) is
performed with AlphaMate v0.2.0 (Gorjanc & Hickey 2018).

**Species:** Maize (*Zea mays*) — European landrace pre-breeding material (MAZE project; founder
genotypes from Mayer et al. 2020).

**Breeding program type:** Recurrent rapid-cycle pre-breeding (genomic recurrent selection). Each
cycle: start from founder DH lines → select → half-diallel crosses → ~1,035 F2 lines → genomic
selection of the top F2s → 15 mating pairs → next cycle; a doubled-haploid product is derived from
the top F2s. Run for a long horizon of 30 breeding cycles to study *sustained* improvement.

**Decision variable:** A **coordinated choice across four interacting design levers**, not a single
scalar: (1) **training-data update** {none | phenotype crosses (F2, ~2-cycle lag) | phenotype DH
lines (~200 of ~1,035, ~4-cycle lag)}; (2) **external-germplasm introduction** and its share of
matings; (3) **mating allocation via AlphaMate** optimum-contribution selection with a tunable
gain-vs-diversity "angle"; (4) **selection intensity** at two stages (number of founder DH lines
used; number of F2 lines selected per cycle).

**Candidate levels:** training-data update ∈ {none, phenotype crosses, phenotype DH lines};
external-material share ∈ {10, 20 (baseline), 30, 50, 70, 100} %; AlphaMate angle (TargetDegrees) ∈
{10, 20, 30, 40, 50, 60, 70}; founder DH lines used ∈ 5…50 (baseline 10); F2 lines selected per cycle
∈ 10…200 (baseline 30). The task is to pick a *coordinated* setting, using three base scenarios
(baseline / phenotype-crosses / phenotype-crosses+external) as reference points.

**Primary metric:** Long-term genetic gain over 30 cycles (in genetic standard deviations, gSD) for
BOTH the DH (per-se) trait and the cross (test-cross) trait, evaluated jointly with the maintenance
of genetic diversity.

**Secondary metrics:** genetic diversity (variance of true genomic values within a cohort); share of
heterozygous variants and share of fixed markers in the F2s; prediction accuracy (correlation of true
genomic value with estimated breeding value); per-cycle gain trajectory / time-to-plateau.

**Input images:** 1 image in the model_input package — `image_01.png` = Figure 1, the schematic
overview of the rapid-cycle breeding scheme (population counts and stage labels only: 409 founders,
10 selected, ~1,035 F2, top 30, 15 pairs). Method/structure only; media-checked leak-free (no gSD /
percentage / accuracy outcome values).

**Input completeness:** High. The model_input package fully specifies the simulator (MoBPS +
AlphaMate), the baseline breeding scheme and all population counts, the trait/genetic model (3
plant-height traits as DH and cross variants; polygenic additive+dominant+epistatic QTL; equal-weight
index), all four decision levers and their exact ranges, the phenotyping lags, the 30-cycle horizon,
the evaluation-metric definitions, and the replication count (250 sims/scenario). Nothing needed to
attempt the task is withheld.

**Literature result completeness:** High. The paper reports genetic-gain values (gSD after 30 cycles)
for every base scenario and lever sweep, the optimal AlphaMate angle per base scenario with its gain,
the short- vs long-term selection-intensity trade-offs with their gains, diversity outcomes (variance
reduction, % heterozygous, % fixed) and prediction-accuracy trajectories, plus a coordinated
recommendation and explicit trade-off reasoning. All captured in `literature_reference/`
(candidate_results.csv, reference_summary.md, important_discussion.txt, result_sources.md, and result
figures Fig. 2–7).

**Code availability:** Public engine code — MoBPS (github.com/tpook92/MoBPS, v1.9.06) and AlphaMate
(github.com/AlphaGenes/alphamate, v0.2.0); the exact breeding program is supplied as a MoBPSweb
project in the article's Supplementary material. Founder genotypes public (Mayer et al. 2020); trait
model from Hölker et al. 2019. No separate paper-specific results repository.

**Closest current AI4B template:** Multi-factor breeding-program *design* optimization. Related to the
same group's resource-allocation cases (MoBPS_Hassanpour2024_resource_allocation,
MoBPS_Hassanpour2023_kernel_opt, AlphaSimR-MoBPS_Hassanpour2025_ea_wheat) in that it optimizes a
breeding program under trade-offs, but distinct in being a *coordinated multi-lever* problem over a
long horizon with an explicit gain-vs-diversity-vs-accuracy tension. Complements the AlphaSimR
scheme-design cases (e.g. Sabadin2021 training-set update, Seck2024 cycle time) with a plant
pre-breeding, diversity-preservation focus.

**AI4B category:** **B/C** — a multi-factor, *coordinated* design problem. The correct answer is a
joint strategy across four interacting levers (not a single scalar or a pick from one fixed menu),
with short-term-vs-long-term and gain-vs-diversity trade-offs that must be reasoned about together.

**Difficulty:** **Complex** — long 30-cycle horizon; multiple correlated traits each in DH and cross
variants; four levers whose optimal settings depend on one another (e.g. AlphaMate's value shrinks
once external material is used; founder count matters only without external material); a stochastic
engine requiring 250 replicates per scenario; and an explicit diversity/accuracy-collapse failure
mode that a naive fast-cycling strategy falls into.

**Main value for AI4B:** A strong test of *coordinated multi-lever reasoning under trade-offs* rather
than single-parameter optimization. Because the paper documents the failure mode (plateau from
diversity/accuracy collapse) and the marginal effect of each lever separately — including where a
lever helps only conditionally — a reviewer can check whether the agent (i) recognizes that
training-data updating and diversity replenishment are the dominant levers, (ii) matches the
phenotyping choice (crosses vs DH) to the target trait, (iii) treats AlphaMate angle and selection
intensity as second-order tuning knobs whose value is conditional, and (iv) correctly articulates how
the recommendation shifts when short-term gain vs long-term diversity is weighted more heavily.

---

## Missing information
- **No single scalar "answer":** the recommendation is a coordinated strategy, and several optima are
  conditional (e.g. optimal AlphaMate angle ≈40–50 depending on base scenario; founder-count benefit
  present only without external material). Reviewers should score coordinated reasoning and correct
  trade-off direction, not a unique numeric tuple.
- **Abstract vs Results pairing:** the abstract reports some gains as cross/DH pairs *across
  strategies* (e.g. 6.80/6.95 and 9.34/7.89 gSD), whereas Results reports full cross/DH pairs *per
  strategy*; the exact pairing is reconciled in `candidate_results.csv` notes and `result_sources.md`.
  A minor abstract-vs-text discrepancy exists for the external+DH DH-trait value (Results 7.78 vs
  abstract 7.89, rounding / comparison-base differences).
- **Qualitative curve values:** some outcomes are read from figure curves (per-cycle trajectories,
  crossover cycles ~5–7 and ~15–20, ~60% diversity retention) rather than tabulated; these are marked
  as such and cited to the relevant figure. The paper contains no numeric results table — all values
  come from the text, abstract, and Figures 2–7.
- **Prediction-accuracy curve (0.72 → 0.18; ~0.55 with cross-phenotyping)** is read from Supplementary
  Fig. S5; the supplementary figure file itself is referenced but the S-figures were not separately
  archived here (values taken from the main-text description).
- **Simulations may over-estimate diversity loss** (authors' own caveat): trait architecture is held
  constant and mutation is restricted to included SNPs, so absolute diversity-loss magnitudes are
  likely conservative (over-stated). Interpret absolute diversity numbers, not the relative
  lever comparisons, with that caution.
