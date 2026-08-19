# AlphaSimR_Batista2021.case01_selection_method

- Publication: Long-term comparison between index selection and optimal independent culling in plant breeding programs with genomic prediction
- DOI: 10.1371/journal.pone.0235554
- Grade: B
- Table 1 study: T1-05 (Code = no) -> split `test`
- Atomic question: Under 0.99 selection accuracy and equal economic weights, which selection method maximizes the mean index-trait genetic value of the 50-parent block after 20 recurrent cycles: a single-stage economic index or two-stage independent culling at its optimized culling level?
- Decision variable: `selection_method`
- Candidate/domain: index, independent_culling_optimal
- Primary metric: parent_block_index_trait_genetic_mean; mean true genetic value of the index trait; the 50-parent block; after the scored-cycle-20 parent update
- Horizon: 20 candidate-invariant burn-in cycles followed by 20 scored recurrent cycles.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Index ranking is already available as a generic capability, but two-stage independent culling with a per-cycle re-optimized stage-one retention count has no reusable capability package.
