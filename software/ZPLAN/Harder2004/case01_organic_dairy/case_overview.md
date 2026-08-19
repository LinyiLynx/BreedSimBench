# Case Overview — ZPLAN_Harder2004_organic_dairy

- **Publication:** Investigations on breeding plans for organic dairy cattle
- **Year:** 2004
- **Simulation software:** ZPLAN
- **Species or population:** dairy cattle
- **Breeding program type:** organic dairy breeding plan with deterministic gene flow and economics
- **Optimization objective:** Choose an organic dairy breeding-plan structure that delivers acceptable genetic and economic response.
- **Decision variable:** population size, selection pathway, and recording plan
- **Primary metric:** discounted profit from the breeding plan
- **Secondary metrics:** annual genetic gain; cost; generation interval
- **Simulation horizon:** deterministic investment period defined in ZPLAN
- **Replication:** deterministic gene-flow calculation
- **Scenario axes:** population size; breeding-plan topology; recording intensity
- **DOI:** [10.5194/aab-47-129-2004](https://doi.org/10.5194/aab-47-129-2004)

## Candidate strategies

  - `conventional_reference_plan` — use the conventional dairy plan as a reference
  - `organic_dedicated_plan` — operate a dedicated breeding plan for organic herds
  - `organic_cooperative_plan` — pool organic recording and selection across participating herds

## Fixed design carried into model input

  - organic dairy production objective
  - consistent discounting and gene-flow assumptions

## Curation status

- The breeding design is transcribed into a model-facing, answer-withheld task.
- The primary publication was verified at DOI or publisher-record level on 2026-07-27.
- Source files are link-only. A local PDF is deliberately not vendored.
- Numerical result extraction is not claimed in V2. Reviewer-side result rows are marked `NOT_AVAILABLE`; this prevents invented values and makes later evidence extraction explicit.
