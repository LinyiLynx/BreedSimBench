# Result sources — SeqBreed_RamirezAyala2024_crossing_and_chip

**REVIEWER-ONLY.** Maps each headline result to its location in the source and inventories the
extracted figures. Not for the model under test.

Source: Ramírez Ayala LC et al. *Evaluating Genomic Selection in beef cattle: insights from
computer simulations using real SNP data.* Revista investigaciones y estudios – UNA
2024;15(2):35-50. DOI 10.57201/ieuna2424208. CC BY 4.0. 16 pp. Engine: SeqBreed (Pérez-Enciso
et al., 2020).

## Headline result -> location

| Result | Location in paper |
|---|---|
| Chip 1 (random 50k) highest PA = 0.26; Chip 2 = 0.18; Chip 3 = 0.17 | Results "Predictive accuracy" (p42-43); Figure 3 |
| Random SNP most effective; Fst/allele-freq restriction does not improve PA | Results (p43); Conclusion |
| Rotational scheme highest PA = 0.38; F1 = 0.12; grading up = 0.16 | Results (p43); Figure 4; Abstract |
| Chip 1 + rotational = most effective overall (varies by trait) | Results (p42, "Overall...") |
| Tolerance PA significantly lower; strategy differences less pronounced | Results (p42); Figure 2C |
| Recommendation: random SNP + rotational crossing; caution on allele-freq SNP selection | Conclusion (p45); Abstract |

## Numeric values transcribed into candidate_results.csv

The paper reports only **marginal (global)** predictive-ability (PA) means, in the Results text
and Figures 3-4:

| Decision axis | Level | PA | value_status |
|---|---|---|---|
| SNP chip | Chip 1 (50k random) | 0.26 | REPORTED_EXACT |
| SNP chip | Chip 2 (allele-diff 0.09) | 0.18 | REPORTED_EXACT |
| SNP chip | Chip 3 (allele-diff 0.09 + Angus MAF 0.2-0.8) | 0.17 | REPORTED_EXACT |
| crossing scheme | rotational | 0.38 | REPORTED_EXACT |
| crossing scheme | grading up | 0.16 | REPORTED_EXACT |
| crossing scheme | F1 / terminal | 0.12 | REPORTED_EXACT |
| per-trait × chip × scheme | (shear/growth/tolerance) | — | NOT_AVAILABLE (Figure 2 boxplots only) |

**Table 1** in the paper is a sample summary (breeds, N, marker counts), not a results table, and
was not transcribed as candidate results.

## Figure inventory

All figures are results/descriptive-analysis figures and are held **reviewer-only**. There is no
design-only schematic, so the model-input package contains **no image**.

| File (result_figures/) | Source figure | Content |
|---|---|---|
| figure_01_pca_population_structure.png | Fig. 1 | PCA of founder genotypes; (A) all breeds coloured by breed, (B) "retained" Angus vs Indicus separation |
| figure_02_predictive_ability_by_trait.png | Fig. 2 | Boxplots of PA per crossing scheme vs all chips, panels (A) shear, (B) weight, (C) tolerance |
| figure_03_chip_effect.png | Fig. 3 | Boxplot: global effect of the three chips on PA (Chip 1 highest) |
| figure_04_crossing_effect.png | Fig. 4 | Boxplot: global effect of the three crossing schemes on PA (rotational highest) |

## Figure-numbering / extraction note

Figures were rendered from the source PDF at 300 DPI. Fig. 1 (p6) and Fig. 2 (p7) were cropped to
their embedded-image bounding boxes. Page 8 contains two stacked images: the upper is Fig. 3 and
the lower is Fig. 4 (confirmed by captions and by cropping each image bbox separately, image rects
at y≈52-289 and y≈330-566). No figure-number offset.

## Resolution / fidelity note

All four figures passed media QC (sharp, complete, single-figure). Figures 2-4 use a red/green/blue
colour code for the three crossing schemes (red=F1, green=grading up, blue=rotational) and
red/green/blue for the chips; this red/green pairing is the **authors' original design**, not an
extraction defect, and the figures are retained as faithfully reproduced. (Fig. 3 initially
extracted with bleed-over from Fig. 4 and was re-cropped to the exact image bbox before passing QC.)
