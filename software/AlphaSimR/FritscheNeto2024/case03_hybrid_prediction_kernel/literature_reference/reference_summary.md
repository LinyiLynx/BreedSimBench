# Reviewer reference - AlphaSimR_FritscheNeto2024.case03_hybrid_prediction_kernel

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Improving hybrid rice breeding programs via stochastic simulations: number of parents, number of hybrids, tester update, and genomic prediction of hybrid performance
- DOI: 10.1007/s00122-023-04508-6
- Atomic decision: `hybrid_prediction_kernel`
- Primary endpoint: all_ho_hybrid_true_total_genetic_value; mean true total genetic value; all 1,152 HO hybrids in the size-III program; end of post-branch cycle 20

## Literature answer

- Supported winner set: additive, additive_plus_dominance
- Ranking groups: additive = additive_plus_dominance
- Answer status: STATISTICALLY_NON_SEPARATED
- Interpretation: The source does not statistically separate the additive-only and additive-plus-dominance kernels at the registered terminal endpoint; both constitute the supported tie set.

## Statistical and scientific caveats

- A non-significant difference is registered as an explicit tie rather than selecting the larger plotted point estimate.
- Figure 4 is a result figure and is deliberately excluded from model input.
- Exact candidate-specific terminal means were not transcribed.

## Current capability grade

- Grade B: Additive and dominance marker kernels are individually representable, but the production compiler does not yet provide the complete hybrid-rice genomic single-cross prediction route with an auditable one-axis kernel switch and source-equivalent recurrent retraining.
