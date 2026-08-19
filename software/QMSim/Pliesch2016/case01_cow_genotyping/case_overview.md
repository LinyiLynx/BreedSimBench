# Case Overview — QMSim_Pliesch2016_cow_genotyping

- **Publication:** Systematic genotyping of groups of cows to improve genomic estimated breeding values of selection candidates
- **Year:** 2016
- **Simulation software:** QMSim
- **Species or population:** Fleckvieh-like dairy cattle
- **Breeding program type:** dairy genomic evaluation with selective cow genotyping
- **Optimization objective:** Choose which groups of cows to genotype to improve genomic predictions for selection candidates efficiently.
- **Decision variable:** cow-group sampling rule and number of cows genotyped
- **Primary metric:** genomic prediction accuracy for selection candidates
- **Secondary metrics:** bias; reliability by candidate group; number genotyped
- **Simulation horizon:** historical population plus genomic-evaluation generation
- **Replication:** stochastic replicates reported in the article
- **Scenario axes:** cow sampling rule; number genotyped; candidate group
- **DOI:** [10.1186/s12711-016-0250-9](https://doi.org/10.1186/s12711-016-0250-9)

## Candidate strategies

  - `random_cows` — genotype a random sample of eligible cows
  - `bull_dams` — prioritize cows that are dams of selection candidates
  - `extreme_phenotypes` — select cows from phenotypic extremes
  - `family_balanced` — sample cows using family quotas

## Fixed design carried into model input

  - Fleckvieh-like demographic history
  - common marker and QTL architecture

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
