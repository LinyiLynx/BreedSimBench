# Input sources — breedSimulatR_Diot2023_bayesian_budget (Model Input package)

This documents where each element of the model-input package came from in the source paper.
All items are methods/design material only; no results, rankings, winning-method statements,
or author recommendations are included in the model-input package.

| Model-input file | Source location in paper | Notes |
|---|---|---|
| prompt.txt | Synthesised from Abstract (Background/Methods sentences only), Introduction, and "Materials and Methods" (pp. 2-6) | Decision framing (two optimisers; four free parameters under five constraints) + 8-scenario grid + objective function. The abstract's "Results" and "Discussion" sentences (which state the head-to-head outcome) were NOT used. |
| context.txt §1 (engine) | Methods 2.3.5 "Implementation, datasets, and simulation parameters", p. 6 | Verbatim: breedSimulatR + mlrMBO, R 4.0.2, GitHub repo. |
| context.txt §2 (optimisation problem) | Methods 2.1 "Optimisation problem", pp. 2-3 | Verbatim: parameter vector X, fixed vs optimised split, objective u = f(x)+eps. Design, not results. |
| context.txt §3 (Bayesian opt) | Methods 2.2 "Bayesian optimisation", pp. 3-4 | Verbatim: GP kernel, EI + constant-liar, filtertol = 1e-3, niter stopping. |
| context.txt §4 (random opt) | Methods 2.2, p. 4 | Verbatim baseline definition. |
| context.txt §5 (evaluation protocol) | Methods 2.2.1 + 2.4.3, pp. 4, 6-7 | Verbatim: n_evaluation re-simulations; batch1 (16 x niter=50 x q=8, n_eval=32) and batch2 (1024 x niter=15 x q=2, n_eval=1); compute hardware. These are experimental-design counts, not results. |
| context.txt §6 (breeding sim) | Methods 2.3.1 + Figure 1, pp. 4-5 | Verbatim per-cycle procedure (phenotype/predict/select/cross). |
| context.txt §7 (phenotype model) | Methods 2.3.2, p. 5 | Verbatim ysr = Gs b + esr. |
| context.txt §8 (gamete model) | Methods 2.3.3, p. 5 | Verbatim crossover / gamete sampling. |
| context.txt §9 (parameter derivation) | Methods 2.3.4, pp. 5-6 | Verbatim nPt / nSt / nnewt derivation from optimised parameters + budget. |
| context.txt §10 (genetic architecture) | Methods 2.4.1 "Simulation setup", pp. 6-7 | Verbatim: soybean mini-core, nsnp=3000, nqtn=1000, effect distribution, heritability formula, H2_0 in {0.3,0.7}. |
| context.txt §11 (constraint scenarios) | Methods 2.4.2 "Constraint parameters", p. 7 | Verbatim: ngen in {5,10}; Cp=1; two budgets 200xngen, 600xngen; 8 scenarios a-h. |
| optimization_task.json | Machine-readable encoding of the above design | Candidate levels + protocol kept as strings/definitions; no answers. |
| image_01.png | Figure 1, p. 4 ("A simple flowchart of the breeding simulation algorithm") | Rendered from the PDF at 300 DPI, cropped to the flowchart (caption excluded). Process-flow diagram only (phenotype -> predict -> select -> cross loop); QC-verified leak-free. |

## Provenance / retrieval
- OA PDF: Europe PMC render, PMC9875003, CC BY. DOI 10.3389/fpls.2022.1050198.
- Supplementary: figure JPG/GIF renders + DataSheet_1.pdf archived under source/supplementary/.
- Code: authors' GitHub repo https://github.com/ut-biomet/bayesianOptimizationForBreeding
  (full R code + renv.lock); simulator package https://github.com/ut-biomet/breedSimulatR
  (recorded in source/code/repo_link.txt).

## Deliberately withheld from model input (available in literature_reference/)
- Which optimisation method the authors found to be better, and by how much (the head-to-head
  outcome across the eight scenarios).
- All numeric results: the per-scenario proportions of paired comparisons won by either method,
  the best/worst scenarios for the model-based optimiser, and the shapes of the optimised-parameter
  distributions.
- The authors' conclusions about whether a single constraint-independent rule of thumb exists and
  their "case-by-case" recommendation.
