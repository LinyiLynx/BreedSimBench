# Case Overview — PyBrOpS_Shrote2024_multiobjective_ocs

- **Publication:** PyBrOpS: a Python package for breeding program simulation and optimization for multi-objective breeding
- **Year:** 2024
- **Simulation software:** PyBrOpS
- **Species or population:** wheat
- **Breeding program type:** multi-trait optimal-contribution parent and cross selection
- **Optimization objective:** Choose a Pareto-efficient parental contribution solution balancing multi-trait gain and relatedness.
- **Decision variable:** parental contribution vector and point selected from the Pareto frontier
- **Primary metric:** Pareto vector of multi-trait gain and group coancestry
- **Secondary metrics:** trait-specific gain; parental contribution entropy; predicted cross value
- **Simulation horizon:** one optimized crossing cycle with simulation-ready continuation
- **Replication:** optimization repetitions and stochastic simulation settings reported in the article
- **Scenario axes:** Pareto preference; trait weights; coancestry constraint
- **DOI:** [10.1093/g3journal/jkae199](https://doi.org/10.1093/g3journal/jkae199)

## Candidate strategies

  - `gain_emphasis` — choose a Pareto solution emphasizing predicted multi-trait gain
  - `balanced_tradeoff` — choose an intermediate gain-relatedness compromise
  - `diversity_emphasis` — choose a Pareto solution emphasizing low group coancestry

## Fixed design carried into model input

  - historical CIMMYT wheat genotypes
  - parental contributions sum to one

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
