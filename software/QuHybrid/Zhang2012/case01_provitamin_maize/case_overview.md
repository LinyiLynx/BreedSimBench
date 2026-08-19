# Case Overview — QuHybrid_Zhang2012_provitamin_maize

- **Publication:** Probability of success of breeding strategies for improving pro-vitamin A content in maize
- **Year:** 2012
- **Simulation software:** QuHybrid
- **Species or population:** maize
- **Breeding program type:** hybrid breeding for provitamin-A biofortification
- **Optimization objective:** Choose a breeding and marker-selection strategy that reaches a specified provitamin-A target with high probability.
- **Decision variable:** breeding strategy, marker use, and population size
- **Primary metric:** probability of reaching the provitamin-A target
- **Secondary metrics:** required population size; number of cycles; hybrid agronomic performance
- **Simulation horizon:** through production and testing of candidate hybrids
- **Replication:** probability simulation runs reported in the article
- **Scenario axes:** selection method; population size; target threshold
- **DOI:** [10.1007/s00122-012-1828-4](https://doi.org/10.1007/s00122-012-1828-4)

## Candidate strategies

  - `phenotypic_hybrid_breeding` — select parental lines and hybrids from phenotype information
  - `marker_assisted_hybrid_breeding` — track known favorable alleles during line and hybrid development
  - `combined_marker_phenotype` — combine marker enrichment with later phenotypic hybrid testing

## Fixed design carried into model input

  - hybrid breeding topology represented in QuHybrid
  - common trait model within matched strategies

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
