# Reviewer reference - AlphaSimR_Nannuru2025.case02_scheme_without_speed_masbasis

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Evaluating genomic selection and speed breeding for Fusarium head blight resistance in wheat using stochastic simulations
- DOI: 10.1007/s11032-024-01527-z
- Atomic decision: `breeding_scheme_without_speed`
- Primary endpoint: advancement_phase_mean_f8_don_genetic_gain; mean genetic value across the advancement phase and replicates; F8 lines; years 1-20 of the advancement phase

## Literature answer

- Supported winner set: GSF2F8
- Ranking groups: GSF2F8 > GSF8 > PHENO
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: GSF2F8 is the supported MASBASIS/index winner among the non-speed programs.

## Statistical and scientific caveats

- Direct candidate endpoint means and direct pairwise confidence intervals are unavailable.

## Current capability grade

- Grade B: This is a source-input gap, not architectural impossibility. The current architecture can represent a real founder haplotype panel, its marker/QTL map and every breeding mechanism in the case, but the original NMBU MASBASIS 25K genotypes and raw GWAS-informed locus mapping are absent. A reusable verified import/source package is required; a synthetic replacement would not reproduce the paper-specific state.
