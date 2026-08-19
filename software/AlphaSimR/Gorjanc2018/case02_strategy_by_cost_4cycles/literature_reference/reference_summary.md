# Reviewer reference - AlphaSimR_Gorjanc2018.case02_strategy_by_cost_4cycles

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Optimal cross selection for long-term genetic gain in two-part programs with rapid recurrent genomic selection
- DOI: 10.1007/s00122-018-3125-3
- Atomic decision: `population_improvement_selection_strategy`
- Primary endpoint: year20_dh_genetic_mean; mean across replicates; doubled-haploid lines in product development; year 20

## Literature answer

- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: The strategy answer depends on cost regime: OCS alone under constrained cost and an OCS/TS+ top set under unconstrained cost.

## Statistical and scientific caveats

- Do not use secondary efficiency to overwrite the unconstrained primary-metric tie.

## Current capability grade

- Grade C: All strategies are scored on unsupported doubled-haploid lines, and the OCS candidate additionally requires an unsupported joint contribution and mating-plan optimizer.

## Scenario-specific adjudication

### `constrained_4cycles` - four cycles under constrained annual genotyping cost

- Supported winner set: TwoPartOCS
- Ranking groups: TwoPartOCS > TwoPartTSplus > TwoPartTS
- Answer status: REPORTED_EXACT
- Interpretation: TwoPartOCS is the strict winner with mean 15.5; it is approximately 78% above TS and 15% above TS+.
- Fixed conditions:
  - Use 16 crosses and 160 candidates per cycle.
  - Use 8 parents for TS, 32 for TS+, and the gain-maximizing 40-degree OCS protocol.
- Caveats:
  - The two truncation endpoint means are not transcribed.

### `unconstrained_4cycles` - four cycles under unconstrained genotyping cost

- Supported winner set: TwoPartTSplus, TwoPartOCS
- Ranking groups: TwoPartTSplus = TwoPartOCS > TwoPartTS
- Answer status: REPORTED_TIE_AT_PUBLISHED_PRECISION
- Interpretation: TwoPartTS+ and TwoPartOCS form the top set at the reported mean of 18.2.
- Fixed conditions:
  - Use 64 crosses and 640 candidates per cycle.
  - Use 32 parents for TS, 128 for TS+, and the gain-maximizing 25-degree OCS protocol.
- Caveats:
  - OCS wins the secondary efficiency metric, but that does not break the primary raw-gain tie.
  - No formal equivalence test was reported.
