# Input sources — ADAM_Tessema2020_wheat_gs

All model-input content is drawn from the leak-free (design/setup) portions of:

> Tessema BB, Liu H, Sørensen AC, Andersen JR, Jensen J. *Strategies Using Genomic Selection to
> Increase Genetic Gain in Breeding Programs for Wheat.* Front. Genet. 2020;11:578123.
> doi:10.3389/fgene.2020.578123. (Open access, CC BY 4.0.)

## Provenance of each model-input element

| Model-input element | Source location in paper |
|---|---|
| Decision: PS vs GS selection strategy | Abstract; Introduction (aims); Methods "two strategies were simulated, (1) phenotypic selection and (2) genomic selection" |
| GS introduced in year 9 / 8-year phenotypic burn-in | Methods (Simulation of breeding program; burn-in description) |
| Secondary factor: PYT-AYT genetic correlation {0.1,0.3,0.5,0.7,0.9}; BVP-yield fixed 0.1 | Methods (scenarios) |
| Traits BVP / PYT / AYT and heritabilities 0.1 / 0.2 / 0.3 | Methods (trait definitions; h2 values from Cericola et al. 2017) |
| Founder genome: 21 chromosomes, 9582 loci, 1039 QTL; from realized wheat data (988 F6 lines) | Methods "Simulation of Founder Population" |
| Breeding cycle structure F1->F8 with per-stage plant/line/family numbers | Methods (breeding cycle stages F2-F8); Figures 1 and 2 |
| Reference population starts year 16 = 750 genotypes, +750/year | Methods (reference population) |
| Primary metric: annual genetic gain by regressing AYT TBV on year (years 9-25), 10 replicates | Methods "Comparison of Breeding Strategies" |
| Secondary metrics: accuracy, genetic variance per cycle and over 25 years | Methods (Additive genetic variance; Prediction accuracy) |
| Simulation engine ADAM (Liu et al., 2019) | Methods; Introduction |

## Input images

`model_input/input_images/` contains two figures that depict ONLY the program design and contain
NO results:

- `figure_01_breeding_program_structure.png` — source **Figure 1**: the 25-year overlapping-cycle
  timeline (years vs cycles, where parents are drawn from, burn-in). Design structure only.
- `figure_02_ps_vs_gs_breeding_scheme.png` — source **Figure 2**: the F1->F8 breeding scheme for
  PS and GS, showing per-stage counts, trial types (BVP/PYT/AYT), and the stage (F5) at which GS
  switches to GEBV. Design structure only; no genetic-gain or accuracy values.

These are legitimate model-input material because they describe the program the model must
simulate, not any outcome of the comparison.

## Leak-avoidance confirmation

The following categories exist in the source and were **deliberately excluded** from the model
input because they reveal the answer; they are retained only in the reviewer-only package
(`literature_reference/`):

- **Annual genetic-gain values** for PS and GS at each correlation level (source Table 1).
- **The magnitude of the GS-over-PS improvement** (the headline multiplier) and the statement that
  correlation level did/did not change AYT gain significantly.
- **Selection-accuracy comparison** between PS and GS.
- **Genetic-variance-erosion comparison** (which strategy loses genetic variance faster, and the
  end-of-program percentage difference).
- **All results figures** (source Figures 3, 4, 5) and the authors' recommendation/conclusion.

Only the task framing, the two candidate strategies, the trait/architecture parameters, the
program structure (incl. the two design schematics), the simulation protocol, and the metric
*definitions* appear in the model input. No numeric result, ranking, or recommendation sentence
from the source is present in any model-input file.
