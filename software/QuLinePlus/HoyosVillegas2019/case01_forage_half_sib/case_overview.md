# Case Overview — QuLinePlus_HoyosVillegas2019_forage_half_sib

- **Publication:** QuLinePlus: extending plant breeding strategy and genetic model simulation to cross-pollinated populations—case studies in forage breeding
- **Year:** 2019
- **Simulation software:** QuLinePlus
- **Species or population:** cross-pollinated forage crop model
- **Breeding program type:** half-sib family recurrent selection
- **Optimization objective:** Choose a half-sib selection strategy and parent number that maximize long-term response under varying genetic architecture.
- **Decision variable:** among-family versus within-family selection allocation and number of selected parents
- **Primary metric:** cumulative response after recurrent selection
- **Secondary metrics:** genetic variance; inbreeding; response per cycle
- **Simulation horizon:** 50 recurrent-selection cycles
- **Replication:** 100 simulation replicates
- **Scenario axes:** selection strategy; heritability; number of parents; genetic model
- **DOI:** [10.1038/s41437-018-0156-0](https://doi.org/10.1038/s41437-018-0156-0)

## Candidate strategies

  - `among_half_sib` — select parents primarily from half-sib family means
  - `among_within_half_sib` — combine family-mean selection with within-family individual selection

## Fixed design carried into model input

  - cross-pollinated half-sib topology
  - three heritability and three parent-number levels

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
