# Reviewer reference - AlphaSimR_FritscheNeto2024.case04_breeding_program_size

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Improving hybrid rice breeding programs via stochastic simulations: number of parents, number of hybrids, tester update, and genomic prediction of hybrid performance
- DOI: 10.1007/s00122-023-04508-6
- Atomic decision: `breeding_program_size_bundle`
- Primary endpoint: all_ho_hybrid_true_total_genetic_value; mean true total genetic value; all candidate-specific HO hybrids: 384 for size I, 768 for size II or 1,152 for size III; end of post-branch cycle 20

## Literature answer

- Supported winner set: III
- Ranking groups: III > II > I
- Answer status: QUALITATIVE_CONCLUSION
- Interpretation: Published program-size bundle III is the source-supported winner for mean true total genetic value of all candidate-specific HO hybrids at cycle 20 under additive genomic reciprocal recurrent selection.

## Statistical and scientific caveats

- The decision variable is the complete coupled resource bundle, so the result does not isolate lines, hybrids or retained parents as independent causes.
- Figure 4 is a result figure and is deliberately excluded from model input.
- Exact terminal means were not transcribed.

## Current capability grade

- Grade B: The generic operations needed for genomic hybrid selection exist, but production lacks a first-class resource-bundle decision that jointly and invariantly scales both heterotic pools, the full cross set, evaluated hybrids and retained parents across cycles.
