# Source manifest — SLiM_Somo2020_cassava_selfing

## Citation
Somo M, Jannink J-L. **Incorporating selfing to purge deleterious alleles in a cassava genomic
selection program.** *bioRxiv* 2020.04.04.025841 (preprint, posted 2020-04-05).

- **DOI:** 10.1101/2020.04.04.025841
- **PMCID:** none (bioRxiv preprint; not indexed in PMC at time of capture).
- **Venue:** bioRxiv preprint (not certified by peer review at time of posting).
- **Simulation engine:** SLiM (forward-in-time natural-selection simulator, used to generate the
  founder population with realistic recessive deleterious mutations) coupled with the
  **BreedingSchemeLanguage (BSL)** R package (Yabe et al., 2017) for the breeding program. Filed
  under the `SLiM` engine bucket.
- **License / rights:** The preprint is a **US Government work** (USDA-ARS co-author) and is made
  available under a **CC0** license (public-domain dedication). Text and figures are reproduced/
  derived here accordingly. (Note: the earlier automated Europe PMC probe recorded
  `isOpenAccess = N` because the preprint lacks a PMCID; the article itself is CC0 and freely
  redistributable — treated here as OA-equivalent for archiving.)
- **Affiliations:** (1) Dept. of Plant Breeding and Genetics, Cornell University, Ithaca, NY, USA;
  (2) USDA-ARS, R.W. Holley Center for Agriculture and Health, Ithaca, NY, USA.

## Files on disk (`source/`)

| File | Bytes | Description |
|---|---|---|
| `paper.pdf` | 339,905 | Full preprint PDF (bioRxiv). 24 pages. |

No separate supplementary-figure files were distributed with the preprint capture; the seven main
figures (Figs 1-7) and both tables (Tables 1-2) are contained within `paper.pdf`. Supplementary
Fig. 1 (inbreeding trajectory) is referenced in the Discussion but was not captured as a standalone
file.

## Figure disposition
All seven main figures are **results** and were rendered from `paper.pdf` at 300 DPI and autocropped
into `literature_reference/result_figures/` (Figs 1-7). The paper contains **no design/workflow
schematic figure**, so `model_input/input_images/` is empty; the breeding-scheme and genome/QTL
design (including the Table 1 mutation/QTL effect-class parameters) are specified textually in
`model_input/context.txt`. See `literature_reference/result_sources.md` for the full figure
inventory.

## Data / result source
- **Table 2** (inbreeding depression from one generation of selfing, means over 24 replicates,
  SE 0.08) is the only numeric results table; its 9 values (3 schemes × 3 founder sizes) are
  transcribed in `literature_reference/candidate_results.csv` (value_status = REPORTED_EXACT). All
  other results are figure/text based and appear as NOT_AVAILABLE pointer rows.
- **Table 1** (mutation characteristics by gene region: selection coefficient s, dominance
  coefficient h, deleterious frequency; QTL effect classes) is a **design specification** and is
  captured in `model_input/context.txt`.

## Code availability
- **Public repository available:** the simulation and analysis scripts are deposited on GitHub at
  `https://github.com/jeanlucj/PurgingBySelfingSimulations` (stated in the paper's "Data
  availability" section). No empirical data were used or generated.

## Retrieval report
```json
{
  "pdf":  {"ok": true, "source": "bioRxiv", "bytes": 339905, "pages": 24},
  "supp": {"ok": false, "reason": "no standalone supplementary files with preprint; figures/tables embedded in PDF"},
  "code": {"ok": true, "url": "https://github.com/jeanlucj/PurgingBySelfingSimulations"},
  "license": "CC0 (US Government work)", "open_access": "OA-equivalent (CC0; no PMCID)"
}
```
