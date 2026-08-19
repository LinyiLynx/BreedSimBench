# Source manifest — ADAM_Liu2019_resource_demo

## Citation
Liu H, Tessema BB, Jensen J, Cericola F, Andersen JR, Sørensen AC. **ADAM-Plant: A Software for
Stochastic Simulations of Plant Breeding From Molecular to Phenotypic Level and From Simple
Selection to Complex Speed Breeding Programs.** *Frontiers in Plant Science.* 2019;9:1926.

- **DOI:** 10.3389/fpls.2018.01926
- **PMCID:** PMC6333911
- **Journal:** Frontiers in Plant Science, Vol. 9, Article 1926 (published 09 January 2019)
- **Simulation engine:** ADAM-Plant (this paper is the software description)
- **Open access:** Yes — Europe PMC `isOpenAccess = Y`; license **CC BY 4.0** (Creative Commons
  Attribution). Text and figures reproduced/derived here under that license with attribution.
- **Affiliations:** (1) Center for Quantitative Genetics and Genomics, Dept. of Molecular Biology
  and Genetics, Aarhus University, Denmark; (2) Rijk Zwaan, De Lier, Netherlands; (3) Nordic Seed,
  Odder, Denmark.

## Files on disk (`source/`)

| File | Bytes | Description |
|---|---|---|
| `paper.pdf` | 1,469,451 | Full open-access article PDF (Europe PMC render). |
| `supplementary/fpls-09-01926-g001.jpg` / `.gif` | 111,383 / 10,517 | Figure 1 — ADAM-Plant software architecture / data flow. |
| `supplementary/fpls-09-01926-g002.jpg` / `.gif` | 56,481 / 10,774 | Figure 2 — program structure, parallel annual cycles. |
| `supplementary/fpls-09-01926-g003.jpg` / `.gif` | 55,051 / 8,814 | Figure 3 — speed-breeding program structure. |
| `supplementary/fpls-09-01926-g004.jpg` / `.gif` | 121,994 / 16,376 | Figure 4 — one cycle, phenotypic selection. |
| `supplementary/fpls-09-01926-g005.jpg` / `.gif` | 121,934 / 17,255 | Figure 5 — average YA breeding value, PS (RESULT). |
| `supplementary/fpls-09-01926-g006.jpg` / `.gif` | 63,591 / 10,969 | Figure 6 — one cycle, genomic selection. |
| `supplementary/fpls-09-01926-g007.jpg` / `.gif` | 98,534 / 13,456 | Figure 7 — average YA breeding value, PS vs GS (RESULT). |
| `supplementary/fpls-09-01926-g008.jpg` / `.gif` | 69,017 / 11,397 | Figure 8 — average YA breeding value, PS vs GS vs SPB (RESULT). |

All 8 source figures are present as JPEG + GIF pairs (16 files). Figures used in the case were
re-rendered from `paper.pdf` at 300 DPI and autocropped (see `literature_reference/result_sources.md`
for the figure disposition: Figs 2/3/4/6 → model_input design schematics; Figs 5/7/8 → reviewer-only
result figures; Fig 1 excluded as generic software documentation).

## Data / result source
- All quantitative results derive from **Table 1** (rate of genetic gain over generations 11–25 and
  genetic variance at generation 25 for YA) and the Results/Discussion text. Table 1 is transcribed
  in `literature_reference/candidate_results.csv` (24 rows, all `REPORTED_EXACT`).

## Code availability
- No public repository of the study-specific ADAM-Plant parameter/configuration files is provided.
  The ADAM-Plant engine is described in this paper; the animal predecessor ADAM is Pedersen et al.
  (2009), Livest. Sci. 121:343–344.

## Retrieval report
```json
{
  "pdf":  {"ok": true, "url": "https://europepmc.org/articles/PMC6333911?pdf=render", "bytes": 1469451},
  "supp": {"ok": true, "n_files": 16, "figures": "g001-g008 (jpg+gif each)"},
  "code": {"ok": false, "reason": "no study-specific repository provided in article"},
  "license": "CC BY 4.0", "open_access": true
}
```
