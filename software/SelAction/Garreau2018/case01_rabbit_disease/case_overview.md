# Case Overview — SelAction_Garreau2018_rabbit_disease

- **Publication:** Genetic Parameters for Resistance to Non-specific Diseases and Production Traits Measured in Challenging and Selection Environments; Application to a Rabbit Case
- **Year:** 2018
- **Simulation software:** SelAction
- **Species or population:** meat rabbits
- **Breeding program type:** closed nucleus with selection- and challenge-environment records
- **Optimization objective:** Choose a selection objective that improves disease resistance and production across routine and challenging environments.
- **Decision variable:** traits and environments included in the selection index
- **Primary metric:** annual genetic response in the target objective
- **Secondary metrics:** correlated response by environment; accuracy; economic response
- **Simulation horizon:** steady-state annual response
- **Replication:** deterministic SelAction calculations
- **Scenario axes:** selection objective; recording environment; trait information
- **DOI:** [10.3389/fgene.2018.00467](https://doi.org/10.3389/fgene.2018.00467)

## Candidate strategies

  - `resistance_selection_challenge` — select resistance using records from the challenging environment
  - `resistance_selection_routine` — select resistance using records from the selection environment
  - `resistance_combined` — combine resistance information from both environments
  - `production_selection` — select on production traits as the comparator objective

## Fixed design carried into model input

  - closed nucleus of 140 dams and 35 sires
  - reported genetic covariance parameters

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
