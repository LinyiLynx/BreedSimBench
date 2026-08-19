# Case Overview — ZPLANplus_Taubert2011_holstein_gs

- **Publication:** Comparing conventional and genomic breeding programs with ZPLAN+
- **Year:** 2011
- **Simulation software:** ZPLAN+
- **Species or population:** Holstein dairy cattle
- **Breeding program type:** conventional progeny-testing or genomic-selection dairy breeding
- **Optimization objective:** Choose a transition from conventional progeny testing to genomic selection based on genetic and economic performance.
- **Decision variable:** breeding-program architecture and use of genomic preselection
- **Primary metric:** discounted profit
- **Secondary metrics:** annual genetic gain; generation interval; program cost
- **Simulation horizon:** ZPLAN+ investment period
- **Replication:** deterministic gene-flow calculation
- **Scenario axes:** program architecture; genomic accuracy; testing capacity
- **Primary source:** [https://journal.interbull.org/index.php/ib/article/view/1703](https://journal.interbull.org/index.php/ib/article/view/1703)

## Candidate strategies

  - `conventional_progeny_test` — retain the conventional progeny-testing pathway
  - `strict_genomic_program` — replace progeny testing with early genomic selection
  - `mixed_genomic_program` — combine genomic preselection with a reduced progeny-test pathway

## Fixed design carried into model input

  - common economic objective
  - consistent gene-flow discounting

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
