# Reviewer reference - AlphaSimR_Nannuru2025.case01_scheme_without_speed_example

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Evaluating genomic selection and speed breeding for Fusarium head blight resistance in wheat using stochastic simulations
- DOI: 10.1007/s11032-024-01527-z
- Atomic decision: `breeding_scheme_without_speed`
- Primary endpoint: advancement_phase_mean_f8_don_genetic_gain; mean genetic value across the advancement phase and replicates; F8 lines; years 1-20 of the advancement phase

## Literature answer

- Supported winner set: GSF2F8
- Ranking groups: GSF2F8 > GSF8 > PHENO
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: GSF2F8 is the supported EXAMPLE/index winner among the three non-speed programs.

## Statistical and scientific caveats

- The source does not tabulate direct GSF2F8-versus-GSF8 or GSF2F8-versus-PHENO endpoint contrasts; no synthetic confidence interval is invented.

## Current capability grade

- Grade B: Reusable low-level components exist for coalescent founders, correlated traits, GBLUP, cumulative training and Smith-Hazel selection, but the production path has no ontology/value route for this whole-scheme decision, no qualified multi-stage wheat runtime profile for PHENO/GSF8/GSF2F8 with PYT/AYT feedback, and the package lacks the exact EXAMPLE demographic, genome and covariance inputs needed for faithful execution. These are generic compiler/profile/input gaps, not a case-specific route or a new biological architecture.
