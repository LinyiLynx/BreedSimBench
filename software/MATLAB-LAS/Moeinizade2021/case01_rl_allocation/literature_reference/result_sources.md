# Result source locations (REVIEWER-ONLY) -- MATLAB-LAS_Moeinizade2021_rl_allocation

Exact locations in the source paper (Moeinizade et al., archived arXiv:2107.10901 = Intell. Syst.
Appl. 14:200076, 2022) for every reported result used to score AI4B. Page numbers refer to the
arXiv preprint PDF in source/paper.pdf.

| Result | Location | Value status |
|---|---|---|
| Optimal allocation outperforms even allocation at almost all percentiles (final-gen max GEBV) | Results 4.2 p12; Fig. 4A p13 | Qualitative (CDF; not tabulated) |
| Wider optimal-vs-even gap for avg GEBV of top-50 | Results 4.2 p12; Fig. 4B p13 | Qualitative (CDF) |
| Optimal policy shape: gen1 ~ average; middle gens spend less; final gen ~ half of budget | Results 4.2 p12; Fig. 5 p14 | Qualitative (histograms) |
| Recommendation: invest gen1, moderate middle, most in final | Results 4.2 p12 (final paragraph) | Qualitative (author conclusion) |
| Improvement modest for T=5; larger expected for longer horizons | Results 4.2 p12 | Qualitative |
| Random-forest value-model OOB MSE, generations 1-4 = 2.39 / 2.41 / 2.31 / 2.25 | Results 4.2 p12 | REPORTED_EXACT |
| Training-set size 1,500-6,000 obs/generation; 28 predictors | Results 4.2 p12 | REPORTED_EXACT |
| C-matrix sample values ~58.96 to ~74.42; gain more sensitive to resources than time | Simulation Settings p10-11; Fig. 3 p11 | REPORTED_EXACT (illustrative sample, NOT the optimal-vs-even outcome) |
| 300 independent simulations per strategy | Results 4.2 p12 | REPORTED_EXACT |

## Figure inventory
Result figures (-> literature_reference/result_figures/):
- Fig. 4 (p13): cumulative distribution functions of the final-generation population maximum (A)
  and average GEBV of the top-50 individuals (B), for optimal (green) vs even (black dashed)
  allocation across 300 simulations. -> figure_04_cdf_optimal_vs_even.png
- Fig. 5 (p14): histograms of the budget allocated in each of the 5 generations under the optimal
  strategy across the 300 simulations (shows the moderate-early / low-middle / high-final shape).
  -> figure_05_allocation_histograms.png

Structure / illustrative figures (NOT results; handling noted):
- Fig. 1 (p6-7): RL system representation (agent-environment-breeding-simulation). Leak-free
  schematic; not exported.
- Fig. 2 (p11): simulation flowchart -> exported as model_input/image_01.png (leak-free method
  diagram, media-check PASS).
- Fig. 3 (p11): sample C-matrix heatmap with GEBV magnitudes. Illustrative of one state's
  potential matrix (resource x time), NOT the optimal-vs-even comparison. Kept OUT of model_input
  because it displays GEBV numbers; retained here for reviewer context only.

Note on value_status in candidate_results.csv: the headline comparison (optimal vs even) and the
allocation-shape policy are reported graphically (CDFs, histograms) rather than as tabulated
numbers, so those rows are marked NOT_AVAILABLE with the qualitative finding recorded in the notes
column. Only the random-forest OOB MSE values are tabulated exactly (REPORTED_EXACT).
