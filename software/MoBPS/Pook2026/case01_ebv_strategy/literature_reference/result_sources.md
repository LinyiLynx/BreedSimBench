# Result sources (reviewer-only) — MoBPS_Pook2026_ebv_strategy

Maps each headline result to its exact location in the paper. Paper: Pook et al.,
*Genet Sel Evol* (2026) 58:13, DOI 10.1186/s12711-026-01034-z, PMC12922190, CC BY 4.0.
18 pages.

## Headline result → location

| Result | Location |
|---|---|
| Baseline long-term gain (26.2 gSD), inbreeding 0.056→0.680 (~1.5%/gen), SD→28.9%, 64.0% SNP / 74.5% QTL fixed | Results "Baseline", p. 7; **Figure 2** |
| Allele-frequency weighting: p^-1 only wins after ~30 gen; moderate p^-1/3 gains long-term with no short-term loss; modest overall | Results "Weighting of SNP effects...", pp. 7-8; **Figure 3**; Discussion p. 14; Additional File 7 (Fig. S1) |
| Average kinship in index (weight 17.5%) ≈ OCS; +4.3% gain, −15.8% inbreeding, no short-term loss | Results "Average kinship...", pp. 8-9; **Figure 4**; Discussion p. 14; Additional File 14 (Fig. S8) |
| Avoiding related matings (50%-quantile) +3.4% gain, −15.5% inbreeding; full-/half-sib avoidance smaller | Results "Avoiding matings...", pp. 9-10; **Figure 5**; Additional Files 9-10 (Figs. S3-S4) |
| OCS optiSel (≤0.5% male) +2.3% gain, −10% inbreeding | Results "Optimum contribution selection", p. 10; **Figure 6** |
| OCS AlphaMate angle 30° (+4.5% gain, −26.2% inbreeding, −1.8% short-term) and 15° (no short-term loss) | Results "Optimum contribution selection", pp. 10-11; **Figure 7** |
| Mendelian sampling variance: no benefit; MSV accuracy 0.17 (0.30 with 6-gen training), EBV accuracy 0.53 (0.58) | Results "Mendelian sampling variance", pp. 11-12; **Figure 8**; Discussion p. 14; Additional File 11 (Fig. S5) |
| Reduced selection proportion: +10% short-term gain at gen 15 but +42% inbreeding; 1% gain ↔ 4-5% inbreeding | Results "Selection proportion", p. 12; **Figure 9**; Discussion pp. 14-15 |
| Combined (long-term target): +5.1% gain, −37.3% inbreeding. Combined (short-term target): +5.1% long-term, −10.3% inbreeding, +31.1% first-gen gain | Results "Joint optimization", pp. 12-13; **Figure 10a,b** |
| Target-function scores: combined 1.96/2.37 vs best single 1.15/1.30 | Results "Joint optimization", p. 13; **Figure 10c,d** |
| Evolutionary-algorithm parameterisation (9 params x1-x9; target function eq. 11) | Methods "Joint optimization"; **Table 1**; ref [34] |
| EA cost: 100 iterations, 30,700 simulations; AlphaMate & MSV excluded from pipeline | Discussion p. 15 |
| Author recommendation: combine multiple strategies; kinship-in-index ≈ OCS but simpler; gain/inbreeding-ratio critique | Discussion pp. 14-15; Conclusions p. 16 |

## Figure inventory (result_figures/)

All figures below are DATA figures (outcome values) and are reviewer-only. They were
extracted from the publisher's embedded-raster supplementary JPGs and autocropped, then
saved at 300 DPI. Because the source JPGs are journal web-resolution (~600-800 px wide,
already tightly cropped), these are legible review copies, NOT 300-DPI print masters.
Full-resolution vector originals are in the publisher PDF (`source/paper.pdf`) and the
supplementary files (`source/supplementary/`).

| File | Paper figure | Content |
|---|---|---|
| figure_02_baseline_gain_inbreeding.png | Fig. 2 | Baseline genetic gain and inbreeding over 50 generations |
| figure_03_allele_frequency_weighting.png | Fig. 3 | Gain & inbreeding for allele-frequency weighting factors |
| figure_04_kinship_in_index.png | Fig. 4 | Gain & inbreeding for average-kinship-in-index weights |
| figure_05_avoid_related_matings.png | Fig. 5 | Gain & inbreeding when avoiding related matings |
| figure_06_ocs_optisel.png | Fig. 6 | Gain & inbreeding for OCS (optiSel) |
| figure_07_ocs_alphamate_angle.png | Fig. 7 | Gain & inbreeding for OCS (AlphaMate) by angle |
| figure_08_mendelian_sampling_variance.png | Fig. 8 | Gain & inbreeding for MSV-based selection |
| figure_09_selection_proportion.png | Fig. 9 | Gain & inbreeding for reduced selection proportion |
| figure_10_joint_optimization.png | Fig. 10 | Combined-strategy optima and target-function comparison |

Figure 1 (allele-frequency weighting-function shapes) is a METHOD ILLUSTRATION with no
outcome values and is stored in the model-input package as `model_input/image_01.png`.

## value_status usage in candidate_results.csv
- **REPORTED_EXACT** — numeric values stated in text/tables (40 rows).
- **NOT_AVAILABLE** — qualitative or graph-only outcomes with no reported number (4 rows;
  e.g. MSV "no benefit / slightly worse", some full-/half-sib avoidance descriptors).
  The finding is captured in the `notes` field with the relevant figure cited.
