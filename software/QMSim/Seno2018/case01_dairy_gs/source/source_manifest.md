# Source manifest — QMSim_Seno2018_dairy_gs

## Publication
- **Title:** Genomic selection in dairy cattle simulated populations
- **Authors:** L. de Oliveira Seno, D. G. F. Guidolin, R. R. Aspilcueta-Borquis, G. B. do Nascimento, T. B. R. da Silva, H. N. de Oliveira, D. P. Munari
- **Journal:** Journal of Dairy Research (2018) 85: 125-132
- **DOI:** 10.1017/S0022029918000304
- **Published:** 22 May 2018 (received 8 May 2017; accepted 5 Apr 2018)
- **Simulation engine:** QMSim (Sargolzaei & Schenkel, 2009) + Fortran 90 selection helper + spreadsheet economic model

## Open-access status and copy provenance
- **EPMC isOpenAccess:** N (no PMCID; the publisher version behind Cambridge paywall).
- **Copy archived here:** GREEN open-access repository copy obtained from the **UNESP institutional
  repository** (Universidade Estadual Paulista), handle **11449/166258**.
  - Bitstream: `https://repositorio.unesp.br/server/api/core/bitstreams/79ba6cfe-fba9-43e4-bc65-04171301b3da/content`
  - Repository access status (DSpace REST `accessStatus`): **`open.access`**, `embargoDate: null`.
  - `dc.rights.accessRights`: **"Acesso aberto"** (Open Access).
  - `dcterms.rightsHolder`: **Cambridge University Press**; `dcterms.license` points to the Cambridge
    terms page. This is the publisher-final PDF (paginated 125-132) deposited under the university's
    open-access policy — i.e. openly and legally accessible, but NOT under a Creative Commons license.
- **OA-constraint note:** This case satisfies the "openly accessible copy on file" requirement via a green
  OA institutional-repository deposit with verified `open.access` status. It differs from CC-licensed cases
  in that reuse rights remain with Cambridge University Press; archived here for reviewer verification only.

## Files on disk
| File | Bytes | Description |
|---|---|---|
| paper.pdf | 228316 | Full text, 9 pages (J. Dairy Research 85:125-132), UNESP OA copy. |
| source_manifest.md | (this file) | Provenance and licensing. |

## Figures (all RESULTS; rendered into reviewer package)
- Fig. 1 (p.129) True breeding value (TBV) over 25 years per strategy -> `literature_reference/result_figures/figure_01_true_genetic_value_TBV.png`
- Fig. 2 (p.130) Mean inbreeding coefficient F over 25 years -> `figure_02_mean_inbreeding_coefficient_F.png`
- Fig. 3 (p.131) Economic feasibility indicators (NPV, IRR, B/C) -> `figure_03_economic_feasibility_indicators.png`
- No design/workflow schematic exists; `model_input/input_images/` is intentionally empty.

## Tables (design/input, not results)
- Table 1 biological parameters; Table 2 component prices; Table 3 food composition. Summarized as inputs in `model_input/context.txt`.

## Code availability
- No custom code repository released. QMSim is public software; the Fortran 90 selection helper and Excel
  economic model are not distributed by the authors.

## Retrieval report
```json
{
  "pdf": {"ok": true, "source": "UNESP institutional repository (green OA)", "handle": "11449/166258", "accessStatus": "open.access", "rightsHolder": "Cambridge University Press", "bytes": 228316, "pages": 9},
  "supp": {"ok": false, "reason": "no supplementary files in this publication"},
  "code": {"ok": false, "reason": "no custom code repository released; QMSim is separate public software"}
}
```
