# AlphaSimR_Jannink2025.case01_budget_allocation_by_cycle_and_horizon

- Publication: Insight into a two-part plant breeding scheme through Bayesian optimization of budget allocations
- DOI: 10.1002/csc2.21124
- Grade: B
- Atomic question: For each published combination of population-improvement cycling rate and target year, what annual budget allocation across PIC, SPN, PYT and AYT maximizes expected gain in the four VET-bound clones?
- Decision variable: `budget_allocation_vector`
- Candidate/domain: structured domain (see optimization_task.json)
- Primary metric: expected_vet_clone_gain; expected difference in mean genotypic value; four variety candidates advanced from AYT to VET; target years 6 and 12 after initiation of genomic selection, adjudicated separately by scenario
- Horizon: Eight burn-in years followed by genomic selection through target year 12, with required measurements at years 6 and 12.
- Evaluation scenarios: 4

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The generic architecture already represents a coupled budget simplex and a dual-clock, multi-cohort two-part pipeline, so the year-6/year-12 schedule is not an architectural blocker: one run can emit both time points and each horizon can be adjudicated separately. Faithful production execution still requires reusable additions for structured continuous-task ingress, multi-timepoint metric emission, horizon-specific ranking, a Bayesian outer optimizer, and qualified clonal propagation/evaluation, multi-environment G×E, OCS, and cost-accounting capabilities.
