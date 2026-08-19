# AlphaSimR_Nannuru2025.case02_scheme_without_speed_masbasis

- Publication: Evaluating genomic selection and speed breeding for Fusarium head blight resistance in wheat using stochastic simulations
- DOI: 10.1007/s11032-024-01527-z
- Grade: B
- Atomic question: Using the real-panel-based MASBASIS founder dataset, Smith-Hazel selection and no speed-breeding advancement, which of PHENO, GSF8 and GSF2F8 maximizes mean F8 DON genetic gain over the 20-year advancement phase?
- Decision variable: `breeding_scheme_without_speed`
- Candidate/domain: PHENO, GSF8, GSF2F8
- Primary metric: advancement_phase_mean_f8_don_genetic_gain; mean genetic value across the advancement phase and replicates; F8 lines; years 1-20 of the advancement phase
- Horizon: Twenty-year phenotypic burn-in followed by a 20-year breeding-advancement comparison.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

This is a source-input gap, not architectural impossibility. The current architecture can represent a real founder haplotype panel, its marker/QTL map and every breeding mechanism in the case, but the original NMBU MASBASIS 25K genotypes and raw GWAS-informed locus mapping are absent. A reusable verified import/source package is required; a synthetic replacement would not reproduce the paper-specific state.
