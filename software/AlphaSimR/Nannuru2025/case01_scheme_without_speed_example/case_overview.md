# AlphaSimR_Nannuru2025.case01_scheme_without_speed_example

- Publication: Evaluating genomic selection and speed breeding for Fusarium head blight resistance in wheat using stochastic simulations
- DOI: 10.1007/s11032-024-01527-z
- Grade: B
- Atomic question: Using the fully simulated EXAMPLE founder dataset, Smith-Hazel selection and no speed-breeding advancement, which of PHENO, GSF8 and GSF2F8 maximizes mean F8 DON genetic gain over the 20-year advancement phase?
- Decision variable: `breeding_scheme_without_speed`
- Candidate/domain: PHENO, GSF8, GSF2F8
- Primary metric: advancement_phase_mean_f8_don_genetic_gain; mean genetic value across the advancement phase and replicates; F8 lines; years 1-20 of the advancement phase
- Horizon: Twenty-year phenotypic burn-in followed by a 20-year breeding-advancement comparison.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Reusable low-level components exist for coalescent founders, correlated traits, GBLUP, cumulative training and Smith-Hazel selection, but the production path has no ontology/value route for this whole-scheme decision, no qualified multi-stage wheat runtime profile for PHENO/GSF8/GSF2F8 with PYT/AYT feedback, and the package lacks the exact EXAMPLE demographic, genome and covariance inputs needed for faithful execution. These are generic compiler/profile/input gaps, not a case-specific route or a new biological architecture.
