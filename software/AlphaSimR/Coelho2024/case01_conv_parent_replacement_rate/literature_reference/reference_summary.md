# Reviewer reference - AlphaSimR_Coelho2024.case01_conv_parent_replacement_rate

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Use of simulation to optimize a sweet corn breeding program: implementing genomic selection and doubled haploid technology
- DOI: 10.1093/g3journal/jkae128
- Atomic decision: `parental_substitution_rate`
- Primary endpoint: parent_pool_mean_after_20_years; mean additive breeding value; all 50 post-update public parents in the crossing block; immediately after the scored-year-20 public-parent update

## Literature answer

- Supported winner set: 0.75
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: The registered oracle is parental substitution rate 0.75, implemented as 37 new and 13 retained public parents.

## Statistical and scientific caveats

- The published source supports the winner, while the local real8 benchmark defines the exact production endpoint and 20-paired-replicate protocol.
- No publication point means are asserted for this registered production endpoint.

## Current capability grade

- Grade A: This is the existing real8 case_001 production benchmark: one numeric decision axis is causally connected to exact integer public-parent replacement, all candidates branch from a shared checkpoint, and the registered terminal parent-pool metric is already produced and gated.
