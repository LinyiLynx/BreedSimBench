# Result sources — QMSim_Su2022_goat_gs (Part B / reviewer only)

Maps every headline result and each stored figure to its exact location in the source
article, and records provenance/quality notes.

**Source:** Yan X, et al. *Front Vet Sci* 2022; 9: 770539. DOI 10.3389/fvets.2022.770539
· PMCID PMC8966406 · CC BY. Full text (13 pp) in `source/paper.pdf`.

## Results -> location map

| Result (in candidate_results.csv / reference_summary.md) | Location in article |
|---|---|
| ANOVA of factors on GEBV accuracy (FD, LBW) | **Table 2** (p.5) |
| Accuracy vs marker density (15/30/45/60K) x 6 models, both traits | **Table 3** (p.6); trend **Figure 2** (p.7) |
| Accuracy vs reference population size, FD | **Table 4** (p.7); trend **Figure 3** (p.8) |
| Accuracy vs reference population size, LBW | **Table 5** (p.8); trend **Figure 3** (p.8) |
| Accuracy vs number of QTLs (50/100/150), both traits | **Table 6** (p.9); trend **Figure 4** (p.9) |
| ANOVA of male:female ratio, FD / LBW | **Table 7** (p.9) / **Table 8** (p.9) |
| Accuracy vs buck (M:F) ratio, FD | **Table 9** (p.10); trend **Figure 5** (p.10) |
| Accuracy vs buck (M:F) ratio, LBW | **Table 10** (p.10); trend **Figure 5** (p.10) |
| "45K best; 60K worse than 45K for LBW" | Results, "Effect of Marker Density" (p.6) |
| "1500 = significant genetic progress" | Results (p.7) + Conclusions (p.11-12) |
| "increase 15%/20% from 500 to 3000" | Discussion (p.9) |
| "QTL best 50 (FD) / 100 (LBW); minor genes" | Conclusions (p.11-12) |
| "buck plateau ~200; single best FD 70.91% / LBW 58.21%" | Results (p.7) + Conclusions (p.11-12) |
| "ssGBLUP highest and efficient" | Discussion (p.11) |
| Overall recommended configuration | Conclusions (p.11-12), see `important_discussion.txt` |

Numeric values in `candidate_results.csv` (216 rows, all `REPORTED_EXACT`, mean +/- sd in
`mean`/`sd`, 3 replicates):
- 48 rows marker density (Table 3), 30 rows reference size FD (Table 4) + 30 LBW (Table 5),
  36 rows number of QTLs (Table 6), 36 buck ratio FD (Table 9) + 36 LBW (Table 10).
- Metric `gebv_accuracy_r` = correlation between predicted and realized phenotype in the
  validation set. `metric_population = validation population`.
- Each factor level appears once per model per trait; `scenario` records which model and
  that other factors were held fixed.

## Stored figures (result_figures/) — all reviewer-only

The four RESULT figures are reviewer-only. The design schematic (paper Figure 1) is NOT
here — it is placed in the model-input package (`model_input/image_01_gs_scheme.png`)
because it contains only design structure and no results (see `model_input/input_sources.md`).

| Stored filename | Paper figure | Content |
|---|---|---|
| figure_02_accuracy_vs_marker_density.png | Figure 2 | GEBV accuracy vs marker density (A: FD, B: LBW), 6 models |
| figure_03_accuracy_vs_refpop_size.png | Figure 3 | GEBV accuracy vs reference population size (A: FD, B: LBW) |
| figure_04_accuracy_vs_nqtl.png | Figure 4 | GEBV accuracy vs number of QTLs (A: FD, B: LBW) |
| figure_05_accuracy_vs_buck_ratio.png | Figure 5 | GEBV accuracy vs male:female ratio (A: FD, B: LBW) |

### Provenance / quality notes on the figures

- **File-to-figure mapping (verified by content).** Publisher supplementary raster files
  `fvets-09-770539-g0001 ... g0005` map DIRECTLY to paper Figures 1-5 (no offset): g0001 =
  Figure 1 (GS scheme), g0002 = Figure 2, g0003 = Figure 3, g0004 = Figure 4, g0005 =
  Figure 5. Verified by opening each image and reading its title/axes.
- **Resolution.** The supplementary rasters are web-resolution JPEGs (~708 px wide); they
  are already tightly cropped (autocrop was a no-op) and saved with a 300-DPI tag, but are
  NOT true 300-DPI print masters. They are fully legible for review. For print-quality /
  vector originals, use the figures embedded in `source/paper.pdf`.
- **Design.** The result figures use black-and-white line styles (open/filled markers,
  dashed/dotted lines) to distinguish the six models rather than colour; this is the
  authors' original design and has been left unaltered.
