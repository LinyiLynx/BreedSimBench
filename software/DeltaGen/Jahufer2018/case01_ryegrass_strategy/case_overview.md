# Case Overview — DeltaGen_Jahufer2018_ryegrass_strategy

- **Publication:** DeltaGen: A Comprehensive Decision Support Tool for Plant Breeders
- **Year:** 2018
- **Simulation software:** DeltaGen
- **Species or population:** perennial ryegrass
- **Breeding program type:** half-sib forage breeding evaluated with real trial estimates
- **Optimization objective:** Choose a selection method that provides an attractive predicted gain-to-cost tradeoff for a forage program.
- **Decision variable:** selection method and stage-specific testing intensity
- **Primary metric:** predicted genetic gain per cycle
- **Secondary metrics:** cost per cycle; cycle length; gain per year
- **Simulation horizon:** one decision cycle with long-term projection fields
- **Replication:** deterministic prediction from estimated genetic parameters
- **Scenario axes:** selection method; testing intensity; unit cost
- **DOI:** [10.2135/cropsci2017.07.0456](https://doi.org/10.2135/cropsci2017.07.0456)

## Candidate strategies

  - `individual_phenotypic_selection` — select individuals directly from phenotypic performance
  - `family_mean_selection` — select using half-sib family means
  - `among_within_family` — combine among-family and within-family selection

## Fixed design carried into model input

  - case-study ryegrass half-sib data
  - common economic assumptions across methods

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
