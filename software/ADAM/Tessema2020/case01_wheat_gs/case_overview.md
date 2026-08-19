# Case overview — ADAM_Tessema2020_wheat_gs

**Case name:** Genomic vs phenotypic selection in a conventional inbred-line wheat-breeding program (ADAM, Tessema et al. 2020)

**Simulation software:** ADAM (Liu et al., 2019) — stochastic breeding-program simulator with overlapping annual cycles, QTL/marker genotypes, and (genomic) breeding-value prediction.

**Species:** Bread wheat (*Triticum aestivum*), self-pollinated inbred-line variety development. Founder genome from a realized commercial wheat data set (988 F6 lines).

**Breeding program type:** Conventional inbred-line program (cross -> selfing/single-seed descent, F1->F8, ~8 years/variety) run continuously for 25 years with up to 8 overlapping cycles; genomic selection introduced on top of an ongoing phenotypic program.

**Decision variable:** Selection strategy — phenotypic selection (PS) vs genomic selection (GS, GEBV-based from stage F5 onward) — studied across five levels of PYT-AYT genetic correlation.

**Candidate levels:** 2 strategies (PS, GS) × 5 genetic-correlation levels (0.1, 0.3, 0.5, 0.7, 0.9) = 10 scenarios. BVP-yield correlation fixed at 0.1.

**Primary metric:** Annual genetic gain (ΔG) for the AYT yield breeding goal — slope of mean true breeding value regressed on year over years 9-25, in genetic-SD units/yr (10 replicates).

**Secondary metrics:** Selection accuracy (predicted vs true breeding value); additive genetic variance within a single cycle (F1->F8) and over the 25-year program (at F5); SD of the genetic-response estimate across replicates.

**Input images:** 2 design schematics included in `model_input/input_images/` — Figure 1 (25-year overlapping-cycle program timeline) and Figure 2 (PS vs GS breeding scheme, F1->F8). Both are design-only (no results).

**Input completeness:** High. Engine, founder genome (21 chromosomes, 9582 loci, 1039 QTL), three traits with heritabilities, full per-stage breeding structure, GS reference-population growth, and evaluation protocol are all specified and reproduced in `model_input/`.

**Literature result completeness:** High for the primary metric — Table 1 gives annual genetic gain and its SD for both strategies at all five correlation levels (20 exact values). Selection-accuracy and genetic-variance values are presented only in figures/text (captured as NOT_AVAILABLE pointers with the qualitative findings).

**Code availability:** No public repository for the study-specific parameter files. The ADAM engine itself is described in Liu et al. (2019).

**Closest current AI4B template:** A strategy-comparison case (phenotypic vs genomic selection) with a secondary modulating factor — closest to other GS-vs-PS genetic-gain cases in the pool (e.g. the AlphaSimR wheat/GS templates).

**AI4B category (A/B/C):** B — strategy comparison yielding one dominant recommendation with a quantified effect size, plus a secondary factor and a trade-off to characterise.

**Difficulty:** Moderate. The primary answer (GS >> PS, ~3-fold) is large and unambiguous; nuance lies in (i) the correlation factor affecting mainly PYT not the AYT goal, (ii) the genetic-variance trade-off (GS erodes variance faster; PS ~40% more at end, corr 0.9), and (iii) reading Table 1's column order correctly (ΔG_PS, ΔG_GS, SD_GS, SD_PS).

**Main value for AI4B:** Tests whether the agent recommends genomic selection for a realistic multi-stage self-pollinated crop program, quantifies the gain uplift, correctly attributes the correlation effect to the non-goal trait, and flags the genetic-variance-erosion trade-off rather than treating "more gain" as unconditionally better.

## Missing information
- Per-cycle **selection-accuracy values** for PS and GS are not tabulated (only described as "higher under GS" and shown in figures).
- **Genetic-variance values** over cycles/years are given only in Figures 4-5 (no numeric table); the only quantified point is "~40% more variance under PS at correlation 0.9".
- Exact **economic weight** on AYT and the full genetic/residual **covariance matrices** are described structurally but not given as numbers.
- **Training-population cost** and optimum training-population size are discussed but not optimised.
- No random **seed** values reported (10 replicates; seed_count left blank in candidate_results.csv).
