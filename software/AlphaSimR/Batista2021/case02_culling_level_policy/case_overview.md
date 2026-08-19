# AlphaSimR_Batista2021.case02_culling_level_policy

- Publication: Long-term comparison between index selection and optimal independent culling in plant breeding programs with genomic prediction
- DOI: 10.1371/journal.pone.0235554
- Grade: B
- Table 1 study: T1-05 (Code = no) -> split `test`
- Atomic question: With independent culling fixed as the selection method, 0.7 selection accuracy and a second-trait economic weight of 5.0, does a fixed 10 percent stage-one retention or a per-cycle optimized retention count maximize the mean index-trait genetic value of the 50-parent block after 20 recurrent cycles?
- Decision variable: `culling_level_policy`
- Candidate/domain: equal_intensity, optimized_levels
- Primary metric: parent_block_index_trait_genetic_mean; mean true genetic value of the index trait; the 50-parent block; after the scored-cycle-20 parent update
- Horizon: 20 candidate-invariant burn-in cycles followed by 20 scored recurrent cycles.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Two-stage culling composes over existing staged selection, but a per-cycle optimization of the stage-one retention count is not an available generic capability.
