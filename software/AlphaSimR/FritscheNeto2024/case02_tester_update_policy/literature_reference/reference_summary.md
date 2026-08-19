# Reviewer reference - AlphaSimR_FritscheNeto2024.case02_tester_update_policy

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Improving hybrid rice breeding programs via stochastic simulations: number of parents, number of hybrids, tester update, and genomic prediction of hybrid performance
- DOI: 10.1007/s00122-023-04508-6
- Atomic decision: `tester_update_policy`
- Primary endpoint: all_ho_hybrid_true_total_genetic_value; mean true total genetic value; all 1,152 HO hybrids in the size-III program; end of post-branch cycle 20

## Literature answer

- Supported winner set: update_each_cycle
- Ranking groups: update_each_cycle > fixed_original_three
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: Updating the three testers each cycle is the source-supported winner over retaining the original testers in the fixed traditional size-III program.

## Statistical and scientific caveats

- The approximately 42 percent statement is a relative comparison from the source text, not an exact transcription of both terminal candidate means.
- Figure 4 is a result figure and is deliberately excluded from model input.

## Current capability grade

- Grade B: The individual crossing and selection operations are generic, but the production architecture does not yet expose a first-class tester cohort whose replacement policy can be switched and audited across recurrent hybrid-rice cycles.
