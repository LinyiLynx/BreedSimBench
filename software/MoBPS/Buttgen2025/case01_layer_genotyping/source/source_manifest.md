# Source Manifest — MoBPS_Buttgen2025_layer_genotyping

## Bibliographic record

- **Title:** Analysis of different genotyping and selection strategies in laying hen breeding programs
- **Authors:** Lisa Büttgen, Henner Simianer, Torsten Pook
- **Journal:** Genetics Selection Evolution (2025) 57:18
- **DOI:** 10.1186/s12711-025-00948-4
- **PMCID:** PMC11974122
- **Received:** 16 June 2023 · **Accepted:** 11 January 2025
- **Simulation engine:** MoBPS (Modular Breeding Program Simulator) via MoBPSweb; optiSel for OCS

## Licensing

- **License:** Creative Commons Attribution 4.0 International (**CC BY 4.0**) — **Open Access**.
- **EuropePMC isOpenAccess:** Y (license: cc by).
- **Status:** OA — archived in full (article PDF + all publisher supplementary files). No usage
  exception required. Reuse permitted with attribution.

## Files in this `source/` tree

| File | Description |
|---|---|
| `paper.pdf` | Full article, 15 pages (1,593,986 bytes). Retrieved from EuropePMC PDF render for PMC11974122. |
| `supplementary/12711_2025_948_Fig1_HTML.jpg` / `.gif` | Figure 1 — breeding scheme, 63-wk and halved 31.5-wk generation intervals (scheme diagram). |
| `supplementary/12711_2025_948_Fig2_HTML.jpg` / `.gif` | Figure 2 — two-time-shifted-subpopulation scheme (male-only interval shortening). |
| `supplementary/12711_2025_948_Fig3_HTML.jpg` / `.gif` | Figure 3 — ΔG vs ΔF, female selection method × genotyping (result boxplot). |
| `supplementary/12711_2025_948_Fig4_HTML.jpg` / `.gif` | Figure 4 — ΔG vs ΔF, generation-interval structure (result boxplot). |
| `supplementary/12711_2025_948_Fig5_HTML.jpg` / `.gif` | Figure 5 — ΔG vs ΔF, pedigree vs genomic female selection (result boxplot). |
| `supplementary/12711_2025_948_Fig6_HTML.jpg` / `.gif` | Figure 6 — ΔG vs ΔF, optimum-contribution selection (result boxplot). |
| `supplementary/12711_2025_948_MOESM1_ESM.zip` | **Additional file 1** — MoBPSweb JSON input files S1-S18 (one per simulated scenario; enter at www.mobps.de to reproduce). |
| `supplementary/12711_2025_948_MOESM2_ESM.pdf` | **Additional file 2 — Table S1** — p-values of the two-sample t-test between true breeding values of all scenarios. |

## Figure routing (leak control)

- **model_input/** (structure only): Fig. 1 → `image_01.png`; Fig. 2 → `image_02.png`.
- **literature_reference/result_figures/** (outcomes, reviewer-only): Fig. 3 → `figure_03_*`;
  Fig. 4 → `figure_04_*`; Fig. 5 → `figure_05_*`; Fig. 6 → `figure_06_*`.

## Code / reproducibility

- **Engine:** MoBPS — https://github.com/tpook92/MoBPS (open source, R package).
- **Web interface:** MoBPSweb — www.mobps.de (scenario JSON files run here).
- **OCS:** optiSel R package (Wellmann 2019), available on CRAN.
- No dedicated per-paper analysis-code repository; the 18 scenario JSON files (Additional file 1)
  plus the engine are sufficient to reproduce the simulations. Retrieval reported no separate repo URL.

## Retrieval report

```json
{
  "pdf": {"ok": true, "url": "https://europepmc.org/articles/PMC11974122?pdf=render", "bytes": 1593986},
  "supp": {"ok": true, "n_files": 14, "includes": ["Fig1-6 HTML jpg+gif", "MOESM1_ESM.zip (S1-S18 JSON)", "MOESM2_ESM.pdf (Table S1 p-values)"]},
  "code": {"ok": true, "engine_repo": "https://github.com/tpook92/MoBPS", "web": "www.mobps.de", "ocs": "optiSel (CRAN)"}
}
```
