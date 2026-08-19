# Case Overview — QuLine_Wang2009_single_backcross

- **Publication:** Investigating the efficiency of the single backcrossing breeding strategy through computer simulation
- **Year:** 2009
- **Simulation software:** QuLine
- **Species or population:** self-pollinating crop model
- **Breeding program type:** introgression and line development using a single-backcross design
- **Optimization objective:** Determine when a single-backcross strategy is an efficient alternative for recovering improved elite lines.
- **Decision variable:** introgression cross design and selection schedule
- **Primary metric:** frequency of superior target lines recovered
- **Secondary metrics:** recurrent-parent genome recovery; population size; generation requirement
- **Simulation horizon:** complete introgression and line-development sequence
- **Replication:** simulation runs reported in the article
- **Scenario axes:** cross design; selection intensity; trait genetic architecture
- **DOI:** [10.1007/s00122-008-0929-6](https://doi.org/10.1007/s00122-008-0929-6)

## Candidate strategies

  - `pedigree_crossing_baseline` — advance a conventional cross without the designated single backcross
  - `single_backcross` — make one backcross to the recurrent parent before line advancement
  - `single_backcross_with_markers` — combine the single backcross with marker-assisted selection

## Fixed design carried into model input

  - same donor and recurrent-parent definitions
  - comparable candidate effort across strategies

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
