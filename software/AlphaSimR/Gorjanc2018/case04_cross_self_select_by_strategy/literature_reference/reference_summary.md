# Reviewer reference - AlphaSimR_Gorjanc2018.case04_cross_self_select_by_strategy

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Optimal cross selection for long-term genetic gain in two-part programs with rapid recurrent genomic selection
- DOI: 10.1007/s00122-018-3125-3
- Atomic decision: `population_improvement_seed_protocol`
- Primary endpoint: year20_dh_genetic_mean; mean across replicates; doubled-haploid lines in product development; year 20

## Literature answer

- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: Cross-Self-Select is the common winner in all three selection-strategy scenarios.

## Statistical and scientific caveats

- The reported percentages are approximate and are not stored as endpoint means.

## Current capability grade

- Grade C: All three evaluation scenarios require exact doubled-haploid product-development lines, and the OCS scenario additionally requires unsupported optimal contribution and mate allocation.

## Scenario-specific adjudication

### `ocs` - optimal cross selection

- Supported winner set: Cross-Self-Select
- Ranking groups: Cross-Self-Select > Cross-Select
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: Cross-Self-Select wins under OCS.
- Fixed conditions:
  - Use the published optimal cross-selection protocol and equalized cost/time allocation.
- Caveats:
  - The approximately 10% advantage is an author-reported approximation, not an endpoint mean.

### `ts_large` - truncation selection with the large parent set

- Supported winner set: Cross-Self-Select
- Ranking groups: Cross-Self-Select > Cross-Select
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: Cross-Self-Select wins with the large-parent truncation strategy.
- Fixed conditions:
  - Use truncation selection with the source-defined larger parent set and equalized cost/time allocation.
- Caveats:
  - The approximately 10% advantage is an author-reported approximation, not an endpoint mean.

### `ts_small` - truncation selection with the small parent set

- Supported winner set: Cross-Self-Select
- Ranking groups: Cross-Self-Select > Cross-Select
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: Cross-Self-Select wins with the small-parent truncation strategy.
- Fixed conditions:
  - Use truncation selection with the source-defined smaller parent set and equalized cost/time allocation.
- Caveats:
  - The approximately 25% advantage is an author-reported approximation, not an endpoint mean.
