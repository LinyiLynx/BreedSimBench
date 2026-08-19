# AlphaSimR_Seck2024.case01_parent_recycling_interval

- Publication: Stochastic simulation to optimize rice breeding at IRRI
- DOI: 10.3389/fpls.2024.1488814
- Grade: C
- Atomic question: Over the first 15 future breeding years, which parent-recycling interval—5 years, 3 years, or 2 years with within-cohort prediction—maximizes gain per year at each preregistered GEI variance level?
- Decision variable: `parent_recycling_interval`
- Candidate/domain: 5_year, 3_year, 2_year_WP
- Primary metric: genetic_gain_per_year; mean slope over the first 15 future breeding years; recycled rice breeding parents; medium-term years 1 through 15
- Horizon: 30 future breeding years, with the primary comparison calculated over the first 15 years.
- Evaluation scenarios: 3

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution requires genotype-specific multi-environment performance, overlapping annual cohorts, rapid-generation advancement and a rolling within-cohort genomic predictor. The current architecture cannot represent this combined GxE and cohort state.
