# Source manifest — QMSim_Ansari2024_mating_architecture

## Publication

- **Title:** Genomic predictions under different genetic architectures are impacted by mating designs
- **Authors:** Sahar Ansari; Navid Ghavi Hossein-Zadeh; Abdol Ahad Shadparvar
- **Affiliation:** Department of Animal Science, Faculty of Agricultural Sciences, University of Guilan, Rasht, Iran
- **Journal:** Veterinary and Animal Science 2024; 25: 100373 (10 pp.)
- **DOI:** 10.1016/j.vas.2024.100373
- **PMCID:** PMC11260037
- **Open access / license:** Yes — CC BY (Europe PMC isOpenAccess = Y)

## Simulation engine

- **QMSim** (Sargolzaei & Schenkel 2009) — forward-in-time population and genome simulation.
- Marker-effect estimation / GEBV computed externally with a Bayesian whole-genome regression
  (BayesB-type) and ridge-regression BLUP (RR-BLUP); Mersenne-Twister RNG.

## Files in this `source/` tree

| File | Description | Size (bytes) |
|---|---|---|
| paper.pdf | Full text (Europe PMC rendered PDF) | 1121763 |
| supplementary/gr1.jpg, gr1.gif | Figure 1 image assets (bar chart: accuracy by mating design) | 30488 / 4356 |
| supplementary/gr2.jpg, gr2.gif | Figure 2 image assets (accuracy vs heritability) | 36042 / 3025 |
| supplementary/gr3.jpg, gr3.gif | Figure 3 image assets (accuracy vs marker density) | 34832 / 2982 |
| supplementary/gr4.jpg, gr4.gif | Figure 4 image assets (accuracy vs QTL number) | 25805 / 2535 |

**Figure asset mapping:** gr1 -> Fig 1, gr2 -> Fig 2, gr3 -> Fig 3, gr4 -> Fig 4 (direct, no
offset; confirmed by opening each image). `.gif` files are low-resolution thumbnails; `.jpg`
files are the higher-resolution versions. Case figures were rendered from the source and
autocropped at 300 DPI into `literature_reference/result_figures/`.

## Code availability

No public code repository was provided by the authors. The QMSim parameter files and the R
whole-genome-regression scripts are described in the Methods but are not archived. The QMSim
engine itself is publicly available.

## Retrieval report

```json
{
  "pdf":  { "ok": true,  "url": "https://europepmc.org/articles/PMC11260037?pdf=render", "bytes": 1121763 },
  "supp": { "ok": true,  "files": ["gr1.jpg","gr2.jpg","gr3.jpg","gr4.jpg","gr1.gif","gr2.gif","gr3.gif","gr4.gif"] },
  "code": { "ok": false, "reason": "no repository URL provided by authors" }
}
```

## Case build notes

- Decision task, factor levels, simulation design, and metric *definitions* were placed in the
  leak-free model-input package (`model_input/`). No design-only schematic exists in the paper,
  so `model_input/` contains **no image**.
- All numeric results (Tables 1-5), the ranking, the recommendation, and all four results figures
  are held reviewer-only in `literature_reference/`.
- Four source table cells with a printed missing-decimal typo were recovered with high confidence
  and flagged in `literature_reference/candidate_results.csv` (`notes` column) and in
  `result_sources.md`.
