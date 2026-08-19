# Case Overview — SelAction_Janssen2019_salmon_genotyping

- **Publication:** Economic optimization of full-sib test group size and genotyping effort in a breeding program for Atlantic salmon
- **Year:** 2019
- **Simulation software:** SelAction
- **Species or population:** Atlantic salmon
- **Breeding program type:** family-based aquaculture breeding with full-sib testing and genomic relationship recovery
- **Optimization objective:** Jointly choose test-group size and genotyping effort to maximize the economic value of the breeding program.
- **Decision variable:** number of full-sibs tested and number or fraction genotyped
- **Primary metric:** discounted economic return
- **Secondary metrics:** genetic gain; selection accuracy; testing cost; genotyping cost
- **Simulation horizon:** discounted breeding-program horizon used in the article
- **Replication:** deterministic SelAction and economic calculations
- **Scenario axes:** full-sib test size; genotyping effort; unit costs
- **DOI:** [10.1186/s12711-019-0491-5](https://doi.org/10.1186/s12711-019-0491-5)

## Candidate strategies

  - `small_test_low_genotyping` — use a small full-sib test group and limited genotyping
  - `large_test_low_genotyping` — increase test-group size without matching genotyping effort
  - `small_test_high_genotyping` — prioritize genotyping within a smaller test group
  - `jointly_optimized_design` — optimize both test-group and genotyping counts under cost constraints

## Fixed design carried into model input

  - family-based salmon nucleus
  - resource accounting applied consistently

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
