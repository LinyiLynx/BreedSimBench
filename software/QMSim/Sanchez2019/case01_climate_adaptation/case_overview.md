# Case Overview — QMSim_Sanchez2019_climate_adaptation

- **Publication:** Genomic selection strategies for breeding adaptation and production in dairy cattle under climate change
- **Year:** 2019
- **Simulation software:** QMSim
- **Species or population:** dairy cattle
- **Breeding program type:** genomic selection from divergent production and adaptation lines
- **Optimization objective:** Choose a genomic selection strategy that jointly improves production and adaptation under a changing climate.
- **Decision variable:** source-line contribution and multi-trait selection emphasis
- **Primary metric:** aggregate response in production and adaptation
- **Secondary metrics:** trait-specific gain; genomic prediction accuracy; inbreeding
- **Simulation horizon:** multi-generation genomic-selection horizon
- **Replication:** 5 stochastic replicates
- **Scenario axes:** selection strategy; genetic correlation; line contribution
- **DOI:** [10.1038/s41437-019-0207-1](https://doi.org/10.1038/s41437-019-0207-1)

## Candidate strategies

  - `production_only` — select primarily for production in the production line
  - `adaptation_only` — select primarily for adaptation in the adapted line
  - `joint_genomic_selection` — combine lines and select on an index of production and adaptation

## Fixed design carried into model input

  - divergent source lines
  - shared marker and QTL architecture within scenarios

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
