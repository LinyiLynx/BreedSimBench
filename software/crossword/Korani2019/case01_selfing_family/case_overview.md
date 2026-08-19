# Case Overview — crossword_Korani2019_selfing_family

- **Publication:** Crossword: A data-driven simulation language for the design of genetic-mapping experiments and breeding strategies
- **Year:** 2019
- **Simulation software:** crossword
- **Species or population:** self-pollinating crop model using empirical genomic inputs
- **Breeding program type:** selfing-family design for phenotyping or genomic selection
- **Optimization objective:** Choose family size and selfing duration that provide useful phenotype or genomic-selection accuracy.
- **Decision variable:** number of selfing generations and individuals per family
- **Primary metric:** accuracy of the breeding or mapping inference
- **Secondary metrics:** within-family segregation; homozygosity; plant and generation requirement
- **Simulation horizon:** specified number of selfing generations
- **Replication:** stochastic simulation runs reported in the article
- **Scenario axes:** family size; selfing generations; phenotyping accuracy
- **DOI:** [10.1038/s41598-018-38348-y](https://doi.org/10.1038/s41598-018-38348-y)

## Candidate strategies

  - `large_early_family` — phenotype a larger family after few selfing generations
  - `small_advanced_family` — advance more selfing generations before phenotyping a smaller family
  - `balanced_family_design` — balance family size and homozygosity under a fixed plant budget

## Fixed design carried into model input

  - empirical genomic founders
  - fixed total-resource comparisons where specified

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
