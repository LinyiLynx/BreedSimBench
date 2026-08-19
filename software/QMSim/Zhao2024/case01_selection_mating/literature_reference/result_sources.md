# Result sources — QMSim_Zhao2024_selection_mating (Part B / reviewer only)

Maps every headline result and each stored figure to its exact location in the source
article, and records provenance/quality notes on the extracted figures.

**Source:** Zhao Q, et al. *J Anim Breed Genet* 2025; 142(4): 444-453.
DOI 10.1111/jbg.12917 · PMCID PMC12149481 · CC BY-NC. Full text (10 pp) in
`source/paper.pdf`.

## Results -> location map

| Result (in candidate_results.csv / reference_summary.md) | Location in article |
|---|---|
| Rate of genetic gain (delta G) matrix, 20th generation, 11 selection x 3 mating | **Table 3** (p.448) |
| Rate of inbreeding (delta F) matrix, 20th generation, 11 selection x 3 mating | **Table 4** (p.449) |
| delta G / delta F trade-off across all combinations (scatter) | **Figure 1** (p.447) |
| delta G by selection method and mating strategy at generation 20 (line/bar) | **Figure 2** (p.447) |
| delta F by selection method and mating strategy at generation 20 (line/bar) | **Figure 3** (p.448) |
| Additive genetic variance + number of common ancestors at gen 20 | **Figure 4** (p.449) |
| Genetic diversity metrics (He, Ho, Ae, M01) at gen 20 | **Figure 5** (p.450) |
| Diversity trends over 20 generations under MCmarker mating | **Figure 6** (p.451) |
| Diversity trends over 20 generations under MCPed mating | **Figure 7** (p.451) |
| Relative delta F reduction 56% (MCmarker) / 55% (MCPed) under truncation | Results text + Abstract |
| Objective-by-objective optima + overall best-balance (GOCS + MCmarker) | **Discussion & Conclusion** (p.452), see `important_discussion.txt` |
| Mating-matters-only-under-truncation interaction | **Discussion** (p.452) |

Numeric values in `candidate_results.csv`:
- delta G (33 rows) transcribed from **Table 3**; delta F (33 rows) from **Table 4** — all
  `value_status = REPORTED_EXACT`, `measurement_time = 20th generation`,
  `replicate_count = 100`.
- 9 `relative_change_text_reported` rows capture the relative/absolute changes and the 56%/
  55% inbreeding reductions stated in the text (values in the `notes` field).
- 4 rows for additive genetic variance, number of common ancestors, He and Ho are
  `value_status = NOT_AVAILABLE` because those outcomes are presented only in figures
  (Figures 4-5); the qualitative finding (which combination is highest) is recorded in the
  `notes` field with the figure cited.

## Stored figures (result_figures/) — all reviewer-only

All seven figures are RESULT figures (rates of gain/inbreeding, additive variance, common
ancestors, diversity metrics and their trends) and therefore appear only in this Part B
package. No figure was placed in the model-input package.

| Stored filename | Paper figure | Content |
|---|---|---|
| figure_01_deltaG_deltaF_tradeoff.png | Figure 1 | delta G vs delta F scatter across all 33 combinations |
| figure_02_deltaG_gen20.png | Figure 2 | delta G by selection method x mating strategy, gen 20 |
| figure_03_deltaF_gen20.png | Figure 3 | delta F by selection method x mating strategy, gen 20 |
| figure_04_varAdd_Nancestors_gen20.png | Figure 4 | additive genetic variance + number of common ancestors, gen 20 |
| figure_05_diversity_metrics_gen20.png | Figure 5 | He, Ho, Ae, M01 diversity metrics, gen 20 |
| figure_06_diversity_trends_MCmarker.png | Figure 6 | diversity trends over generations, MCmarker mating |
| figure_07_diversity_trends_MCPed.png | Figure 7 | diversity trends over generations, MCPed mating |

### Provenance / quality notes on the figures

- **Publisher supplementary-file offset (VERIFIED BY CONTENT).** The publisher's
  supplementary raster files are named `JBG-142-444-g001 ... g007`. Their file numbers do
  NOT all match the paper figure numbers: files **g004 and g005 are swapped** relative to the
  paper. Verified by opening each image and reading its content: `g004` shows the He/Ho/Ae/M01
  diversity panel = paper **Figure 5**; `g005` shows the additive-variance + common-ancestors
  panel = paper **Figure 4**. The other files are in order (g001=Fig1, g002=Fig2, g003=Fig3,
  g006=Fig6, g007=Fig7). The stored files above use the correct PAPER figure numbers.
- **Resolution.** The supplementary rasters are web-resolution JPEGs (~709 px wide); they are
  already tightly cropped (white-margin autocrop was a no-op) and are saved with a 300-DPI tag
  for consistency, but they are NOT true 300-DPI print masters. They are fully legible for
  review. For a print-quality/vector original, use the figures embedded in `source/paper.pdf`.
- **figure_04 / figure_05 / figure_06 legibility.** The media-quality check flags figure_04
  (additive variance + number of common ancestors) for overlapping/rotated x-axis labels and
  a red/green colour scheme, and flags figure_06 (diversity trends under MCmarker) for having
  ~14 similar-hued selection-method curves with an in-panel legend. These are the **authors'
  original figure designs**, not extraction artifacts — visual inspection confirms all four
  panels (He/Ho/Ae/M01), the full curve set and the complete legend are present and rendered
  sharply in each case. The published figures have been left unaltered; use `source/paper.pdf`
  for the vector originals.
