# Case overview — MoBPS_Pook2026_ebv_strategy

**Case name:** Strategies to improve on selection based on estimated breeding values
(balancing short- vs long-term gain and genetic diversity)

**Simulation software:** MoBPS (Modular Breeding Program Simulator; Pook, Schlather &
Simianer 2020), R package via MoBPSweb, coupled to an evolutionary-algorithm
optimisation pipeline for the combined strategy.

**Species:** Generic livestock breeding population (illustrative additive-trait model;
the discussion contextualises results for dairy cattle, pigs, layers, and short-
generation species such as black soldier fly).

**Breeding program type:** Recurrent genomic selection with discrete, non-overlapping
generations; parents selected each generation from genotyped + phenotyped candidates
(baseline = truncation on GBLUP EBVs).

**Decision variable:** Which selection/mating strategy — or jointly optimised
combination of strategies — to use instead of, or on top of, straight EBV truncation,
in order to balance short-term genetic gain against long-term genetic gain and the
management of genetic diversity / rate of inbreeding.

**Candidate levels:** Baseline (EBV truncation) + 7 individual strategy families
[allele-frequency weighting of marker effects; average kinship as a pseudo-trait in the
index; OCS via optiSel; OCS via AlphaMate; Mendelian sampling variance; avoiding related
matings; reducing selection proportion] + 2 evolutionary-algorithm combined strategies
(long-term-focused and short-term-focused target functions). Several sub-settings are
swept within each family (~44 reported result rows).

**Primary metric:** Long-term genetic gain (mean true genetic value of production
individuals after 50 generations, in genetic-SD units) jointly with the rate of
inbreeding / retention of genetic diversity.

**Secondary metrics:** Short-term genetic gain; IBD-based inbreeding level and rate;
SD of true genetic values; share of SNPs and QTL fixed; EBV and MSV prediction accuracy;
value of the evolutionary-algorithm target function.

**Input images:** 1 (model input). `model_input/image_01.png` = Figure 1, the
mathematical shape of the candidate allele-frequency weighting functions (design-space
illustration; no outcome values). Nine data figures (Figs. 2–10) are reviewer-only in
`literature_reference/result_figures/`.

**Input completeness:** High. Engine, genome, base population, breeding cycle, all seven
strategy definitions, the combined-strategy parameterisation, metrics, replication and
horizon are fully specified from the Methods. The task is self-contained and leak-free.

**Literature result completeness:** High. Baseline and all strategy outcomes are
reported in text and Figures 2–10 (plus supplementary CSV data files S1–S6 and figure
files S1–S8). Combined-strategy optima and target-function scores are in Fig. 10 and
Table 1. A few MSV / sib-avoidance outcomes are qualitative/graph-only (flagged
NOT_AVAILABLE in the CSV with the figure cited).

**Code availability:** Public. MoBPS at github.com/tpook92/MoBPS; the evolutionary
pipeline at github.com/AHassanpour88/Evolutionary_Snakemake. Simulation and analysis
R scripts are provided as Additional Files 15 and 16. Supplementary per-generation data
are in Additional Files 1–6 (CSV). Note: the authors declare a competing interest — a
patent application on the evolutionary algorithm (BASF / Univ. Göttingen).

**Closest current AI4B template:** MoBPS_Pook2025_maize_rapidcycle and the AlphaSimR
strategy-comparison cases (e.g. Gorjanc2018_crossselection); shares the gain-vs-diversity
trade-off with the OCS/kinship-management cases. Extends them with a formal evolutionary
joint-optimisation of multiple levers.

**AI4B category:** B/C — multi-lever strategy selection with an explicit short- vs
long-term and gain-vs-diversity trade-off plus a joint-optimisation layer.

**Difficulty:** Complex. The correct answer is a *combination* of strategies (with a
nuanced trade-off critique and a warning against the gain/inbreeding ratio as a sole
metric), not a single winning lever; there is an evolutionary-algorithm optimisation
component with target-function dependence.

**Main value for AI4B:** Tests whether the agent can (1) reason about many diversity-
management levers from mechanism alone, (2) articulate the short- vs long-term gain and
inbreeding trade-offs, (3) recognise that combining strategies beats any single one,
(4) identify the most efficient single lever (OCS / kinship-in-index) for a given gain
target, and (5) critique naive single-ratio ranking — a rich, high-signal decision case.

## Missing information
- Exact evolutionary-algorithm optimum parameter values (x1–x9) for each target function
  are shown graphically (Fig. 10, Additional Files 12–13) rather than tabulated as final
  point values; reviewers should read them from those figures.
- Absolute short-term-gain trajectories per strategy are presented in figures rather than
  as single tabulated numbers; the CSV captures the reported summary values and cites the
  figure otherwise.
- The species is generic; no real breed genotypes were used (no dataset generated, per
  the data-availability statement).
