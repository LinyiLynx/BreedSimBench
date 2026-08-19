# Reviewer reference - AlphaSimR_Jannink2025.case01_budget_allocation_by_cycle_and_horizon

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Insight into a two-part plant breeding scheme through Bayesian optimization of budget allocations
- DOI: 10.1002/csc2.21124
- Atomic decision: `budget_allocation_vector`
- Primary endpoint: expected_vet_clone_gain; expected difference in mean genotypic value; four variety candidates advanced from AYT to VET; target years 6 and 12 after initiation of genomic selection, adjudicated separately by scenario

## Literature answer

- Answer status: CONDITIONAL_SCENARIO_RESULTS
- Interpretation: All four scenario-specific optima are exact Table 2 results; the interaction between cycling rate and target year precludes one universal allocation.

## Statistical and scientific caveats

- The objective surface is broad and the exact optimum is conditional on the publication's cost model and program scale.

## Current capability grade

- Grade B: The generic architecture already represents a coupled budget simplex and a dual-clock, multi-cohort two-part pipeline, so the year-6/year-12 schedule is not an architectural blocker: one run can emit both time points and each horizon can be adjudicated separately. Faithful production execution still requires reusable additions for structured continuous-task ingress, multi-timepoint metric emission, horizon-specific ranking, a Bayesian outer optimizer, and qualified clonal propagation/evaluation, multi-environment G×E, OCS, and cost-accounting capabilities.

## Scenario-specific adjudication

### `one_cycle_year6` - one PIC cycle per year; target year 6

- Supported optimum: `{"PIC": 0.324, "SPN": 0.416, "PYT": 0.236, "AYT": 0.024}`
- Answer status: REPORTED_EXACT
- Interpretation: PIC 0.324, SPN 0.416, PYT 0.236 and AYT 0.024; predicted gain 25.5 with SE 0.9.
- Fixed conditions:
  - Run one population-improvement cycle per year.
  - Optimize and adjudicate gain at target year 6.
- Caveats:
  - The near-optimal surface is broad, so exact component equality should not be the only acceptable scientific scoring rule.

### `one_cycle_year12` - one PIC cycle per year; target year 12

- Supported optimum: `{"PIC": 0.372, "SPN": 0.401, "PYT": 0.202, "AYT": 0.025}`
- Answer status: REPORTED_EXACT
- Interpretation: PIC 0.372, SPN 0.401, PYT 0.202 and AYT 0.025; predicted gain 48.2 with SE 1.0.
- Fixed conditions:
  - Run one population-improvement cycle per year.
  - Optimize and adjudicate gain at target year 12.
- Caveats:
  - The near-optimal surface is broad, so exact component equality should not be the only acceptable scientific scoring rule.

### `two_cycles_year6` - two PIC cycles per year; target year 6

- Supported optimum: `{"PIC": 0.386, "SPN": 0.423, "PYT": 0.139, "AYT": 0.052}`
- Answer status: REPORTED_EXACT
- Interpretation: PIC 0.386, SPN 0.423, PYT 0.139 and AYT 0.052; predicted gain 32.3 with SE 1.6.
- Fixed conditions:
  - Run two population-improvement cycles per year.
  - Optimize and adjudicate gain at target year 6.
- Caveats:
  - The near-optimal surface is broad, so exact component equality should not be the only acceptable scientific scoring rule.

### `two_cycles_year12` - two PIC cycles per year; target year 12

- Supported optimum: `{"PIC": 0.252, "SPN": 0.342, "PYT": 0.384, "AYT": 0.022}`
- Answer status: REPORTED_EXACT
- Interpretation: PIC 0.252, SPN 0.342, PYT 0.384 and AYT 0.022; predicted gain 53.9 with SE 1.5.
- Fixed conditions:
  - Run two population-improvement cycles per year.
  - Optimize and adjudicate gain at target year 12.
- Caveats:
  - The near-optimal surface is broad, so exact component equality should not be the only acceptable scientific scoring rule.
