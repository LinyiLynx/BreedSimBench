# Case Overview — SelAction_Okeno2024_indigenous_chicken

- **Publication:** Evaluation of selection strategies in dual-purpose and specialized breeding of indigenous chicken
- **Year:** 2024
- **Simulation software:** SelAction
- **Species or population:** indigenous chickens
- **Breeding program type:** two-tier closed nucleus for dual-purpose or specialized chicken breeding
- **Optimization objective:** Choose a dual-purpose or specialized breeding strategy and trait index for indigenous chickens.
- **Decision variable:** breeding goal and traits included in the selection index
- **Primary metric:** aggregate annual genetic response
- **Secondary metrics:** trait-specific response; economic response; accuracy
- **Simulation horizon:** steady-state annual response in a two-tier program
- **Replication:** deterministic SelAction calculations
- **Scenario axes:** breeding goal; index trait set; economic weights
- **DOI:** [10.1016/j.psj.2024.103916](https://doi.org/10.1016/j.psj.2024.103916)

## Candidate strategies

  - `dual_purpose` — select jointly for meat and egg production
  - `meat_specialized` — specialize the nucleus toward growth and meat performance
  - `layer_specialized` — specialize the nucleus toward egg production

## Fixed design carried into model input

  - two-tier closed nucleus
  - reported population and genetic parameters

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
