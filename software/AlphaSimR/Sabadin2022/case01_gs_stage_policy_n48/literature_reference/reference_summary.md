# Reviewer reference - AlphaSimR_Sabadin2022.case01_gs_stage_policy_n48

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Long-term genetic gain and genetic diversity in simulated rice breeding schemes using genomic selection
- DOI: 10.3389/fpls.2022.935885
- Atomic decision: `gs_stage_policy`
- Primary endpoint: ten_year_response_to_selection; mean response across replicates; recycled parental group; common ten-year breeding horizon

## Literature answer

- Supported winner set: GSF2SF4
- Ranking groups: GSF2SF4 > GSF2 > GSF4 > Trad
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: GSF2SF4 is the supported 48-parent stage-policy winner.

## Statistical and scientific caveats

- Candidate means are digitized from Figure 3 and are approximate.
- The source contains a one-year-versus-six-month GSF2 cycle-time conflict that must be resolved before exact rerun.

## Current capability grade

- Grade B: The biological state is representable, but the winning GSF2SF4 program requires exact within-family F2 GEBV selection. The capability matrix currently has no AlphaSimPy runtime package for sel.within_family, although the kernel records one-generation parent identities and can support a reusable exact handler; this is therefore B rather than C.
