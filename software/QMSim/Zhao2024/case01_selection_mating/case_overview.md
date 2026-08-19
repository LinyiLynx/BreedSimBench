# Case overview — QMSim_Zhao2024_selection_mating

**Case name:** Optimal combination of selection method and mating strategy for a small
pig conservation population (Zhao et al. 2025, QMSim).

**Simulation software:** QMSim v1.10 (stochastic livestock genome simulator); optimal-
contribution-selection scenarios use the EVA program for parental-contribution allocation.

**Species:** Pig (*Sus scrofa*) — small-scale local/indigenous conservation population.

**Breeding program type:** Conservation nucleus — long-term maintenance of a precious
indigenous breed (fixed small population, discrete non-overlapping generations), not a
short-term genetic-response program.

**Decision variable:** Which COMBINATION of (a) selection method and (b) mating strategy
to apply each generation — one of 33 possible selection-by-mating combinations.

**Candidate levels:** 11 selection methods {Random, Truncation, SIREhalf-DAMfull,
SIREhalf-DAMfullRandom, SIREhalf-DAMhalf, SIREhalf-DAMhalfRandom, SIREhalf-DAMtrunc,
SIREhalf-DAMRandom, POCS, GOCS-0cM, GOCS-1cM} x 3 mating strategies {Random mating, MCPed,
MCmarker} = 33 combinations.

**Primary metric:** Balance between rate of genetic gain (delta G, slope of mean true
breeding value on generation) and rate of inbreeding (delta F = (Ft - Ft-1)/(1 - Ft-1)),
both at the 20th generation.

**Secondary metrics:** Expected heterozygosity (He), observed heterozygosity (Ho),
effective number of alleles (Ae), proportion of polymorphic loci (M01/M05), additive
genetic variance retained, and number of common ancestors retained.

**Input images:** None. No schematic/timeline figure was included in the model-input
package; all figures in the article are result figures and are reserved for the reviewer
package.

**Input completeness:** High. The model-input package fully specifies the conservation
setting, the QMSim/EVA engine, the three-stage population structure, all genome and trait
parameters, the reproduction rules for OCS and non-OCS methods, and complete definitions
of all 11 selection methods, 3 mating strategies and all metrics.

**Literature result completeness:** High. Full delta G and delta F matrices (Tables 3-4,
20th generation, 100 replicates) are transcribed; diversity, additive-variance and
common-ancestor outcomes are reported in figures (captured qualitatively with figures
cited); objective-by-objective optima and the overall best-balance recommendation are
stated explicitly in the Discussion/Conclusion.

**Code availability:** Partial/none. QMSim and EVA are publicly available programs, but no
author-specific simulation script or parameter file is provided, and there is no data
repository (simulation-only study).

**Closest current AI4B template:** QMSim conservation-genetics simulation with optimal-
contribution selection (this is the primary QMSim selection+mating trade-off template in
the AI4B pool).

**AI4B category:** C — multi-objective optimisation / trade-off reasoning across
interacting factors (selection x mating), with several partly competing objectives.

**Difficulty:** Complex — 33 interacting combinations, multiple conflicting objectives,
and a non-obvious best-balance answer that differs from each single-metric optimum.

**Main value for AI4B:** Tests whether the agent can reason about the classic genetic-gain
vs inbreeding/diversity trade-off in a small conservation population; recognise that a
minimum-coancestry mating strategy helps most under truncation selection but barely matters
under equal-family-contribution schemes; and select a balanced combination
(genomic optimal-contribution selection with genomic minimum-coancestry mating) rather than
any single-objective winner.

## Missing information

- Exact numeric values for the diversity metrics (He, Ho, Ae, M01/M05), additive genetic
  variance and number of common ancestors are shown only in figures (Figures 4-7); no
  supplementary data table of these values is provided, so they are captured qualitatively
  (with figures cited) rather than as exact numbers.
- No author-specific QMSim/EVA parameter files or scripts are provided (only the
  descriptions in the Methods), so exact reproduction depends on re-implementing the
  described set-up.
- No standard errors / confidence intervals are reported for the delta G and delta F point
  estimates in Tables 3-4 (means over 100 replicates only).
- Effective population size and starting linkage-disequilibrium of the base population are
  not stated numerically beyond the historical-population parameters.
