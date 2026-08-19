# Source Manifest — MoBPS_Hassanpour2023_kernel_opt

## Primary source
- **Citation:** Hassanpour A., Geibel J., Simianer H., Pook T. (2023). *Optimization of breeding
  program design through stochastic simulation with kernel regression.* G3 Genes|Genomes|Genetics
  13(12):jkad217.
- **DOI:** 10.1093/g3journal/jkad217
- **PMCID:** PMC10700053
- **Journal:** G3 Genes|Genomes|Genetics (Oxford University Press / Genetics Society of America)
- **License:** Open Access, **CC BY** (Creative Commons Attribution). Full text and figures may be
  archived and redistributed with attribution.
- **Article length:** 11 pages (main article PDF).

## Files in this `source/` subtree
| File | Description | Provenance |
|---|---|---|
| `paper.pdf` | Full article PDF, 11 pages | Downloaded from PMC (open access, CC BY) |
| `supplementary/jkad217f1.jpg` (+ `.gif`) | Figure 1 — procedure/workflow diagram | PMC supplementary image assets |
| `supplementary/jkad217f2.jpg` (+ `.gif`) | Figure 2 — Nadaraya–Watson estimator surfaces (ĝ, f̂, composite) | PMC supplementary image assets |
| `supplementary/jkad217f3.jpg` (+ `.gif`) | Figure 3 — smoothed composite contour over 3 iterations | PMC supplementary image assets |
| `supplementary/jkad217f4.jpg` (+ `.gif`) | Figure 4 — density of estimated optima by simulation count | PMC supplementary image assets |

## Figure routing (leak control)
- **Figure 1** (procedure diagram, method-only, no result values) → reproduced into
  `model_input/image_01.png`. Media-checked leak-free.
- **Figures 2, 3, 4** (display realized g, f, m surfaces / optimum coordinates) → reproduced into
  `literature_reference/result_figures/` ONLY. These contain the answers and are reviewer-only.

## Code / data availability
- **No public code repository** was released for this article. The exact MoBPS simulation script
  is nevertheless public as `File S3.docx` in the authors' official Figshare record
  (`10.6084/m9.figshare.21996311.v1`). Methods rely on MoBPS plus standard R optimization
  packages (GA, DEoptim, GenSA, optimr) and `interp` for linear interpolation.
- The same Figshare record publishes the complete supplementary PDF. Table S1 records five
  burn-in generations, ten breeding generations, 1000 QTL, and heritability 0.3; File S3 records
  the independent selected-sire and selected-cow mating pools used for fidelity review.

## Licensing note
This is an **Open Access, CC BY** article — no access exception applies. The PDF and figures are
freely archivable. (Contrast with the sibling case Hassanpour2025, which is a non-OA bioRxiv
preprint archived under a documented exception.)

## Notes
- Same research group (University of Göttingen Animal Breeding & Genetics) as
  AlphaSimR-MoBPS_Hassanpour2025_ea_wheat; this kernel-regression paper is the methodological
  predecessor to the 2025 evolutionary-algorithm framework.
- Model-input provenance (which paper location each model_input element came from, and confirmation
  that no results were leaked) is documented in `model_input/input_sources.md`.
- Reviewer-side result-to-source mapping is in `literature_reference/result_sources.md`.
