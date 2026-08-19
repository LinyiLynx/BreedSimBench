# Input sources — SeqBreed_RamirezAyala2024_crossing_and_chip

Documents where every element of the **model-input package** was drawn from, and confirms no
result, ranking, or recommendation content has leaked into the model input.

## Source publication

- Ramírez Ayala LC, Leno-Colorado J, Zingaretti LM, Ramón Gurrea E, Ramayo-Caldas Y,
  Pérez-Enciso M. **Evaluating Genomic Selection in beef cattle: insights from computer
  simulations using real SNP data.** *Revista investigaciones y estudios – UNA* 2024;15(2):35-50.
- DOI: 10.57201/ieuna2424208 · License: CC BY 4.0 · No PMCID · e-ISSN 2709-0817.
- Language: article body is in English; a parallel Spanish abstract ("Resumen") and Spanish figure
  captions are provided.

## Engine correction (important)

The simulation engine is **SeqBreed (Pérez-Enciso et al., 2020)**, a Python real-SNP forward
simulator with built-in GBLUP — **not QMSim**. This case was originally staged under a QMSim
folder in error and has been relocated to `AI4B_cases/SeqBreed/`; a pointer README remains in the
old path.

## Provenance of each model-input element

| Model-input element | Source location |
|---|---|
| Decision A: 3 crossing schemes (F1/terminal, grading up, rotational) | Abstract; Methods "Evaluated crossing programs and genotyping strategies" |
| Decision B: 3 SNP-chip designs (Chip 1/2/3 definitions) | Methods (numbered chip list) |
| Traits + heritabilities (shear 0.30, growth 0.24, tolerance 0.40) | Methods "Genetic architectures" |
| Inheritance (additive shear/growth; dominance tolerance) | Methods "Genetic architectures" |
| Causal-SNP selection (200/trait, top-10% Fst, <1 Mb, QTLdb) | Methods "Genetic architectures" |
| Effect distribution gamma(shape=0.2, scale=5) | Methods "Genetic architectures" |
| Founder data: WIDDE DB, 8 breeds, QC, BEAGLE 4.1, PLINK v1.9 | Methods "Genotype data" |
| Base populations ANG (N=52) and IND (N=77) | Methods "Genotype data" / Table 1 |
| Simulation protocol (400 animals/scheme; F1=1 gen; others=4 gens x 100 progeny) | Methods |
| GBLUP; PA = corr predicted vs actual; CV design (200 withheld / last 2 gens) | Methods |
| SeqBreed engine + VanRaden GBLUP | Methods (software) |

## Input images

**None.** The source has four figures and all are *results*/descriptive-analysis figures:
Figure 1 is a PCA of the base genotype data (Results section), and Figures 2-4 plot realised
predictive-ability comparisons. To stay leak-free and consistent with the "results figures are
reviewer-only" rule, no figure is placed in the model input. (Figure 1, a PCA of founder
structure, is borderline "input description" but is held reviewer-only because it appears in the
Results and characterises the analysed populations rather than a design schematic.)

## Leak-avoidance confirmation

The following categories exist in the source and were **deliberately excluded** from the model
input because they reveal the answer; they are retained only in the reviewer-only package:

- **Marginal predictive-ability values** for each SNP chip and each crossing scheme (source
  Figures 3-4 and Results text).
- **Per-trait predictive-ability comparisons** (source Figure 2).
- **The ranking of chips and of crossing schemes** and the identification of the best strategy.
- **The authors' recommendation / conclusion** (which crossing scheme and SNP-selection strategy
  to prefer, and the warning about allele-frequency-based SNP selection).
- **All figures** (source Figures 1-4).

Only the task framing, the decision options, the trait/architecture parameters, the real-data
provenance, the simulation protocol, and the metric *definition* appear in the model input. No
numeric result, ranking word, or recommendation sentence from the source is present in any
model-input file.
