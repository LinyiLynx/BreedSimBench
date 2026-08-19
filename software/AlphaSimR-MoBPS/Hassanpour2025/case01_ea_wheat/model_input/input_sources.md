# Input source mapping -- AlphaSimR-MoBPS_Hassanpour2025_ea_wheat (model_input)

All model_input content is drawn from the METHODS / problem-definition portions of the source
preprint only. Results, optimized parameter values, improvement magnitudes, and any genetic-gain
or diversity outcome numbers are excluded from this package (they live in the reviewer-only
literature_reference/ package).

Source preprint:
- Hassanpour A, Rohde A, Simianer H, Pook T. "Optimization of wheat breeding programs using an
  evolutionary algorithm achieves enhanced genetic gain through strategic resource allocation."
  bioRxiv 2025.05.01.651521 (posted 7 May 2025). DOI: 10.1101/2025.05.01.651521.
- LICENSING: the preprint carries the bioRxiv default notice "All rights reserved. No reuse
  allowed without permission" (the authors did NOT apply a Creative-Commons license). This case
  is therefore treated as a NON-OA notable exception: the PDF is retained as reviewer-only and is
  NOT redistributable; reviewers should retrieve it via the DOI. (See source/source_manifest.md.)

Mapping of model_input fields to source locations (methods / problem-definition only):
- Two programs, one simulator-agnostic EA framework ..... Abstract (p4); Methods 2 (p10).
- Program 1 baseline line scheme (Bancic et al. 2024,
  GS-constrained); stages, sizes, costs (504,000 $) .... Methods 2.1 (pp10-12); Fig. 2; Table 1.
- Program 1 six design parameters ...................... Methods 2.1.1 Step 0 (p12).
- Program 1 constraints + budget equation .............. Methods 2.1.1 (pp12-13).
- Program 1 two objectives (gain; 0.8 gain + 0.2
  diversity, 20*sqrt(f)) ............................... Methods 2.1.1 (pp13-14).
- Program 1 initialization ranges, 1000 designs,
  150 iterations, 100-run assessment .................. Methods 2.1.2-2.1.7 (pp14-15); Table 2.
- Program 2 baseline hybrid scheme (two-part style),
  stages, sizes, costs (2,363,550 $) .................. Methods 2.2.1 (pp16-23); Fig. 3; Tables 2-3.
- Program 2 genome (21 chr, 1000 SNP), 3 traits
  (GY/PC/RD), per-se vs cross, GxE, MAS, index weights . Methods 2.2.1.2-2.2.1.3 (pp19-21); Table 4.
- Program 2 seventeen design parameters ................ Methods 2.2.2.1 Step 0 (pp23-24).
- Program 2 constraints + budget equation + discounted
  objective (r=0.05) .................................. Methods 2.2.2.1 (pp24-25).
- Program 2 initialization ranges, 2000 designs, visual
  convergence, 100-run assessment ..................... Methods 2.2.2.2-2.2.2.7 (pp26-28); Table 5.
- Simulator versions / compute (AlphaSimR 1.5.3;
  MoBPS 1.11.64; Snakemake 7.21.0; SLURM) ............. Methods 2.3 (p28).
- EA operators (mutation/recombination, budget
  rescaling, linked parameters) ....................... Methods 2.1.5 / 2.2.2.5 + Hassanpour 2024.

Input images (both are baseline breeding-scheme SCHEMATICS -- structure only, no results):
- image_01_line_scheme.png  = Figure 2, "Schematic overview of a wheat line breeding program"
  (DH -> PYT -> AYT -> EYT with recurrent GS parent recycling). The figure includes BASELINE
  design values (e.g., 100 crosses, ~89 DH/cross, PYT 500, AYT 50, EYT 10) and input assumptions
  (environments, heritabilities) -- these define the baseline scheme AI4B is asked to improve and
  are NOT results/optimized values. Clipped from source/paper.pdf page 11 (above the Fig. 2
  caption), rendered at 400 dpi, autocropped, saved at 300 DPI. Media-check PASS, leak-free.
- image_02_hybrid_scheme.png = Figure 3, "Schematic overview of the hybrid wheat breeding program"
  (female/male pools; DH -> HDRW -> OBS1/2/3 -> testcross yield trials -> hybrid production). Shows
  stage names and cohort flow only (identifiers 1/2/3/3.1/3.2 are stage labels, not results).
  Clipped from source/paper.pdf page 17 (above the Fig. 3 caption), 400 dpi, autocropped, 300 DPI.
  Media-check PASS, leak-free.

Notes:
- The two input figures ARE taken from the paper's baseline-scheme diagrams; Figure 2 is reproduced
  by the authors from Bancic et al. (2024) without modification.
- Result figures (genetic-gain trends, diversity trajectories, selection-intensity tables, EA
  convergence, and the optimized-parameter tables) are intentionally kept OUT of model_input and
  are placed only in literature_reference/ (see result_sources.md).
- Public code exists (see case_overview.md, Code availability): baseline line-scheme script at
  HighlanderLab/jbancic_alphasimr_plants; EA framework and both wheat scripts at
  AHassanpour88/Evolutionary_Snakemake. The EA framework is patent-pending (academic/noncommercial
  use under a public license).
