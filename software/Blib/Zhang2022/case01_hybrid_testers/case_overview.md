# Case Overview — Blib_Zhang2022_hybrid_testers

- **Publication:** Blib is a multi-module simulation platform for genetics studies and intelligent breeding
- **Year:** 2022
- **Simulation software:** Blib / ISB-B4H
- **Species or population:** hybrid crop model such as maize
- **Breeding program type:** two-heterotic-group hybrid breeding with tester choice
- **Optimization objective:** Choose testers that maximize the efficiency of selecting new inbred lines for hybrid performance.
- **Decision variable:** tester identity or tester construction rule
- **Primary metric:** hybrid breeding efficiency
- **Secondary metrics:** combining-ability response; selected-line genetic value; tester discrimination
- **Simulation horizon:** hybrid breeding cycles in Blib case study IV
- **Replication:** simulation runs reported for the application module
- **Scenario axes:** tester type; genetic model; heterotic group
- **DOI:** [10.1038/s42003-022-04151-9](https://doi.org/10.1038/s42003-022-04151-9)

## Candidate strategies

  - `elite_single_line_tester` — use an elite inbred from the opposite heterotic group as tester
  - `broad_base_tester` — use a broader genetic tester representing the opposite pool
  - `contrasting_tester` — choose a tester with contrasting allele composition

## Fixed design carried into model input

  - two heterotic groups with 50 inbred parents each
  - ISB-B4H hybrid-development topology

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
