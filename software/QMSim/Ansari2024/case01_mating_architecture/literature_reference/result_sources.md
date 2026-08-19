# Result sources — QMSim_Ansari2024_mating_architecture

**REVIEWER-ONLY.** Maps each headline result to its exact location in the source publication and
inventories the extracted figures. Not for the model under test.

Source: Ansari S, Ghavi Hossein-Zadeh N, Shadparvar AA. *Genomic predictions under different
genetic architectures are impacted by mating designs.* Veterinary and Animal Science
2024;25:100373. DOI 10.1016/j.vas.2024.100373. PMCID PMC11260037. CC BY. 10 pp.

## Headline result -> location

| Result | Location in paper |
|---|---|
| Positive assortative mating = highest accuracy (0.733±0.003 to 0.966±0.001) | Abstract; Results & discussion (accuracy comparison) |
| Negative assortative mating = lowest accuracy (0.680±0.011 to 0.899±0.003) | Abstract; Results & discussion |
| Positive assortative unbiased regression coefficients (b ~ 1) | Abstract; Results & discussion (bias) |
| Mean accuracy: positive 0.891 vs negative 0.793 | Results & discussion (overall means) |
| Accuracy increases with heritability (all designs) | Results & discussion ("For all mating designs, an increase in heritability level increased the accuracy...") |
| Accuracy increases with marker density 350 -> 950 (all designs) | Results & discussion ("When marker density changed from 350 to 950...") |
| QTL number 50 -> 200 shows no obvious accuracy change | Results & discussion ("The genomic accuracy also showed no obvious variation while the QTL number increased...") |
| Recommendation: adopt positive assortative mating | Abstract; Conclusion ("it is suggested to implement positive assortative mating...") |

## Per-combination numeric tables (transcribed into candidate_results.csv)

| Source table | Mating design | Rows | Columns |
|---|---|---|---|
| Table 1 | random | 27 | Marker no., QTL no., Heritability, AT (SE), AV (SE), b (SE) |
| Table 2 | positive assortative | 27 | same |
| Table 3 | negative assortative | 27 | same |
| Table 4 | minimized inbreeding | 27 | same |
| Table 5 | maximized inbreeding | 27 | same |

Each table = 3 marker densities (350/650/950) × 3 QTL numbers (50/150/200) × 3 heritabilities
(0.05/0.30/0.60) = 27 rows. Five tables × 27 rows × 3 metrics (AT, AV, b) = **405 CSV rows**.
`candidate_results.csv` records mean and SE for every cell; all values are `REPORTED_EXACT`.

**Tables 6-7** report linkage-disequilibrium (r^2) summaries. These are descriptive population-
genetic statistics, not decision metrics, and were **not** transcribed into the candidate table.

### Source typos recovered (flagged in CSV `notes`)

Four cells in the source tables were printed with a missing decimal point (e.g. "0836"). Each was
recovered with high confidence from the surrounding values and the value's expected [0,1] range,
and flagged in the CSV `notes` column:

| Table / design | Cell (marker, QTL, h2) | Field | Printed | Recovered |
|---|---|---|---|---|
| Table 2 / positive assortative | (650, 150, 0.05) | AV | "0836" | 0.836 |
| Table 2 / positive assortative | (950, 150, 0.30) | AT | "0940" | 0.940 |
| Table 4 / minimized inbreeding | (350, 50, 0.60) | AV | "0838" | 0.838 |
| Table 5 / maximized inbreeding | (650, 50, 0.60) | AV | "0895" | 0.895 |

## Figure inventory

All figures are **results** figures (they plot realised accuracy values comparing the five mating
designs) and are therefore held **reviewer-only**. There is **no design-only schematic** in this
paper, so the model-input package contains no image.

| File (result_figures/) | Source figure | Content |
|---|---|---|
| figure_01_accuracy_by_mating_design.png | Fig. 1 | Bar chart: mean prediction accuracy per mating design (positive assortative highest, negative lowest) with error bars |
| figure_02_accuracy_vs_heritability.png | Fig. 2 | Line chart: prediction accuracy vs heritability (0.05/0.30/0.60) for the five designs |
| figure_03_accuracy_vs_marker_density.png | Fig. 3 | Line chart: prediction accuracy vs marker density (350/650/950) for the five designs |
| figure_04_accuracy_vs_qtl_number.png | Fig. 4 | Line chart: prediction accuracy vs QTL number (50/150/200) for the five designs |

## Figure-numbering / offset note

Supplementary image assets `gr1`–`gr4` map **directly** to Figures 1–4 (gr1=Fig1 … gr4=Fig4, **no
offset**); confirmed by opening each image. Figures were rendered from the source and autocropped
at 300 DPI.

## Resolution / fidelity note

All four figures passed media QC: sharp, complete, all five design series present with error bars.
The figures use monochrome markers differentiated only by shape, the trend plots sample only three
x-values, and the source contains a spelling typo ("Possitive assortative") in the Fig. 1 x-axis
label. These are the **authors' original design/typesetting**, not extraction defects, and the
figures are retained as faithfully reproduced.
