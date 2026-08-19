# Source manifest — MoBPS_Martin2024_merino_gs

## Bibliographic record
- **Title:** Genomic selection strategies for the German Merino sheep breeding programme – A simulation study
- **Authors:** Martin R., Pook T., Bennewitz J., Schmid M.
- **Journal:** Journal of Animal Breeding and Genetics (Zeitschrift für Tierzüchtung und Züchtungsbiologie)
- **Year / Volume / Pages:** 2025; 142(3): 251–262
- **DOI:** 10.1111/jbg.12897
- **PMID:** 39258528
- **PMCID:** PMC11975160
- **Open access:** Yes — **CC BY** (Europe PMC `isOpenAccess = Y`, `license = cc by`)
- **Dates:** received 29 Feb 2024; revised 24 Jul 2024; accepted 20 Aug 2024
- **Licensing status for this case:** Open Access (CC BY). No exception needed — full text, figures and supplementary material are redistributable with attribution.

## Simulation engine / methods
- **Engine:** MoBPS (Modular Breeding Program Simulator) **v1.11.06**, R package (Pook et al. 2020).
- **Breeding-value estimation:** single-step GBLUP (ssGBLUP) and pedigree BLUP, run via **MiXBLUP** for fast multi-trait evaluation (Vandenplas et al. 2022).
- **Data seed:** real 50K SNP genotypes from 785 German Merino animals; economics NOT modelled.

## Files in this source tree

### `source/`
| File | Bytes | Description |
|---|---|---|
| `paper.pdf` | 1,660,884 | Full article PDF (Europe PMC render, 12 pages). Authoritative source for all figures/tables (vector quality). |
| `source_manifest.md` | (this file) | Provenance record. |

### `source/supplementary/`
| File | Bytes | Description |
|---|---|---|
| `JBG-142-251-g001.jpg` / `.gif` | 79,984 / 3,748 | Supplementary raster of **Figure 2** (breeding scheme + cohort sizes). |
| `JBG-142-251-g002.jpg` / `.gif` | 58,299 / 2,768 | Supplementary raster of **Figure 4** (average heterozygosity vs cycle). |
| `JBG-142-251-g003.jpg` / `.gif` | 46,772 / 2,945 | Supplementary raster of **Figure 1** (simulation timeline). |
| `JBG-142-251-g004.jpg` / `.gif` | 57,255 / 2,746 | Supplementary raster of **Figure 3** (inbreeding level vs cycle). |
| `JBG-142-251-s001.docx` | 94,457 | Supporting Information **Data S1** — additional methods/materials. |
| `JBG-142-251-s002.R` | 23,251 | Supporting Information **Data S2** — the authors' MoBPS analysis R script (confirms MoBPS v1.11.06 + MiXBLUP). |

> **IMPORTANT — supplementary figure-number offset:** the publisher raster
> filenames are NOT in paper-figure order. Verified by visual content:
> `g003`=Figure 1, `g001`=Figure 2, `g004`=Figure 3, `g002`=Figure 4.
> (See `literature_reference/result_sources.md` for the full mapping and the
> resolution note.)

## Retrieval report
```json
{
  "pdf":  { "ok": true, "url": "https://europepmc.org/articles/PMC11975160?pdf=render", "bytes": 1660884 },
  "supp": { "ok": true, "n_files": 10,
            "files": ["JBG-142-251-g001.jpg","JBG-142-251-g001.gif",
                      "JBG-142-251-g002.jpg","JBG-142-251-g002.gif",
                      "JBG-142-251-g003.jpg","JBG-142-251-g003.gif",
                      "JBG-142-251-g004.jpg","JBG-142-251-g004.gif",
                      "JBG-142-251-s001.docx","JBG-142-251-s002.R"] },
  "code": { "ok": true, "note": "engine MoBPS public (CRAN/GitHub); paper analysis script = Data S2 (JBG-142-251-s002.R)" }
}
```
