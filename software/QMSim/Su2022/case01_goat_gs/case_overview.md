# Case overview — QMSim_Su2022_goat_gs

**Case name:** Cost-effective genomic-selection configuration for cashmere/meat goats
(Yan et al. 2022, QMSim).

**Simulation software:** QMSim (forward-in-time livestock genome simulator); GEBVs
predicted with the BGLR and HIBLUP R packages.

**Species:** Goat (*Capra hircus*) — Chinese cashmere / meat goat.

**Breeding program type:** Genomic-selection breeding programme for a livestock nucleus
with a limited genotyping budget (early selection via GEBV).

**Decision variable:** How to configure the GS programme — jointly choosing (1) SNP
marker-density panel, (2) reference (training) population size, (3) buck (male:female)
ratio in the reference population, (4) assumed number of QTLs, and (5) prediction model.

**Candidate levels:** Marker density {15K, 30K, 45K, 60K}; reference size {500, 1000,
1500, 2000, 3000}; buck ratio {100M+1400F, 200M+1300F, 400M+1100F, 800M+700F, 1200M+300F,
1500M}; number of QTLs {50, 100, 150}; prediction model {GBLUP, ssGBLUP, BayesA, BayesB,
BRR, BL}.

**Primary metric:** GEBV accuracy = correlation between predicted and realized phenotype
in a fixed 1000-animal validation set (mean of 3 replicates), evaluated separately for
fibre diameter and live body weight.

**Secondary metrics:** Plateau/decline of accuracy with marker density; diminishing-
returns point for reference size; plateau of accuracy with buck number; sensitivity of
accuracy to assumed QTL number; difference in achievable accuracy between the medium- and
low-heritability trait.

**Input images:** One — `model_input/image_01_gs_scheme.png` (the article's Figure 1, a
genomic-selection workflow schematic showing only the design; no results).

**Input completeness:** High. The model-input package fully specifies the QMSim/BGLR/HIBLUP
engine, the three-stage population structure, the goat genome, both traits and their
heritabilities, the reference/validation sampling and replication, all four factors with
their candidate levels, and all six prediction-model definitions.

**Literature result completeness:** High. Five result tables (Tables 3-6, 9-10) give the
full accuracy matrices (factor level x model x trait) with means and sds; five figures show
the trends; the ANOVA (Tables 2, 7-8) and the recommended configuration are stated in the
Discussion/Conclusions.

**Code availability:** Partial/none. QMSim, BGLR and HIBLUP are public tools; no author-
specific simulation script or parameter file is provided, and there is no external data
repository (simulation-only study).

**Closest current AI4B template:** QMSim genomic-selection accuracy / resource-optimisation
simulation (marker density, training-set size, model comparison) for a livestock species.

**AI4B category:** C — multi-factor configuration/optimisation with a cost trade-off and
trait-dependent answers.

**Difficulty:** Complex — five interacting design choices, two traits of different
heritability, six models, and answers that differ between traits and are non-monotonic
(e.g. 60K panel worse than 45K for LBW; QTL optimum 50 for FD vs 100 for LBW).

**Main value for AI4B:** Tests whether the agent can reason about the classic GS accuracy-
vs-cost trade-offs — that accuracy plateaus with marker density and training-set size, that
a medium panel and a moderate reference size are sufficient, that single-step GBLUP
(ssGBLUP) tends to win on accuracy and efficiency, and that low-heritability traits achieve
lower accuracy — and give trait-specific, plateau-aware recommendations rather than "bigger
is always better".

## Missing information

- The exact reference "held-fixed" levels used when varying each single factor (e.g. which
  marker density / reference size were fixed while the buck ratio was varied) are only
  partly stated in the text; the tables report each factor's sweep but not a full-factorial
  grid.
- No standard errors / confidence intervals beyond the reported sds; significance is given
  only as Duncan grouping letters (a, b, c ...) in the tables.
- No author-specific QMSim/BGLR/HIBLUP parameter files or scripts are provided, so exact
  reproduction depends on re-implementing the described set-up.
- The economic/cost side is qualitative only — no explicit genotyping-cost model or
  cost-per-accuracy figures are given.
- Effective population size and realized LD of the simulated base population are not
  reported numerically.
