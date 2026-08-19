# AlphaSimR_Werner2023.case02_breeding_program_structure

- Publication: Genomic selection strategies for clonally propagated crops
- DOI: 10.1007/s00122-023-04300-6
- Grade: B
- Table 1 study: T1-29 (Code = no) -> split `test`
- Atomic question: With predicted cross performance fixed as the parent selection criterion and mean dominance degree 0.9, which program structure maximizes the mean total genetic value of clonal stage 1 after 20 future years: conventional with genomic selection, two-part with one crossing cycle per year, or two-part with three?
- Decision variable: `breeding_program_structure`
- Candidate/domain: conventional_gs, two_part_1_cycle, two_part_3_cycle
- Primary metric: clonal_stage_1_mean_total_genetic_value; arithmetic mean true total genetic value (additive plus dominance); the clonal stage 1 cohort; after clonal stage 1 is formed in scored year 20
- Horizon: 20-year conventional phenotypic burn-in followed by 20 scored years.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The two-part split itself is representable, but clonal propagation, cross-performance prediction and the inbreeding-depression prediction model have no capability packages.
