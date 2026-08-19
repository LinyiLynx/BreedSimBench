# Case Overview — POPSIM_Weng2011_white_spruce_testing

- **Publication:** Allocation of varietal testing efforts for implementing conifer multi-varietal forestry using white spruce as a model species
- **Year:** 2011
- **Simulation software:** POPSIM
- **Species or population:** white spruce
- **Breeding program type:** multi-varietal forestry with family and clonal varietal testing
- **Optimization objective:** Allocate a fixed testing effort across families, varieties, and ramets to maximize gain while meeting diversity requirements.
- **Decision variable:** number of families, varieties per family, and ramets per variety
- **Primary metric:** expected genetic gain of the deployed varietal mixture
- **Secondary metrics:** status number; testing cost; selection accuracy
- **Simulation horizon:** one testing and deployment decision
- **Replication:** stochastic POPSIM replicates reported in the article
- **Scenario axes:** families; varieties per family; ramets per variety
- **DOI:** [10.1007/s13595-011-0014-1](https://doi.org/10.1007/s13595-011-0014-1)

## Candidate strategies

  - `broad_family_sampling` — test more families with fewer varieties or ramets per family
  - `deep_variety_testing` — test fewer families with more varieties and ramets
  - `balanced_allocation` — balance family breadth, variety depth, and replication
  - `status_number_constrained_optimum` — optimize the allocation under an explicit diversity constraint

## Fixed design carried into model input

  - fixed total testing effort
  - minimum status-number diversity constraint

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
