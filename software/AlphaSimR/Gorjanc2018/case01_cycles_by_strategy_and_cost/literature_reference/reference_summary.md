# Reviewer reference - AlphaSimR_Gorjanc2018.case01_cycles_by_strategy_and_cost

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Optimal cross selection for long-term genetic gain in two-part programs with rapid recurrent genomic selection
- DOI: 10.1007/s00122-018-3125-3
- Atomic decision: `cycle_frequency_configuration`
- Primary endpoint: year20_dh_genetic_mean; mean across replicates; doubled-haploid lines in product development; year 20 of the future breeding phase

## Literature answer

- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: The optimum cycle count depends on selection strategy and cost regime: two for TS, three for constrained TS+, and six for OCS or unconstrained TS+.

## Statistical and scientific caveats

- There is no valid cross-scenario global winner because each evaluation scenario asks for its own cycle-count optimum.

## Current capability grade

- Grade C: Every scenario is scored on doubled-haploid product-development lines, which AlphaSimPy cannot produce. The OCS scenarios additionally require AlphaMate-style joint contribution and cross-allocation optimization, another optimization state absent from the current architecture.

## Scenario-specific adjudication

### `ts_constrained` - TwoPartTS under constrained annual genotyping cost

- Supported winner set: 2
- Answer status: REPORTED_EXACT
- Interpretation: Two cycles per year is optimal; the reported mean rises from 11.5 at one cycle to 12.8 at two and declines thereafter.
- Fixed conditions:
  - Use truncation selection with the minimum feasible number of parents from Table 1.
  - Scale crosses and candidates per cycle according to Table 1 to keep annual genotyping near 640 candidates.
- Caveats:
  - Exact means for cycles 3-6 are not reported in text.

### `tsplus_constrained` - TwoPartTS+ under constrained annual genotyping cost

- Supported winner set: 3
- Answer status: REPORTED_EXACT
- Interpretation: Three cycles per year is optimal, with a reported year-20 mean of 14.1.
- Fixed conditions:
  - Use truncation selection with the maximum feasible number of parents from Table 1.
  - Scale crosses and candidates per cycle according to Table 1 to keep annual genotyping near 640 candidates.
- Caveats:
  - Exact means for the other five cycle levels are unavailable.

### `ocs_constrained` - TwoPartOCS under constrained annual genotyping cost

- Supported winner set: 6
- Answer status: REPORTED_EXACT
- Interpretation: Six cycles per year is optimal, with a reported year-20 mean of 16.1.
- Fixed conditions:
  - Use joint optimal cross selection and apply the OCS penalty policy declared by each cycle-frequency configuration.
  - Scale crosses and candidates per cycle according to Table 1 to keep annual genotyping near 640 candidates.
- Caveats:
  - Penalty optimization is a fixed nested source policy, not a second exposed decision variable.

### `ts_unconstrained` - TwoPartTS under unconstrained genotyping cost

- Supported winner set: 2
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: Two cycles per year is optimal; gain decreases gradually with further cycles.
- Fixed conditions:
  - Use truncation selection of 32 parents.
  - Use 64 crosses and 640 candidates in every cycle, allowing annual investment to increase with cycle count.
- Caveats:
  - The exact winner mean and all candidate endpoint values are unavailable without digitizing Figure 2.

### `tsplus_unconstrained` - TwoPartTS+ under unconstrained genotyping cost

- Supported winner set: 6
- Answer status: REPORTED_EXACT
- Interpretation: Six cycles per year is optimal, with a reported year-20 mean of 19.6.
- Fixed conditions:
  - Use truncation selection of 128 parents.
  - Use 64 crosses and 640 candidates in every cycle.
- Caveats:
  - Exact means at three and five cycles are unavailable.

### `ocs_unconstrained` - TwoPartOCS under unconstrained genotyping cost

- Supported winner set: 6
- Answer status: REPORTED_EXACT
- Interpretation: Six cycles per year is optimal, with a reported year-20 mean of 19.6.
- Fixed conditions:
  - Use joint optimal cross selection and apply the OCS penalty policy declared by each cycle-frequency configuration.
  - Use 64 crosses and 640 candidates in every cycle.
- Caveats:
  - Exact means at three and five cycles are unavailable.
