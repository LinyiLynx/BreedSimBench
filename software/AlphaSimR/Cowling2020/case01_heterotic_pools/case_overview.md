# Case Overview — AlphaSimR_Cowling2020_heterotic_pools

- **Publication:** In silico simulation of future hybrid performance to evaluate heterotic pool formation in a self-pollinating crop
- **Year:** 2020
- **Simulation software:** AlphaSimR
- **Species or population:** self-pollinating crop model
- **Breeding program type:** hybrid breeding with optional formation of two heterotic pools
- **Optimization objective:** Determine whether and when splitting a self-pollinating breeding population into heterotic pools improves long-term hybrid performance.
- **Decision variable:** population topology and heterotic-pool formation strategy
- **Primary metric:** hybrid genetic value after long-term selection
- **Secondary metrics:** heterosis; within-pool genetic variance; between-pool divergence
- **Simulation horizon:** 30 selection cycles
- **Replication:** stochastic replicates reported in the article
- **Scenario axes:** pool topology; dominance level; pool-formation timing
- **DOI:** [10.1038/s41598-020-61031-0](https://doi.org/10.1038/s41598-020-61031-0)

## Candidate strategies

  - `single_population` — maintain one undivided improvement population
  - `two_heterotic_pools` — form two pools and select on inter-pool hybrid performance
  - `delayed_pool_split` — improve a common population before forming two pools

## Fixed design carried into model input

  - same base population within matched scenarios
  - symmetric population sizes after pool formation

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
