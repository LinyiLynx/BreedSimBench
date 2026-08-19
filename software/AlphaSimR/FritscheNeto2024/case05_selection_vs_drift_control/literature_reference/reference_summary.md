# Reviewer reference - AlphaSimR_FritscheNeto2024.case05_selection_vs_drift_control

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Improving hybrid rice breeding programs via stochastic simulations: number of parents, number of hybrids, tester update, and genomic prediction of hybrid performance
- DOI: 10.1007/s00122-023-04508-6
- Atomic decision: `hybrid_parent_choice_rule`
- Primary endpoint: all_ho_hybrid_true_total_genetic_value; mean true total genetic value; all 1,152 HO hybrids in the size-III program; end of post-branch cycle 20

## Literature answer

- Supported winner set: phenotypic_top_P
- Ranking groups: phenotypic_top_P > random_P
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: Selecting the phenotypically top parents is the source-supported winner over random parent choice in the fixed traditional size-III program.

## Statistical and scientific caveats

- Figure 4 is a result figure and is deliberately excluded from model input.
- Exact candidate-specific terminal means were not transcribed.

## Current capability grade

- Grade B: Random and top-ranked parent sampling are generic primitives, but production does not yet package the paper's sex-pool-specific traditional hybrid-rice cycle with a one-axis auditable parent-choice switch and matched tester feedback.
