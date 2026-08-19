# Source manifest — QMSim_Zhao2023_pig_mating

## Article
- Title: "Genetic gain and inbreeding from simulation of different genomic mating schemes for pig improvement"
- Authors: Fuping Zhao, Pengfei Zhang, Xiaoqing Wang, Deniz Akdemir, Dorian Garrick, Jun He, Lixian Wang
- Journal: Journal of Animal Science and Biotechnology 2023;14:87
- DOI: 10.1186/s40104-023-00872-x
- PMCID: PMC10262571
- License: CC BY 4.0 (open access; full text + figures archivable)
- Engine: QMSim (foundation/reference population) + R (rrBLUP, optiSel, TrainSel, BayesB)

## Files in this source/ tree
- paper.pdf — full open-access article (14 pp), fetched from Europe PMC (PMC10262571, pdf=render); 2,767,056 bytes.
- supplementary/ — figure and equation assets fetched from Europe PMC:
  * 40104_2023_872_Fig1_HTML.jpg ... Fig5_HTML.jpg  (+ low-res .gif twins) = paper Figures 1-5.
  * 40104_2023_872_Article_Equa.gif ... Eque.gif    = display equations (a-e).
  * 40104_2023_872_Article_IEq1.gif ... IEq16.gif    = inline equation glyphs.
  * 40104_2023_872_MOESM1_ESM.docx                   = Additional file 1 (supplementary material).

## Figure / table map (verified by opening each figure)
- Fig 1 = Technical schematic of the simulation study (workflow) -> model_input/image_01_breeding_scheme.png
- Fig 2 = The optimal solution for genomic mating (Gain vs Inbreeding frontier) -> literature_reference result figure
- Fig 3 = Genetic trend + pedigree inbreeding, h2=0.1 (7 schemes) -> literature_reference result figure
- Fig 4 = Genetic trend + pedigree inbreeding, h2=0.3 (7 schemes) -> literature_reference result figure
- Fig 5 = Genetic trend + pedigree inbreeding, h2=0.5 (7 schemes) -> literature_reference result figure
- Table 1 (p3) = genome/simulation parameters (used in model_input context)
- Table 2 (p8) = simulation dG / dF, 7 schemes x 3 heritabilities (reviewer results)
- Table 3 (p11) = empirical Large White mean GEBV / mean F_ped per scheme (reviewer results)

Supplementary JPG file numbers map DIRECTLY to paper figure numbers (NO offset).

## Retrieval report (original fetch)
```json
{
  "pdf":  {"ok": true, "url": "https://europepmc.org/articles/PMC10262571?pdf=render", "bytes": 2767056},
  "supp": {"ok": true, "n_files": 32},
  "code": {"ok": false, "reason": "no repo url provided by authors"}
}
```
