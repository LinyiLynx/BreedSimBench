# Source manifest — QMSim_Su2022_goat_gs

## Article

- **Title:** Accuracy of Genomic Selection for Important Economic Traits of Cashmere and
  Meat Goats Assessed by Simulation Study
- **Authors:** Yan X, Zhang T, Liu L, Yu Y, Yang G, Han Y, Gong G, Wang F, Zhang L, Liu H,
  Li W, Yan X, Mao H, Li Y, Du C, Li J, Zhang Y, Wang R, Lv Q, Wang Z, Zhang J, Liu Z,
  Wang Z, Su R
- **Journal:** Frontiers in Veterinary Science, 2022; 9: 770539
- **DOI:** 10.3389/fvets.2022.770539
- **PMCID:** PMC8966406
- **License:** CC BY (open access, reuse with attribution)
- **Simulation engine:** QMSim (+ BGLR and HIBLUP R packages for GEBV prediction)
- **Published:** 16 March 2022

## Files in this source tree

| File | Description |
|---|---|
| `paper.pdf` | Full text, 13 pages (Europe PMC render of PMC8966406) |
| `supplementary/fvets-09-770539-g0001.jpg` (+ .gif) | Figure 1 — genomic-selection scheme (design schematic) |
| `supplementary/fvets-09-770539-g0002.jpg` (+ .gif) | Figure 2 — accuracy vs marker density (A: FD, B: LBW) |
| `supplementary/fvets-09-770539-g0003.jpg` (+ .gif) | Figure 3 — accuracy vs reference population size |
| `supplementary/fvets-09-770539-g0004.jpg` (+ .gif) | Figure 4 — accuracy vs number of QTLs |
| `supplementary/fvets-09-770539-g0005.jpg` (+ .gif) | Figure 5 — accuracy vs male:female ratio |

**File-to-figure mapping (verified by content):** files g0001-g0005 map DIRECTLY to paper
Figures 1-5 (no offset). Figure 1 (scheme) is used in the model-input package
(`../model_input/image_01_gs_scheme.png`); Figures 2-5 (results) are extracted to
`../literature_reference/result_figures/`.

## Retrieval status

```json
{
  "pdf": { "ok": true, "url": "https://europepmc.org/articles/PMC8966406?pdf=render", "bytes": 1295168 },
  "supplementary": { "ok": true, "n_files": 10, "note": "5 figures x (.jpg web-res + .gif); g0001-g0005 map directly to Figures 1-5, no offset" },
  "code": { "ok": false, "reason": "No author repository/script. QMSim, BGLR and HIBLUP are public tools. Simulation-only study; data-availability statement points to article/supplementary, no external repository." }
}
```

## Open-access / licensing note

This article is open access under **CC BY**. Redistribution and reuse are permitted with
attribution to the original authors and citation of the source.
