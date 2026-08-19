# Result sources — SLiM_Somo2020_cassava_selfing

Source: Somo M, Jannink J-L. *Incorporating selfing to purge deleterious alleles in a cassava
genomic selection program.* bioRxiv 2020.04.04.025841 (2020-04-05). CC0.

## Headline result → location

| Headline finding (reviewer-only) | Location in source |
|---|---|
| Self and Self+ reach higher mean genetic value than NoSelf | Fig. 1; Results §"Genomic selection under directional dominance" |
| Gain pattern (rapid cycle-1 gain, cycle-3 loss, cycle 4-5 recovery); net 1→5 gain not significant | Fig. 1; Results |
| Additive model gives steady gain (contrast); GS less effective under directional dominance | Fig. 2; Results |
| Favorable-allele frequency up but deleterious-homozygote frequency also up (paradox); Ne/fixation explanation | Fig. 3; Results |
| Effect amplified by high selection intensity | Fig. 4; Results |
| Effect amplified by small founder population | Fig. 5; Results |
| Favorable-allele frequency during main vs purging selection | Fig. 6; Results |
| Genotypic-value change vs weighted favorable-allele-frequency change (outbred improvement lower than intuited) | Fig. 7; Discussion |
| Selfing lowers training/candidate relatedness → lower genomic-prediction accuracy; purging effective only cycle 1 | Discussion; abstract |
| Inbreeding depression by scheme × founder size (9 values; SE 0.08) | **Table 2** (numeric result table) |

## Result figures inventory (`result_figures/`, all rendered from `source/paper.pdf` at 300 DPI, autocropped)

| File | Source | Content |
|---|---|---|
| `figure_01_gain_standard_schemes.png` | Fig. 1 | Gain from selection, Self vs Self+ vs NoSelf, 600 founders, directional dominance (RESULT). |
| `figure_02_gain_additive_model.png` | Fig. 2 | Gain under the additive gene model, Self scheme, different founder sizes (RESULT/contrast). |
| `figure_03_allele_freq_standard.png` | Fig. 3 | Favorable-allele frequency (black) and deleterious-homozygote frequency (red) over cycles, 4 effect classes S/M/L/XL (RESULT). |
| `figure_04_gain_high_selection_intensity.png` | Fig. 4 | Gain from selection under high selection intensity (RESULT). |
| `figure_05_gain_small_founder_pop.png` | Fig. 5 | Gain from selection given a small founder population (RESULT). |
| `figure_06_favorable_allele_freq_main_vs_purging.png` | Fig. 6 | Weighted mean favorable-allele frequency during main vs purging selection (RESULT). |
| `figure_07_genotypic_value_vs_allele_freq.png` | Fig. 7 | Genotypic-value change vs weighted favorable-allele-frequency change (RESULT). |

## Notes on resolution / disposition
- All seven source figures are **results** and are retained reviewer-side only. Fig. 1 in particular
  reveals the scheme ranking directly (legend + curves), so no figure is placed in the model input.
- The source contains **no design/workflow schematic figure**; `model_input/input_images/` is
  therefore empty. The breeding-scheme and genome/QTL design (incl. Table 1 mutation parameters) are
  specified textually in `model_input/context.txt`.
- Figures are vector graphics in the PDF (no embedded raster objects); each figure page was rendered
  at 300 DPI and autocropped (thresh 248, pad 16). Captions are retained within the cropped image.
- **Table 2** is the only numeric results table; its 9 values are transcribed in
  `candidate_results.csv` (value_status = REPORTED_EXACT, SE 0.08, 24 replicates). All other results
  are figure/text based and appear as NOT_AVAILABLE pointer rows.
- **Supplementary Fig. 1** (inbreeding trajectory) is referenced in the Discussion to explain the
  Self vs Self+ inbreeding-depression difference; it is not among the seven main figures on disk.
