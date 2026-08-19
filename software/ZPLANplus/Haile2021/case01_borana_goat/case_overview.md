# Case Overview — ZPLANplus_Haile2021_borana_goat

- **Publication:** Optimizing breeding structures and related management in community-based goat breeding programs in the Borana pastoral system of Ethiopia
- **Year:** 2021
- **Simulation software:** ZPLAN+
- **Species or population:** Borana pastoral goats
- **Breeding program type:** community-based goat breeding program
- **Optimization objective:** Choose breeding structure and management settings that increase genetic gain and economic benefit in a community program.
- **Decision variable:** index trait set, buck-to-doe ratio, survival, and nucleus or base population size
- **Primary metric:** discounted profit
- **Secondary metrics:** annual genetic gain; selection intensity; operating cost
- **Simulation horizon:** ZPLAN+ investment period
- **Replication:** deterministic gene-flow calculation
- **Scenario axes:** index trait set; buck-to-doe ratio; survival; population size
- **DOI:** [10.1016/j.livsci.2021.104819](https://doi.org/10.1016/j.livsci.2021.104819)

## Candidate strategies

  - `current_community_design` — represent the current or reference community breeding structure
  - `optimized_selection_index` — improve the trait index while retaining the reference structure
  - `optimized_structure_management` — jointly change index, population structure, and reproductive management

## Fixed design carried into model input

  - Borana pastoral production context
  - community-based gene-flow structure

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
