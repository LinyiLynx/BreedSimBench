# Source manifest — AlphaSimR_Jannink2023_bayesian_budget

## Paper
- **Citation:** Jannink J-L, Astudillo R, Frazier P (2023). "Insight into a two-part plant breeding scheme through Bayesian optimization of budget allocations." *Crop Science* 65:e21124.
- **DOI (version of record):** 10.1002/csc2.21124 (Wiley; Crop Science). Accepted 2023-08-30, published 2023-10-11.
- **DOI (preprint):** 10.31220/agriRxiv.2023.00188 (agriRxiv / CABI).
- **Open access:** YES. Unpaywall on 10.1002/csc2.21124 → `is_oa=true`, best OA location = publisher `publishedVersion` (CC BY). agriRxiv preprint = GREEN OA, CC BY (Semantic Scholar).
- **Authors' affiliations:** Jean-Luc Jannink (USDA-ARS & Cornell University; corresponding), Raul Astudillo (Cornell → Caltech), Peter I. Frazier (Cornell University).

## Files in this source/ folder
| Path | What it is | Provenance |
|---|---|---|
| code/SimpleBreedingSchemeBO.py | The BoTorch Bayesian-optimization loop (author code) | github.com/jeanlucj/BayesOpt_BSC (MIT), GitHub API |
| code/BreedSimCostSetup.R | Two-part program init + burn-in + VDP fill (author code) | same repo |
| code/SourceToRunWithBudget.R | Objective wrapper (budget vector → gain) (author code) | same repo |
| code/GenerateInitialData.R | Initial grid/batch generator (author code) | same repo |
| code/LoadPackages.R, code/AnalyzeOptData.R | R support scripts (author code) | same repo |
| code/LICENSE | MIT license of the author code | same repo |
| code/data/FounderCtrlFile.txt | AlphaSimR founder-genome control | same repo |
| code/data/SchemeCtrlFile.txt | VDP + PIC scheme control | same repo |
| code/data/CostsCtrlFile.txt | Cost model control | same repo |
| code/data/OptimizationCtrlFile.txt | Optimiser control | same repo |
| code/repo_link.txt | Full description of code + software + how to reproduce | written for this case |
| paper.pdf | **PENDING MANUAL ARCHIVE** — see PDF_PENDING.txt | Wiley/CABI bot-walled (403) |
| supplementary/ | (empty) — supplementary, if any, pending with the PDF | — |

## Retrieval notes
- All automated full-text PDF routes returned HTTP 403 (Wiley pdfdirect/epdf/full; CABI agriRxiv pdf/epdf). Not in PMC/Europe PMC full text; figshare search did not surface the preprint.
- The **author's optimisation code was fully retrievable** via the GitHub API and is archived under `code/`. Because the four control files (`data/*.txt`) hard-code the scheme, cost model, founder genome, and optimiser bounds, the code is a complete and authoritative specification of the simulation — sufficient to build the model-input and literature-reference packages accurately without the PDF.
- Result values (Part B) are grounded in the verbatim USDA-ARS Technical Abstract + Interpretive Summary (publication #429089) and the published abstract. These are qualitative/directional (the paper's numeric result tables/figures are pending with the PDF); Part B marks them accordingly.

## Companion case (same optimisation method, different engine)
- `breedSimulatR/breedSimulatR_Diot2023_bayesian_budget` — Diot & Iwata (2023), Bayesian optimisation of a genomic-selection breeding scheme using **breedSimulatR + mlrMBO**. Jannink2023 (this case) is the **AlphaSimR + BoTorch** half of a deliberate "same optimisation method × two simulation engines" contrast pair. Diot & Iwata explicitly name AlphaSimR, BreedingSchemeLanguage, and breedSimulatR as interchangeable back-ends for the same Bayesian-optimization loop.
