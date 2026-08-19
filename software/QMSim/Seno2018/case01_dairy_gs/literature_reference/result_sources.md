# Result sources (reviewer-only) — QMSim_Seno2018_dairy_gs

Maps each headline result to its exact location in the source publication and inventories the figures.
Source: Seno et al. (2018) J. Dairy Research 85:125-132, DOI 10.1017/S0022029918000304 (UNESP OA copy).

## Headline result -> location

| Result | Location in paper |
|---|---|
| TBV gain per strategy (0 / 2.53 / 4.20 / 4.58 for RS/PS/Blup/GBlup) | Results & discussion, p.128 (text) + Fig. 1 |
| Blup +66% vs PS; genomic +81% vs PS, +9% vs Blup | Results & discussion, p.128 (text) |
| Genomic ~ Blup until year 17, superior after | Results & discussion, p.128 (text; Fig. 1) |
| Mean inbreeding F per strategy (0.002/0.007/0.030/0.027) | Results & discussion, p.129 (text) + Fig. 2 |
| Genomic F ~10% lower than Blup | Results & discussion, p.129 (text; Fig. 2) |
| NPV per strategy (-164/-31/+20/+21/+22 M USD) | Results & discussion, p.129-130 (text) + Fig. 3 |
| IRR per strategy (1.58/5.60/6.74/6.76/6.77 %) | Results & discussion, p.130 (text; Fig. 3) |
| B/C per strategy (0.885/0.980/1.013/1.014/1.014) | Results & discussion, p.131 (text; Fig. 3) |
| Genotyping cost (GBlup 3.1 M, GBlupi 1.9 M USD) | Results & discussion, p.129 (text) |
| Conclusion (only Blup + GBlup/GBlupi viable) | Conclusions, p.131 (text) |

## Figure inventory (all RESULTS figures; reviewer package `result_figures/`)

| File | Source | Page | Content |
|---|---|---|---|
| figure_01_true_genetic_value_TBV.png | Fig. 1 | p.129 | Average true breeding value (TBV) trajectory over 0-25 years for RS, PS, Blup, GBlup/GBlupi. |
| figure_02_mean_inbreeding_coefficient_F.png | Fig. 2 | p.130 | Mean inbreeding coefficient (F) trajectory over 0-25 years per strategy. |
| figure_03_economic_feasibility_indicators.png | Fig. 3 | p.131 | Economic feasibility indicators (NPV, IRR, benefit-cost ratio) per strategy. |

## Rendering / resolution notes
- Figures rendered from the embedded page rasters at 300 DPI (page-region clip), autocropped
  (thresh=248, pad=16). Output ~1900x950 px each.
- All three figures media-QC checked and pass (axes, curves/bars, and legends legible; nothing clipped).
- Note: Fig. 3's third-panel title contains a typo in the ORIGINAL paper ("Cost-benefit ration"); this is a
  source-document characteristic, reproduced faithfully and NOT a rendering defect.
- Fig. 1/Fig. 2 are monochrome line plots in the original (series distinguished by marker/line style);
  reproduced as published.

## Tables (design/input, NOT results)
- Table 1 (biological parameters), Table 2 (component prices), Table 3 (food composition) are all
  design/parameter tables. Their relevant contents are summarized as inputs in `../model_input/context.txt`.
