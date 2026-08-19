# Source manifest — breedSimulatR_Diot2023_bayesian_budget

- Title: Bayesian optimisation for breeding schemes
- Authors: Julien Diot, Hiroyoshi Iwata
- Journal: Frontiers in Plant Science 13:1050198 (published 2023-01-11)
- DOI: 10.3389/fpls.2022.1050198
- PMCID: PMC9875003
- License: CC BY (open access) — EPMC isOpenAccess = Y
- Simulation engine: **breedSimulatR** (Diot & Iwata 2020, the authors' own R package).
  Bayesian-optimisation layer: **mlrMBO** (Bischl et al. 2017), R.
- NOTE: this case was initially queued under AlphaSimR (heuristic misclassification
  in the Stage-A pool). Full-text methods (section 2.3.5) confirm the simulator is
  breedSimulatR, not AlphaSimR. Re-classified to a dedicated breedSimulatR engine
  folder on 2026-07-22 with explicit user approval. A companion AlphaSimR paper on the
  same optimisation topic (Jannink et al. 2023, agriRxiv) is built as a separate case
  (AlphaSimR_Jannink2023_bayesian_budget) to give a same-method / two-engine contrast pair.

## Retrieval report

```json
{
  "pdf":  {"ok": true, "url": "https://europepmc.org/articles/PMC9875003?pdf=render", "bytes": 6021626},
  "supp": {"ok": true, "n_files": 17, "note": "figure JPG/GIF renders + DataSheet_1.pdf (supplementary methods/figures)"},
  "code": {"ok": true, "repo": "https://github.com/ut-biomet/bayesianOptimizationForBreeding",
            "note": "author GitHub repo with full R code + renv.lock; breedSimulatR = https://github.com/ut-biomet/breedSimulatR"}
}
```
