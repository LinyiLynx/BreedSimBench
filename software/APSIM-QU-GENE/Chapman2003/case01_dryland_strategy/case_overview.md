# Case Overview — APSIM-QUGENE_Chapman2003_dryland_strategy

- **Publication:** Evaluating Plant Breeding Strategies by Simulating Gene Action and Dryland Environment Effects
- **Year:** 2003
- **Simulation software:** APSIM-Sorg + QU-GENE
- **Species or population:** sorghum
- **Breeding program type:** recurrent selection evaluated across sampled dryland target environments
- **Optimization objective:** Choose a breeding strategy that delivers robust genetic response across variable dryland environments.
- **Decision variable:** selection strategy and target-environment sampling design
- **Primary metric:** expected genetic response across the target population of environments
- **Secondary metrics:** response stability; genotype-by-environment interaction; probability of favorable adaptation
- **Simulation horizon:** breeding cycles and environment sequences defined in the article
- **Replication:** Monte Carlo environment and genetic replicates reported in the article
- **Scenario axes:** gene-action model; dryland environment type; selection strategy
- **DOI:** [10.2134/agronj2003.9900](https://doi.org/10.2134/agronj2003.9900)

## Candidate strategies

  - `phenotype_led_strategy` — select from field phenotypes across the sampled target environments
  - `gene_informed_strategy` — use modeled gene effects together with environment simulation in selection
  - `environment_targeted_strategy` — weight selection toward a defined subset of dryland environment types

## Fixed design carried into model input

  - APSIM-Sorg supplies environment-dependent phenotypes
  - QU-GENE supplies genetic segregation and selection

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
