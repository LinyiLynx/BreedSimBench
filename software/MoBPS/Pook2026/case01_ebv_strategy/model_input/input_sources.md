# Input provenance and leak-avoidance — MoBPS_Pook2026_ebv_strategy

**Source paper:** Pook T, Hassanpour A, Niehoff T, Calus MPL. "Strategies to improve
on selection based on estimated breeding values." *Genetics Selection Evolution*
(2026) 58:13. DOI 10.1186/s12711-026-01034-z. PMC12922190. CC BY 4.0 (open access).

## Where each model-input element comes from

| Model-input file / element | Source location in paper | Notes |
|---|---|---|
| Simulation engine (MoBPS via MoBPSweb) | Methods, "Simulation of breeding programs"; ref [8] | Engine identity only |
| Genome (10 chr × 2.5 M, 25,000 SNP) | Methods, "Base population and genome" | Structural parameters |
| Trait (1 trait, 1,000 QTL, h2=0.3, additive) | Methods, "Base population and genome" | Structural parameters |
| Base population (1,000 founders + 10-gen burn-in) | Methods, "Base population and genome" | Structural parameters |
| Breeding cycle (50 gen; 40 sires/100 dams of 500 each; equal contributions) | Methods, "Baseline breeding program" | Design of baseline |
| Baseline GBLUP, current-generation training | Methods, "Breeding value estimation" | Method description |
| Decision levers (7 individual strategy families) | Methods, "Selection strategies" subsections | Definitions only, no outcomes |
| Combined strategy / evolutionary algorithm (9 parameters, target function) | Methods, "Joint optimization"; ref [34]; Table 1 | Parameterisation only |
| Metrics tracked | Methods, "Evaluation criteria" | Metric definitions only |
| Replication (50 reps; 500 for weighting figs) | Methods | Structural |
| image_01.png (allele-frequency weighting functions) | Figure 1 | Method illustration — see below |

## image_01.png — why it is leak-free

`image_01.png` is Figure 1 of the paper: the mathematical **shape** of the candidate
allele-frequency weighting functions. The x-axis is the allele frequency of the
beneficial variant; the y-axis is the weighting factor applied to the SNP effect; the
legend lists the function definitions (e.g. p^-1, p^-1/3, p^-1/4 and related forms).

It depicts the **design space** (which weighting functions are available and how they
behave as a function of allele frequency) and contains **no genetic-gain, inbreeding,
accuracy, or ranking values**. It is analogous to a scheme/flow diagram: it tells the
model what the levers look like, not what they achieved. A media output check confirmed
zero outcome values are present. It is therefore safe for the model-input package.

## Leak-avoidance confirmation (categories deliberately EXCLUDED from model input)

The following categories appear in the paper but are **withheld** from this package and
kept only in the literature-reference (reviewer) package:

1. **Absolute and relative genetic-gain outcomes** (long- and short-term, in gSD and %)
   for the baseline and every strategy — withheld. Location for reviewers:
   `literature_reference/candidate_results.csv`, `reference_summary.md`, and Figures
   2–10 in `result_figures/`.
2. **Inbreeding levels and rates** (per generation and cumulative) and genetic-diversity
   depletion (SD fraction, SNP/QTL fixation shares) — withheld. Reviewer location: same
   as above (Fig. 2 and per-strategy figures).
3. **Prediction accuracies** of EBVs and Mendelian sampling variance — withheld.
   Reviewer location: `candidate_results.csv` (accuracy rows) and Discussion.
4. **Identity of the best/recommended strategy or combination**, and the evolutionary-
   algorithm optimum parameter values and target-function values — withheld. Reviewer
   location: `reference_summary.md`, `important_discussion.txt`, and Figure 10 / Table 1.
5. **All numeric trade-off ratios** (e.g. "1% short-term gain ↔ X% inbreeding") —
   withheld. Reviewer location: `important_discussion.txt` and `reference_summary.md`.
6. **Figures 2–10** (all data figures) are stored ONLY under
   `literature_reference/result_figures/`, never in `model_input/`.

Only Figure 1 (method illustration) and the structural/design description of the
program and its candidate strategies are provided to the model.
