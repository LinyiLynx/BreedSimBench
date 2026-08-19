# Source Manifest — MoBPS_Pook2025_maize_rapidcycle

## Bibliographic
- **Title:** Optimization of recurrent rapid cycle breeding in maize for sustained long-term genetic
  improvement via stochastic simulations
- **Authors:** Torsten Pook, Miriam L. Tost, Henner Simianer
- **Journal:** G3: Genes|Genomes|Genetics 15(7):jkaf100 (2025)
- **DOI:** 10.1093/g3journal/jkaf100
- **PMCID:** PMC12239619
- **License:** CC BY 4.0 (open access; Europe PMC `isOpenAccess = Y`, license `cc by`)
- **Simulation engine:** MoBPS v1.9.06 (Pook et al. 2020; via MoBPSweb, Pook et al. 2021a) +
  AlphaMate v0.2.0 (Gorjanc & Hickey 2018)

## Files in this source/ tree
| File | Description | Bytes |
|---|---|---|
| `paper.pdf` | Full published article (11 pp), Europe PMC render | 1,003,220 |
| `supplementary/jkaf100f1.jpg` / `.gif` | Fig. 1 — breeding-scheme diagram (used for model_input image_01.png) | — |
| `supplementary/jkaf100f2.jpg` / `.gif` | Fig. 2 — genetic gain across/per cycle (baseline) | — |
| `supplementary/jkaf100f3.jpg` / `.gif` | Fig. 3 — gain + diversity by phenotyping strategy | — |
| `supplementary/jkaf100f4.jpg` / `.gif` | Fig. 4 — gain vs external germplasm | — |
| `supplementary/jkaf100f5.jpg` / `.gif` | Fig. 5 — gain by AlphaMate angle | — |
| `supplementary/jkaf100f6.jpg` / `.gif` | Fig. 6 — gain by selected F2 lines/cycle | — |
| `supplementary/jkaf100f7.jpg` / `.gif` | Fig. 7 — gain by founder DH lines | — |

Figures 2–7 (result figures) were extracted to `../literature_reference/result_figures/`; Fig. 1
(scheme, method-only) was extracted to `../model_input/image_01.png`.

## Code / data availability
- **Simulation code:** MoBPS R package — https://github.com/tpook92/MoBPS (v1.9.06). Mating
  allocation via AlphaMate — https://github.com/AlphaGenes/alphamate (v0.2.0). The exact breeding
  program is provided as a MoBPSweb project in the article's Supplementary material.
- **Founder genotypes:** European maize landrace DH lines from Mayer et al. (2020) (public;
  processed per Pook 2019); trait model (heritabilities/correlations) from Hölker et al. (2019),
  MAZE pre-breeding project.
- **No paper-specific standalone results repository** beyond the MoBPSweb project file; automated
  fetch returned "no repo url provided" for a dedicated repo.

## Retrieval report (automated fetch)
```json
{
  "pdf":  {"ok": true, "url": "https://europepmc.org/articles/PMC12239619?pdf=render", "bytes": 1003220},
  "supp": {"ok": true, "files": ["jkaf100f1..f7 (.jpg + .gif), 14 files"]},
  "code": {"ok": false, "reason": "no dedicated repo url provided; engine code at github.com/tpook92/MoBPS + github.com/AlphaGenes/alphamate"}
}
```

## Licensing / usage note
Open access under CC BY 4.0 — the article text and figures may be redistributed with attribution.
This case is fully archivable (no non-OA exception needed). Result figures kept in the reviewer-only
`literature_reference/` package; only the method/scheme diagram (Fig. 1) appears in `model_input/`.
