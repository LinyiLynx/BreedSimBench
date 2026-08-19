# Result Sources — MoBPS_Hassanpour2023_kernel_opt (REVIEWER-ONLY, Part B)

Maps every reported result in this reviewer package to its exact location in the source paper.
Source: Hassanpour A., Geibel J., Simianer H., Pook T. (2023). *Optimization of breeding program
design through stochastic simulation with kernel regression.* G3 13(12):jkad217.
DOI 10.1093/g3journal/jkad217. PMC10700053. CC BY. (11-page article PDF on disk at `source/paper.pdf`;
supplementary figures f1–f4 in `source/supplementary/`.)

## Composite optimum (target m = g − 50·f)
| Result | Value | Location |
|---|---|---|
| Initial full-space optimum (60,000 sims, 27×600 grid) | (x1,x2,x3) = (2377, 163, 18); m = 107.1139 | Results, p6 (text) + Fig 2d |
| First-iteration local optima (3 total) | (2377,163,18)→107.1139; (2375,166,15)→107.1073; (2362,184,20)→107.0834 | Results, p6–7 (text) + Fig 3a |
| Second-iteration optimum (+50,000 sims, 9×130 grid) | (2364, 181, 19); m = 107.1205 | Results, p7 (text) + Fig 3b |
| **Third/final iteration optimum (+12,000 sims, 6×80 grid)** | **(2368, 175, 19); m = 107.1399 (stabilized)** | Results, p7 (text) + Fig 3c |

## Corner (single-objective) optima
| Result | Value | Location |
|---|---|---|
| Genetic-gain-only optimum | (2425, 100, 3); realized genetic gain g = 12.2 | Results, p6 (text) + Fig 2a |
| Minimum-kinship optimum | (2425, 100, 30); realized inbreeding coefficient f = 0.022 | Results, p6 (text) + Fig 2b |

## Number-of-simulations robustness (share of runs with optimum in final window 130≤x2≤210, 15≤x3≤21)
| Simulations | Share | Location |
|---|---|---|
| 1,000 | 18% in window; 21% land in a corner (100≤x2≤150) | Results, p7 (text) + Fig 4a |
| 10,000 | 33% | Results, p7 (text) + Fig 4b |
| 20,000 | 41% | Results, p7 (text) + Fig 4c |
| 60,000 | 56% | Results, p7 (text) + Fig 4d |

## Method / setup values (also appear in model_input, listed here for completeness)
| Item | Value | Location |
|---|---|---|
| Budget constraint | `4,000·x1 + 3,000·x2 − 10,000,000 ≤ 0`; 10M €/yr; 3,000 €/bull, 4,000 €/cow | Methods "Step 1", p4 |
| Variable bounds | 100 ≤ x2 ≤ 700; 3 ≤ x3 ≤ 30; x1 from remaining budget | Methods "Step 1", p4 |
| Target function | m = g − 50·f; g via get.bv(), f via kinship.emp.fast(), after 15 yr | Methods "Step 2", p3–4 |
| Samples / grids | 60,000 sampled; 27×600 → 9×130 → 6×80 | Methods/Results, p4–7 |
| Smoothing | Nadaraya–Watson kernel; bandwidths (h2,h3) = (30,1)→(15,0.5)→(7.5,0.25), h_f = h_g/3 | Fig 2/3 captions, p5–6 |
| Algorithm comparison | GA/DEoptim/GenSA/optimr on interpolation vs kernel surfaces; Suppl. Table S2 | Results, p7 + Suppl. |
| Compute footprint | ~19 min & 5 GB RAM per simulation, single core (Intel Xeon 2.3 GHz), MoBPS v1.10.40 | Methods, p4 |

## Figures reproduced in this package
| File | Source | Content |
|---|---|---|
| `result_figures/figure_02_nadaraya_watson_surfaces.png` | Fig 2 (supplementary `jkad217f2.jpg`) | ĝ / f̂ / composite (linear) / composite (kernel) surfaces |
| `result_figures/figure_03_composite_contour_iterations.png` | Fig 3 (supplementary `jkad217f3.jpg`) | composite contour over 3 refinement iterations, optimum dots |
| `result_figures/figure_04_optimum_estimates_by_simcount.png` | Fig 4 (supplementary `jkad217f4.jpg`) | density of estimated optima at 1k/10k/20k/60k simulations |
| (`model_input/image_01.png`) | Fig 1 (supplementary `jkad217f1.jpg`) | procedure/workflow diagram — METHOD ONLY, kept in model_input |

## Code / data availability
No public code repository was released for this article (the automated fetch returned "no repo url
provided"). The methods rely on the MoBPS R package (Pook et al. 2020, 2022) plus standard R
optimization packages (GA, DEoptim, GenSA, optimr) and the `interp` package for linear interpolation.
Supplementary Tables S1–S2 accompany the article.
