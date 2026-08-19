# Source manifest — AlphaSimR_Sabadin2021_gsscheme_tsupdate

**Paper:** Sabadin F., DoVale J.C., Platten J.D., Fritsche-Neto R. (2022).
"Optimizing self-pollinated crop breeding employing genomic selection: From
schemes to updating training sets." *Frontiers in Plant Science* 13:935885.
**DOI:** 10.3389/fpls.2022.935885  **PMCID:** PMC9583387
**License:** Open access, CC BY 4.0 (Frontiers). Full PDF redistributable.
**Simulation software:** AlphaSimR.

## Files in this `source/` folder

| Path | Description | Provenance |
|------|-------------|------------|
| `paper.pdf` | Full open-access article (12 pages) | Downloaded from Frontiers OA (fpls.2022.935885) |
| `supplementary/DataSheet_1.pdf` | Supplementary Data Sheet 1 — the complete AlphaSimR R scripts (28 pages) with all parameters and `set.seed(29121983)` | Frontiers supplementary material |
| `supplementary/fpls-13-935885-g001.jpg` | Publisher figure 1 (breeding-scheme diagram) | Publisher figure file; low-res (~694×448); backup only |
| `supplementary/fpls-13-935885-g002.jpg` | Publisher figure 2 | Publisher figure file; backup only |
| `supplementary/fpls-13-935885-g003.jpg` | Publisher figure 3 (10-yr genetic gains) | Publisher figure file; backup only |
| `supplementary/fpls-13-935885-g004.jpg` | Publisher figure 4 (TS-update PA) | Publisher figure file; backup only |
| `supplementary/fpls-13-935885-g005.jpg` | Publisher figure 5 (TS-size PA) | Publisher figure file; backup only |
| `code/AlphaSimR_scripts_DataSheet_1.pdf` | Copy of the AlphaSimR R code (same as supplementary DataSheet_1) placed under `code/` for convenience | Copy of supplementary |

## Notes
- The publisher figure JPGs are low-resolution (~694×448 px). For legible
  figures the packages use high-DPI page renders of `paper.pdf` instead (see
  `model_input/image_01.jpg` and `literature_reference/result_figures/`); the
  JPGs are retained only as originals/backup.
- The R code is the authoritative source for exact numeric parameters and the
  single random seed; the article text gives the conceptual design and figures.
- No external data files are required to reproduce the study — the historical
  population is simulated in-code (MaCS coalescent). Genome/chromosome sizes are
  cited from Li et al. (2008) and the SNP panel from the IRRI 1k-RiCA / Arbelaez
  et al. (2019) panel; both are described in Methods.

## How to re-fetch (for provenance)
- Article + PDF: Frontiers, https://www.frontiersin.org/articles/10.3389/fpls.2022.935885/full
- OA record: Europe PMC, PMCID PMC9583387
  (`https://www.ebi.ac.uk/europepmc/webservices/rest/PMC9583387/fullTextXML` for
  clean full text; `.../PMC9583387/supplementaryFiles` for the supplementary ZIP).
