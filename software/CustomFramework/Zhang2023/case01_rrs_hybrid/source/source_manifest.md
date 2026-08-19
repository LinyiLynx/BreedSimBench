# Source manifest — CustomFramework_Zhang2023_rrs_hybrid

## Citation
Zhang Z, Wang L. **A simulation framework for reciprocal recurrent selection-based hybrid breeding
under transparent and opaque simulators.** *Frontiers in Plant Science.* 2023;14:1174168.

- **DOI:** 10.3389/fpls.2023.1174168
- **PMCID:** PMC10333587
- **Journal:** Frontiers in Plant Science, Vol. 14, Article 1174168 (2023)
- **Simulation engine:** Custom, unnamed modular stochastic RRS hybrid-breeding simulation framework
  coded by the authors for this study. Filed under the `CustomFramework` engine bucket.
- **Open access:** Yes — Europe PMC `isOpenAccess = Y`; license **CC BY 4.0** (Creative Commons
  Attribution). Text and figures reproduced/derived here under that license with attribution.
- **Affiliation:** Department of Agronomy, Iowa State University, Ames, IA, USA.

> **Engine-correction note (misfiling trap).** The build-queue label originally read **simuPOP**.
> This is incorrect: the paper does **not** use or mention simuPOP (0 occurrences). The authors
> built and coded their **own unnamed modular simulation framework** (simulation modules: heterotic
> separation, meiosis, genotyping, phenotyping; decision modules: genomic prediction, genomic
> selection with mating strategy and combining-ability criterion), with no third-party engine and
> no released tool name or repository. AlphaSim/AlphaSimR and simuPOP-adjacent names that appear in
> the paper are part of the *literature-review* discussion of prior simulators, not the engine used.
> The case was therefore relocated to `CustomFramework/`; a `MOVED_README.md` was left in the old
> `simuPOP/` path and the queue case-ID and engine field were both updated to `CustomFramework`.

## Files on disk (`source/`)

| File | Bytes | Description |
|---|---|---|
| `paper.pdf` | 16,643,823 | Full open-access article PDF (Europe PMC render). |
| `supplementary/fpls-14-1174168-g001.jpg` / `.gif` | 105,281 / 11,403 | Figure 1 — RRS workflow (design schematic → model_input). |
| `supplementary/fpls-14-1174168-g002.jpg` / `.gif` | 107,407 / 9,579 | Figure 2 — assumed ground-truth **additive**-effect architecture (design/setup → model_input). |
| `supplementary/fpls-14-1174168-g003.jpg` / `.gif` | 116,347 / 10,812 | Figure 3 — assumed ground-truth **dominant**-effect architecture (design/setup → model_input). |
| `supplementary/fpls-14-1174168-g004.jpg` / `.gif` | 131,563 / 11,158 | Figure 4 — GEBV trajectories, transparent simulator, exp 1–12 (RESULT → reviewer-only). |
| `supplementary/fpls-14-1174168-g005.jpg` / `.gif` | 128,974 / 10,913 | Figure 5 — GEBV trajectories, opaque simulator, exp 13–24 (RESULT → reviewer-only). |
| `supplementary/fpls-14-1174168-g006.jpg` / `.gif` | 119,298 / 10,148 | Figure 6 — genetic gain of hybrid progeny C, predictor comparison (RESULT → reviewer-only). |
| `supplementary/fpls-14-1174168-g007.jpg` / `.gif` | 92,420 / 10,459 | Figure 7 — heritability sensitivity, Bayesian predictor (RESULT → reviewer-only). |
| `supplementary/fpls-14-1174168-g008.jpg` / `.gif` | 93,306 / 10,322 | Figure 8 — heritability sensitivity, phenotypic predictor (RESULT → reviewer-only). |

All 8 source figures are present as JPEG + GIF pairs (16 files). The case used the publisher JPEGs
from `source/supplementary/` directly (renamed into `model_input/input_images/` and
`literature_reference/result_figures/`); see `literature_reference/result_sources.md` for the figure
disposition (Figs 1/2/3 → model_input design/setup schematics; Figs 4–8 → reviewer-only result
figures).

## Data / result source
- Results are reported as **GEBV / genetic-gain trajectories in Figures 4–8** and as qualitative
  rankings/interactions in the Results (§3.2) and Conclusions (§4) text. **No numeric results table**
  of genetic gains exists in the paper. Table 1 gives only the marker-count experimental setting
  (transparent 1,000 for both phenotyping and decision; opaque 10,000 phenotyping / 1,000 decision),
  which is a *design* setting and is transcribed in `literature_reference/candidate_results.csv`
  (1 REPORTED_EXACT row labelled "DESIGN not result"; remaining 11 rows are NOT_AVAILABLE qualitative
  pointers to the exact figures/sections).

## Code availability
- **None released.** The simulation framework was coded by the authors specifically for this study;
  no public repository, tool name, or configuration files are provided. The Bayesian predictor uses
  the BayesA model via the R package **BGLR**.

## Retrieval report
```json
{
  "pdf":  {"ok": true, "url": "https://europepmc.org/articles/PMC10333587?pdf=render", "bytes": 16643823},
  "supp": {"ok": true, "n_files": 16, "figures": "g001-g008 (jpg+gif each)"},
  "code": {"ok": false, "reason": "no repository / tool name provided; bespoke author-coded framework"},
  "license": "CC BY 4.0", "open_access": true
}
```
