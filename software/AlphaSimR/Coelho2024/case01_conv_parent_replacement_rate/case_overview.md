# AlphaSimR_Coelho2024.case01_conv_parent_replacement_rate

- Publication: Use of simulation to optimize a sweet corn breeding program: implementing genomic selection and doubled haploid technology
- DOI: 10.1093/g3journal/jkae128
- Grade: A
- Existing benchmark mapping: `case_001`
- Atomic question: Which parental substitution rate maximizes the mean additive breeding value of all 50 post-update public parents immediately after the scored-year-20 update in the conventional annual sweet-corn program?
- Decision variable: `parental_substitution_rate`
- Candidate/domain: 0.25, 0.50, 0.75, 1.00
- Primary metric: parent_pool_mean_after_20_years; mean additive breeding value; all 50 post-update public parents in the crossing block; immediately after the scored-year-20 public-parent update
- Horizon: 15-year shared pipeline fill/burn-in followed by 20 scored annual public-parent updates.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

This is the existing real8 case_001 production benchmark: one numeric decision axis is causally connected to exact integer public-parent replacement, all candidates branch from a shared checkpoint, and the registered terminal parent-pool metric is already produced and gated.
