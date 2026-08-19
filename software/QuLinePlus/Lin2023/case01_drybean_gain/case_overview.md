# Case Overview — QuLinePlus_Lin2023_drybean_gain

- **Publication:** Simulations of rate of genetic gain in dry bean breeding programs
- **Year:** 2023
- **Simulation software:** QuLinePlus
- **Species or population:** dry bean
- **Breeding program type:** self-pollinated line-development program with conventional, speed-breeding, or genomic-selection pathways
- **Optimization objective:** Choose a breeding pathway and advancement method that maximize genetic gain per year for dry bean.
- **Decision variable:** technology pathway, generation-advance method, and parent number
- **Primary metric:** rate of genetic gain per year
- **Secondary metrics:** gain per cycle; cycle duration; genetic variance
- **Simulation horizon:** 10 recurrent cycles
- **Replication:** 50 simulation runs
- **Scenario axes:** technology pathway; mass/bulk/SSD/pedigree advancement; number of parents; trait
- **DOI:** [10.1007/s00122-023-04244-x](https://doi.org/10.1007/s00122-023-04244-x)

## Candidate strategies

  - `conventional_breeding` — standard seasonal generation advance and phenotypic selection
  - `speed_breeding` — rapid generation advance with phenotypic selection
  - `genomic_selection` — use genomic prediction to recycle or advance candidates

## Fixed design carried into model input

  - same founder population within trait comparisons
  - matched selection capacity where the study specifies it

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
