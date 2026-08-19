# Source manifest — ADAM_Tessema2020_wheat_gs

## Publication

- **Title:** Strategies Using Genomic Selection to Increase Genetic Gain in Breeding Programs for Wheat
- **Authors:** Biructawit Bekele Tessema; Huiming Liu; Anders Christian Sørensen; Jeppe Reitan Andersen; Just Jensen
- **Affiliations:** Center for Quantitative Genetics and Genomics, Aarhus University, Tjele, Denmark; Nordic Seed A/S, Odder, Denmark
- **Journal:** Frontiers in Genetics 2020; 11: 578123 (12 pp.)
- **DOI:** 10.3389/fgene.2020.578123
- **PMCID:** PMC7748061
- **Open access / license:** Yes — CC BY 4.0 (Europe PMC isOpenAccess = Y)

## Simulation engine

- **ADAM** (Liu et al., 2019) — stochastic simulation tool for pedigree/population breeding-program
  simulation. Simulates overlapping annual breeding cycles with QTL/marker genotypes, phenotypes,
  true and (genomic) estimated breeding values, and stage-wise truncation selection.
- Genomic breeding values estimated with a genome-wide marker model; plotting/summary in R.

## Files in this `source/` tree

| File | Description | Size (bytes) |
|---|---|---|
| paper.pdf | Full text (Europe PMC rendered PDF) | 1845250 |
| supplementary/fgene-11-578123-g001.jpg / .gif | Figure 1 assets (program-structure timeline) | 68817 / 13557 |
| supplementary/fgene-11-578123-g002.jpg / .gif | Figure 2 assets (PS vs GS breeding scheme) | 122217 / 16228 |
| supplementary/fgene-11-578123-g003.jpg / .gif | Figure 3 assets (genetic gain over time — RESULT) | 122714 / 14180 |
| supplementary/fgene-11-578123-g004.jpg / .gif | Figure 4 assets (genetic variance per cycle — RESULT) | 146953 / 11791 |
| supplementary/fgene-11-578123-g005.jpg / .gif | Figure 5 assets (genetic variance over 25 yr — RESULT) | 82750 / 10591 |

**Figure asset mapping:** g001->Fig1, g002->Fig2, g003->Fig3, g004->Fig4, g005->Fig5 (direct, no
offset). `.gif` are low-res thumbnails; `.jpg` are higher-resolution. Case figures were rendered
directly from `paper.pdf` and autocropped at 300 DPI.

## Code availability

No public code repository was provided by the authors. The ADAM simulator (Liu et al., 2019) is
described in a companion methods paper; the specific parameter files are not archived.

## Retrieval report

```json
{
  "pdf":  { "ok": true,  "url": "https://europepmc.org/articles/PMC7748061?pdf=render", "bytes": 1845250 },
  "supp": { "ok": true,  "files": ["g001.jpg","g001.gif","g002.jpg","g002.gif","g003.jpg","g003.gif","g004.jpg","g004.gif","g005.jpg","g005.gif"] },
  "code": { "ok": false, "reason": "no repository URL provided by authors" }
}
```

## Case build notes

- Decision task (PS vs GS), the secondary PYT-AYT correlation factor, trait architecture, program
  structure, and metric *definitions* are in the leak-free `model_input/`.
- **This case DOES include model-input images:** Figures 1 and 2 are pure design schematics
  (program timeline; PS/GS breeding scheme) with no result values, so they are placed in
  `model_input/input_images/`.
- All numeric results (Table 1), the ~3-fold-gain finding, the accuracy comparison, the
  genetic-variance trade-off, and Figures 3-5 are held reviewer-only in `literature_reference/`.
- Table 1 column order is `Delta_G(PS) | Delta_G(GS) | SD(GS) | SD(PS)` (verified against the
  Results text); recorded in `result_sources.md` to avoid a gain-vs-SD misread.
