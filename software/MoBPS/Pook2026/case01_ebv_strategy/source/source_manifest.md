# Source manifest — MoBPS_Pook2026_ebv_strategy

## Publication
- **Title:** Strategies to improve on selection based on estimated breeding values
- **Authors:** Torsten Pook, Azadeh Hassanpour, Tobias A. Niehoff, Mario P. L. Calus
- **Journal:** Genetics Selection Evolution (2026) 58:13
- **DOI:** 10.1186/s12711-026-01034-z
- **PMCID:** PMC12922190
- **Received:** 12 January 2025 — **Accepted:** 23 January 2026
- **Pages:** 18

## License — OPEN ACCESS
- **CC BY 4.0** (Creative Commons Attribution 4.0 International).
- Published by BioMed Central (Springer Nature). Text, tables and figures may be reused
  with attribution. Archiving the PDF, figures and supplementary files here is permitted.
- **Competing-interest note:** the authors declare a competing interest — TP and AH are
  inventors on patent applications EP24164947.4 and EP24188636.5 covering the evolutionary
  algorithm (applicants: BASF Agricultural Solutions Seed US LLC and Georg-August
  Universität Göttingen). This does not affect the CC BY licensing of the article.

## Files in this source/ tree

### Main article
- `paper.pdf` — full published article, 18 pages (CC BY).

### supplementary/ (publisher Additional Files + figure renditions)
Figure renditions (publisher HTML assets, embedded raster):
- `12711_2026_1034_Fig1_HTML.jpg/.gif` … `12711_2026_1034_Fig10_HTML.jpg/.gif`
  — Figures 1–10 (web-resolution JPG + thumbnail GIF).

Additional Files (supplementary materials):
- `12711_2026_1034_MOESM1_ESM.csv` … `MOESM6_ESM.csv` — Additional Files 1–6:
  per-generation data (genetic gain, inbreeding levels, share of SNPs fixed, share of
  QTL fixed, share of QTL fixed for the beneficial allele) for all scenarios.
- `12711_2026_1034_MOESM7_ESM.png` … `MOESM14_ESM.png` — Additional Files 7–14:
  supplementary Figures S1–S8 (allele-weighting with known effects; kinship-in-index;
  avoiding matings by expected inbreeding / by expected kinship; MSV with extended
  training; evolutionary-algorithm parameter trajectories for the long- and short-term
  target functions; OCS vs kinship-in-index comparison).
- `12711_2026_1034_MOESM15_ESM.r` — Additional File 15: MoBPS R script simulating the
  breeding-program designs.
- `12711_2026_1034_MOESM16_ESM.r` — Additional File 16: R script for analysing outcomes
  and generating the plots.

## Code / data availability (from the article)
- **MoBPS:** https://github.com/tpook92/MoBPS
- **Evolutionary optimisation pipeline:** https://github.com/AHassanpour88/Evolutionary_Snakemake
- No experimental datasets were generated or analysed (simulation study); the per-
  generation simulation outputs are provided as Additional Files 1–6.

## Provenance / retrieval
- Retrieved from PubMed Central (PMC12922190) / BMC as the open-access version of record.
- Archived here for reviewer verification of the literature-reference package. Result
  figures used for review (`literature_reference/result_figures/figure_02..figure_10`)
  were extracted from the embedded-raster supplementary JPGs above and autocropped; they
  are legible web-resolution review copies, with the vector originals in `paper.pdf`.
