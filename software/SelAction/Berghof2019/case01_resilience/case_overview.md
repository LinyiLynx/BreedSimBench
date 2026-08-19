# Case Overview — SelAction_Berghof2019_resilience

- **Publication:** Opportunities to Improve Resilience in Animal Breeding Programs
- **Year:** 2019
- **Simulation software:** SelAction
- **Species or population:** pigs and dairy cattle
- **Breeding program type:** selection-index breeding with optional resilience indicators
- **Optimization objective:** Evaluate whether adding a resilience indicator to existing breeding objectives improves aggregate response.
- **Decision variable:** inclusion and economic weighting of a resilience indicator
- **Primary metric:** aggregate response to selection
- **Secondary metrics:** response in resilience; production response; selection accuracy
- **Simulation horizon:** steady-state annual response
- **Replication:** deterministic SelAction calculations
- **Scenario axes:** species program; indicator heritability; economic weight
- **DOI:** [10.3389/fgene.2018.00692](https://doi.org/10.3389/fgene.2018.00692)

## Candidate strategies

  - `production_index` — retain the existing production-oriented selection index
  - `production_plus_resilience` — add a resilience indicator to the selection index
  - `resilience_emphasis` — increase the relative economic emphasis on resilience

## Fixed design carried into model input

  - reported pig and dairy index structures
  - matched recording assumptions within species

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
