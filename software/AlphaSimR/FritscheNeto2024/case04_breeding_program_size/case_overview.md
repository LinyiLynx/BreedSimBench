# AlphaSimR_FritscheNeto2024.case04_breeding_program_size

- Publication: Improving hybrid rice breeding programs via stochastic simulations: number of parents, number of hybrids, tester update, and genomic prediction of hybrid performance
- DOI: 10.1007/s00122-023-04508-6
- Grade: B
- Atomic question: For the fixed additive genomic reciprocal-recurrent-selection strategy, which published breeding-program size bundle maximizes mean true total genetic value of all candidate-specific HO hybrids at cycle 20?
- Decision variable: `breeding_program_size_bundle`
- Candidate/domain: I, II, III
- Primary metric: all_ho_hybrid_true_total_genetic_value; mean true total genetic value; all candidate-specific HO hybrids: 384 for size I, 768 for size II or 1,152 for size III; end of post-branch cycle 20
- Horizon: Three shared traditional RRS burn-in cycles followed by 20 additive genomic recurrent-selection cycles of equal duration.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The generic operations needed for genomic hybrid selection exist, but production lacks a first-class resource-bundle decision that jointly and invariantly scales both heterotic pools, the full cross set, evaluated hybrids and retained parents across cycles.
