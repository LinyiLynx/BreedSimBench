# AlphaSimR_Werner2023.case01_parent_selection_criterion

- Publication: Genomic selection strategies for clonally propagated crops
- DOI: 10.1007/s00122-023-04300-6
- Grade: B
- Table 1 study: T1-29 (Code = no) -> split `test`
- Atomic question: In the fixed two-part clonal program at mean dominance degree 0.3, does ranking parents on genomic estimated breeding values or on genomic predicted cross performance maximize the mean total genetic value of clonal stage 1 after 20 future years?
- Decision variable: `parent_selection_criterion`
- Candidate/domain: gebv, gpcp
- Primary metric: clonal_stage_1_mean_total_genetic_value; arithmetic mean true total genetic value (additive plus dominance); the clonal stage 1 cohort; after clonal stage 1 is formed in scored year 20
- Horizon: 20-year conventional phenotypic burn-in followed by 20 scored years.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Clonal advance maps onto an existing exact genotype-copy kernel routine, but there is no clonal-propagation capability package, no cross-performance prediction, and no inbreeding-depression prediction model.
