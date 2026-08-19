# Case Overview — SelAction_Gunia2013_creole_goat_parasites

- **Publication:** Simulated selection responses for breeding programs including resistance and resilience to parasites in Creole goats
- **Year:** 2013
- **Simulation software:** SelAction
- **Species or population:** Creole goats
- **Breeding program type:** overlapping-generation nucleus breeding for production and parasite adaptation
- **Optimization objective:** Choose a breeding objective and information system that improves parasite adaptation without sacrificing production.
- **Decision variable:** breeding-objective trait set and selection-information source
- **Primary metric:** aggregate genetic response in the breeding objective
- **Secondary metrics:** response in parasite resistance; response in resilience; production response
- **Simulation horizon:** steady-state annual response in an overlapping nucleus
- **Replication:** deterministic SelAction calculations
- **Scenario axes:** breeding objective; information source; economic weight
- **DOI:** [10.2527/jas.2011-5071](https://doi.org/10.2527/jas.2011-5071)

## Candidate strategies

  - `production_only` — select only for production performance
  - `production_plus_resistance` — add direct parasite-resistance information
  - `production_plus_resilience` — add resilience under parasite challenge
  - `balanced_adaptation_index` — include production, resistance, and resilience in one index

## Fixed design carried into model input

  - Creole-goat nucleus structure
  - reported genetic parameters and gene flow

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
