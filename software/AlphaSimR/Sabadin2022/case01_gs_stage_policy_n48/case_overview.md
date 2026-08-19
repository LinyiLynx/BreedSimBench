# AlphaSimR_Sabadin2022.case01_gs_stage_policy_n48

- Publication: Long-term genetic gain and genetic diversity in simulated rice breeding schemes using genomic selection
- DOI: 10.3389/fpls.2022.935885
- Grade: B
- Atomic question: With 48 recycled parents and no extra F2 sib recross, which published GS-stage policy maximizes ten-year response to selection?
- Decision variable: `gs_stage_policy`
- Candidate/domain: Trad, GSF2, GSF2SF4, GSF4
- Primary metric: ten_year_response_to_selection; mean response across replicates; recycled parental group; common ten-year breeding horizon
- Horizon: Five traditional burn-in cycles totaling 20 years, followed by source-defined recurrent cycles sufficient to evaluate a common ten-year horizon; long-term diagnostics continue for 20 cycles.
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The biological state is representable, but the winning GSF2SF4 program requires exact within-family F2 GEBV selection. The capability matrix currently has no AlphaSimPy runtime package for sel.within_family, although the kernel records one-generation parent identities and can support a reusable exact handler; this is therefore B rather than C.
