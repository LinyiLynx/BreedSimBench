# Case Overview — GOplan_Huang2025_crossbreeding_profit

- **Publication:** GOplan: an R package for animal breeding program design via integrating Gene Flow and Bayesian optimization methods
- **Year:** 2025
- **Simulation software:** GOplan
- **Species or population:** livestock crossbreeding model
- **Breeding program type:** purebred nucleus connected to a commercial crossbreeding system
- **Optimization objective:** Choose nucleus and crossbreeding-structure parameters that maximize whole-system profitability.
- **Decision variable:** time-indexed gene-flow and resource settings optimized by Bayesian optimization
- **Primary metric:** whole-system discounted profit
- **Secondary metrics:** genetic gain; commercial performance; program cost; gene-flow timing
- **Simulation horizon:** gene-flow investment horizon defined in the GOplan example
- **Replication:** deterministic gene-flow evaluation inside Bayesian optimization
- **Scenario axes:** program scope; resource allocation; crossbreeding structure
- **DOI:** [10.1093/g3journal/jkae284](https://doi.org/10.1093/g3journal/jkae284)

## Candidate strategies

  - `reference_structure` — evaluate the baseline nucleus and commercial crossbreeding design
  - `nucleus_optimized` — optimize selection and resource settings inside the purebred nucleus
  - `whole_system_optimized` — jointly optimize nucleus outputs and commercial crossbreeding flows

## Fixed design carried into model input

  - runCore/runWhole/runOpt workflow
  - common economic discount base

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
