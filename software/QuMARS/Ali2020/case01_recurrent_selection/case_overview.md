# Case Overview — QuMARS_Ali2020_recurrent_selection

- **Publication:** Modeling and simulation of recurrent phenotypic and genomic selections in plant breeding under the presence of epistasis
- **Year:** 2020
- **Simulation software:** QuMARS
- **Species or population:** crop population model
- **Breeding program type:** recurrent phenotypic, marker-assisted, or genomic selection with epistasis
- **Optimization objective:** Choose a recurrent selection method that delivers durable genetic response when epistasis contributes to the trait.
- **Decision variable:** selection method and prediction model
- **Primary metric:** genetic gain across recurrent cycles
- **Secondary metrics:** prediction accuracy; genetic variance; favorable multilocus genotype frequency
- **Simulation horizon:** short- and long-term recurrent-selection horizons
- **Replication:** stochastic replicates reported in the article
- **Scenario axes:** selection method; epistasis level; heritability; cycle number
- **DOI:** [10.1016/j.cj.2020.04.002](https://doi.org/10.1016/j.cj.2020.04.002)

## Candidate strategies

  - `phenotypic_selection` — recycle candidates using observed phenotypes
  - `marker_assisted_recurrent_selection` — select using marker-effect regression for detected loci
  - `genomic_selection` — select using genome-wide prediction

## Fixed design carried into model input

  - same base population and trait architecture within each scenario
  - comparable selection intensity

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
