# Result sources — Diot & Iwata (2023)

Locations of every reported result value in the source paper, and provenance of each archived figure.
DOI 10.3389/fpls.2022.1050198 (Open Access, CC BY). Engine breedSimulatR; optimiser mlrMBO.

## Primary comparison — Bayesian optimisation (BO) vs random optimisation
The paper's ONLY numeric result tables are Tables 1 and 2 (win-rates of BO over random search). Everything
else (convergence, explored region, parameter distributions) is presented graphically.

| Value(s) | Location | Status |
|---|---|---|
| Batch 1 (niter=50, q=8): BO-vs-random win rate per scenario a-h = 83.11 / 57.32 / 56.35 / 75.20 / 52.25 / 86.43 / 73.93 / 61.33 % | Table 1, p.9; Results 3.2 p.8 | REPORTED_EXACT |
| Batch 1 extrema: lowest scenario e = 52.25% (532/1024); highest scenario f = 86.43% (885/1024); half of scenarios > 67% | Results 3.2 p.8 | REPORTED_EXACT |
| Batch 2 (niter=15, q=2): BO-vs-random win rate per scenario a-h = 56.99 / 66.24 / 58.33 / 65.23 / 62.63 / 74.90 / 65.88 / 73.24 % | Table 2, p.10; Results 3.2 p.9 | REPORTED_EXACT |
| Batch 2 number of optimisations per method per scenario: 1023 / 1024 / 1020 / 1024 / 1020 / 1024 / 1017 / 1024 | Table 2, p.10 | REPORTED_EXACT |
| Batch 2 extrema: lowest scenario a = 56.99%; highest scenario f = 74.90%; half of scenarios > 65.6% | Results 3.2 p.9 | REPORTED_EXACT |
| Overall verdict: BO outperformed random optimisation in ALL scenarios | Abstract; Results 3.2 p.10 ("Overall, the Bayesian optimisation method performed better than random optimisation for all scenarios.") | REPORTED_EXACT (qualitative) |

## Optimisation behaviour (graphical only, no tabulated numbers)
| Content | Location |
|---|---|
| Cumulative-max objective vs iteration for BO vs random (scenario g example) — BO converges to high-value region faster | Figure 2, p.7 |
| PCA of BO-sampled points, coloured by iteration and by objective value — BO focuses on a high-value sub-region | Figure 3 (A,B), p.8 |
| PCA of random-sampled points on the same plane — random search does not concentrate in BO's high-value sub-region | Figure 4 (A,B), pp.8-9 |

## Optimised-parameter distributions (the key secondary finding; graphical only)
| Content | Location |
|---|---|
| Boxplots of the 32 re-evaluations for BO vs random, scenarios e & f, with pairwise win-counts annotated | Figure 5, p.9 |
| Empirical cumulative distribution functions (ECDFs) of results, BO vs random, scenarios a & f | Figure 6, p.10 |
| Marginal distributions of the four optimised parameters i (A), iInit (B), Brep (C), phenop (D) per scenario — complex, sometimes bimodal, differ by scenario; some densities spike (~150, ~800) for b,f | Figure 7, p.11 |
| PCA of the optimised parameters with density contours, scenarios a & h — different joint-distribution shapes and centres of gravity | Figure 8, p.12 |
| Boxplots / ECDFs for ALL scenarios (not just the examples shown) | Supplementary Material (DataSheet_1.pdf, archived in source/supplementary/) |

## Author conclusion & recommendation
| Content | Location |
|---|---|
| BO finds good scheme parametrisations and outperforms random search | Abstract; Discussion p.10 |
| Optimal parameters are constraint-dependent -> "case by case" optimisation advisable (no universal rule of thumb) | Discussion p.11 ("Determining a general 'rule of thumb' ... may be difficult"); Abstract |
| Method is engine-agnostic (AlphaSimR / BreedingSchemeLanguage / breedSimulatR all applicable) | Discussion p.11 |
| Explicit "first proof of concept" limitations (4 simple parameters, no global-optimum guarantee, noisy objective, ~0.2% dropped runs, no GxE) | Discussion pp.11-12; Abstract |

## Digitization note
All numeric values above are REPORTED_EXACT (read directly from Tables 1-2 and the Results text). No values
were digitized from figure pixels: the optimisation-progress curves, PCA plots and parameter-distribution
plots (Figs 2-8) are inherently multi-run / multi-modal and carry no single tabulated value, so they are
archived for visual reference only (value_status NOT_AVAILABLE in candidate_results.csv for those items).
The paper reports no per-scenario objective-value means/SDs in numeric form — only the pairwise win-rates.

## Archived result figures
NOTE: because the paper's quantitative results are the two win-rate tables (already transcribed above) and the
remaining figures are diagnostic/graphical (progress curves, PCA, parameter densities) rather than
candidate-performance plots, NO result figure is copied into result_figures/ for this case (there is no
per-candidate outcome figure analogous to a genetic-gain-over-cycles plot). The full figure set is preserved
in source/supplementary/ (fpls-13-1050198-g001..g008 + DataSheet_1.pdf) for reviewer inspection.
