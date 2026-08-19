# Case Overview — SelAction_Schrooten2005_dairy_multistage_mas

- **Publication:** Genetic Progress in Multistage Dairy Cattle Breeding Schemes Using Genetic Markers
- **Year:** 2005
- **Simulation software:** SelAction
- **Species or population:** dairy cattle
- **Breeding program type:** multistage sire-selection program with optional marker information and embryo selection
- **Optimization objective:** Choose where marker information should enter a multistage dairy program to improve response under resource constraints.
- **Decision variable:** marker-information stage, embryo selection, and number of progeny-tested bulls
- **Primary metric:** annual genetic response in the breeding objective
- **Secondary metrics:** inbreeding; cost; selection accuracy; generation interval
- **Simulation horizon:** deterministic steady-state annual response
- **Replication:** deterministic selection-index calculation; no stochastic replicate count
- **Scenario axes:** marker information; embryo selection; progeny-test capacity
- **DOI:** [10.3168/jds.S0022-0302(05)72826-5](https://doi.org/10.3168/jds.S0022-0302(05)72826-5)

## Candidate strategies

  - `conventional_multistage` — use pedigree and progeny-test information without markers
  - `marker_early_stage` — add marker information before progeny testing
  - `marker_plus_embryo_selection` — combine marker-assisted early selection with embryo-stage selection

## Fixed design carried into model input

  - multistage dairy gene flow
  - selection-index parameters held within matched scenarios

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
