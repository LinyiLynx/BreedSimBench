# Input sources — QMSim_Seno2018_dairy_gs

This file documents where every element of the model-input package came from in the source
publication, and confirms that no result, ranking, or author recommendation has leaked into the
model-input package.

## Source publication
- **Title:** Genomic selection in dairy cattle simulated populations
- **Authors:** L. de Oliveira Seno, D. G. F. Guidolin, R. R. Aspilcueta-Borquis, G. B. do Nascimento,
  T. B. R. da Silva, H. N. de Oliveira, D. P. Munari
- **Journal:** Journal of Dairy Research (2018) 85: 125-132
- **DOI:** 10.1017/S0022029918000304
- **Copy used:** Green open-access repository copy (UNESP institutional repository,
  handle 11449/166258; accessStatus = open.access, no embargo; rights holder Cambridge University Press).
  See `../source/source_manifest.md` for full provenance and licensing notes.

## Provenance of each model-input element

| Model-input element | Source location in paper | Notes |
|---|---|---|
| Objective / decision framing (prompt.txt) | Abstract; Introduction (research questions); Materials & methods | Rephrased into a decision task; no outcome disclosed. |
| Simulation engine = QMSim + Fortran 90 helper + spreadsheet economics | Materials & methods, p.126, p.127 | Engine and workflow are inputs, not results. |
| Genome architecture (30 chr x 100 cM; 1666 SNP/chr; ~264-266 QTL/chr; gamma alpha=0.4; mutation 1.0e-4) | Abstract; Materials & methods, p.126 | QTL/chr count differs between abstract (266) and methods (264) — flagged in "Missing information". |
| Population history (1000 -> 200 over 850 gen bottleneck -> 17,000 over 150 gen, 320 males) | Abstract; Materials & methods, p.126 | Demographic design input. |
| Selection phase (25 yr; h2=0.30; var=1.0; 320 sires x 16,000 dams; replacement 60%/40%; 1 progeny/cow/yr; overlapping generations) | Abstract; Materials & methods, p.126 | Design inputs. |
| Four candidate strategies RS / PS / Blup / GBlup / GBlupi and their definitions | Materials & methods, p.126-127 | Decision-variable levels. GBlup/GBlupi = same genetic progress, different genotyping cost (explicitly stated as an assumption in the paper, so it is an input, not a result). |
| Genotyping design (50K vs 6K+imputation; 3008 bulls; 15,000 females; extreme-phenotype selection) | Materials & methods, p.127-128 | Design inputs for the genomic strategies. |
| Replication = 5 | Materials & methods, p.128 | Design input. |
| Economic framework (herd model, cost/revenue components, NRC 1989 requirements, discount rate 6.32%/yr) | Materials & methods, p.127-129; Tables 1-3 | Prices, requirements, and discount rate are inputs. Tables 1-3 are all design/parameter tables (biological parameters, component prices, food composition), NOT results. |
| Metrics to report (breeding-value gain; inbreeding F; NPV, IRR, B/C) | Materials & methods, p.129 ("Results and discussion" framing) | Only the DEFINITIONS/identities of the indicators are used; no computed values are included. |

## Input images
- **`input_images/` is intentionally EMPTY for this case.**
- The source publication contains three figures (Fig. 1 true breeding value over the horizon; Fig. 2 mean
  inbreeding coefficient over the horizon; Fig. 3 economic feasibility indicators). **All three figures are
  RESULTS figures** and therefore must not enter the model-input package.
- The paper contains no design/workflow schematic, no genome map, and no experimental-layout diagram that
  could serve as a leak-free input image. Consequently there is no figure to supply as model input.
- The design/parameter tables (Table 1 biological parameters, Table 2 component prices, Table 3 food
  composition) are reproduced in text form inside `context.txt` where relevant; they are inputs, not results.

## Leak-avoidance confirmation
The following categories of information exist in the source but have been DELIBERATELY EXCLUDED from this
model-input package. They are named here by category only; no values, directions, or rankings are given.
They are available to reviewers in `../literature_reference/`.

- **The genetic-response outcome per strategy** (the magnitude of breeding-value change achieved by each
  selection strategy over the horizon, and the ordering of the strategies by that response) — withheld;
  reviewer copy in `candidate_results.csv` and `reference_summary.md`.
- **The inbreeding co-response outcome per strategy** (the end-of-horizon inbreeding coefficients and how
  they compare across strategies) — withheld; reviewer copy in `candidate_results.csv`.
- **The economic outcome per strategy** (the computed NPV, IRR, and benefit-cost ratios, and which
  strategies turned out to be economically viable versus not) — withheld; reviewer copy in
  `candidate_results.csv` and `reference_summary.md`.
- **The authors' recommendation / conclusion** (which strategies the authors concluded a program should
  adopt on genetic and economic grounds) — withheld; reviewer copy in `reference_summary.md` and
  `important_discussion.txt`.
- **The three results figures** (Fig. 1-3) — withheld from model input; reviewer copies in
  `../literature_reference/result_figures/`.

No sentence in `prompt.txt`, `context.txt`, or `optimization_task.json` states which strategy performed
best, by how much, whether any strategy was economically viable, or the direction of any comparison. The
task is posed strictly as an open decision to be derived from simulation.
