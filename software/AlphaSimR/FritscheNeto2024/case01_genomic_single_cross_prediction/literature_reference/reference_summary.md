# Reviewer reference - AlphaSimR_FritscheNeto2024.case01_genomic_single_cross_prediction

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Improving hybrid rice breeding programs via stochastic simulations: number of parents, number of hybrids, tester update, and genomic prediction of hybrid performance
- DOI: 10.1007/s00122-023-04508-6
- Atomic decision: `hybrid_selection_scheme`
- Primary endpoint: all_ho_hybrid_true_total_genetic_value; mean true total genetic value; all 1,152 HO hybrids in the size-III program; end of post-branch cycle 20

## Literature answer

- Supported winner set: GS_A_RRS
- Ranking groups: GS_A_RRS > TRAD_RRS
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: GS_A_RRS is the source-supported winner over TRAD_RRS for mean true total genetic value of all HO hybrids at cycle 20 in the fixed size-III program.

## Statistical and scientific caveats

- Figure 4 is a result figure and is deliberately excluded from model input.
- No candidate-specific terminal numeric mean was transcribed, so only the source-supported qualitative ordering is registered.

## Current capability grade

- Grade B: The generic engine supports diploid founders, additive and dominance effects, recurrent crossing, phenotypic selection and genomic prediction, but the complete sex-pool-specific CMS/restorer hybrid-rice route and its all-cross genomic hybrid prediction loop are not yet exposed as one production capability.
