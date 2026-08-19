# Source Manifest — AlphaSimR-MoBPS_Hassanpour2025_ea_wheat

## Citation
Hassanpour A., Rohde A., Simianer H., Pook T. (2025). *Optimizing breeding program design through
stochastic simulation and evolutionary algorithms in wheat.* bioRxiv preprint, posted 7 May 2025.
**DOI: 10.1101/2025.05.01.651521**

## Licensing — NON-OA EXCEPTION (important)
- The source is a **bioRxiv preprint, all-rights-reserved** ("The copyright holder for this preprint...
  All rights reserved. No reuse allowed without permission."). It is **NOT** CC-licensed and was **not**
  peer-reviewed at time of posting.
- Handled as a **NON-OA exception per user decision**: the full case was built, but the **PDF
  (`source/paper.pdf`) is held reviewer-only** and must not be redistributed. Cite the work via its
  **DOI** (10.1101/2025.05.01.651521), not by sharing the PDF.
- Verbatim excerpts in `literature_reference/important_discussion.txt` are retained for reviewer
  verification only.
- Note: while the *manuscript* is all-rights-reserved, the authors provide **public code repositories**
  (see below) and state that academic/noncommercial use of the EA framework is possible under a public
  license (the framework itself is patent pending).

## Files in this case
```
source/
  paper.pdf              (1,921,609 B, 46 pages) -- bioRxiv preprint, REVIEWER-ONLY
  source_manifest.md     (this file)
  supplementary/         (empty -- see note below)
  code/                  (empty -- code is public on GitHub, not vendored here; see below)
model_input/
  prompt.txt             -- two-program design-optimization task (line + hybrid), no results
  context.txt            -- full design specs / methods for both programs, methods-only
  optimization_task.json -- 17-key structured task (scenario_count = 3)
  input_sources.md       -- provenance map for model_input content
  image_01_line_scheme.png  -- Fig. 2, wheat LINE scheme (leak-free, media-checked)
  image_02_hybrid_scheme.png-- Fig. 3, wheat HYBRID scheme (leak-free, media-checked)
literature_reference/
  candidate_results.csv  -- 37 rows x 19 cols (35 REPORTED_EXACT, 2 NOT_AVAILABLE)
  reference_summary.md   -- 15 numbered points + reviewer trailer
  important_discussion.txt-- 8 verbatim EN excerpts + 中文 notes
  result_sources.md      -- page/figure/table map for all reported results
  result_figures/
    figure_06_line_genetic_trends.png   -- Fig. 6 (p29), line gain + variance
    figure_10_hybrid_genetic_gain.png   -- Fig. 10 (p32), hybrid female + male gain
    figure_12_hybrid_diversity.png      -- Fig. 12 (p34), hybrid heterozygosity
case_overview.md         -- 16-field overview + Missing information
```

## Retrieval report
- **PDF:** obtained from bioRxiv (v1, posted 7 May 2025); 46 pages, 1,921,609 bytes. Verified page count
  and content directly (fitz). This is the correct full-length preprint.
- **Supplementary:** the preprint's supplementary figures (S1–S5) and tables are referenced in the PDF but
  were **not separately archived** here. Their locations are cited in `result_sources.md`. (Marked in
  `case_overview.md` → Missing information.)
- **Code:** NOT vendored into `source/code/`. The authors provide **public GitHub repositories**:
  - Baseline wheat-line script: `https://github.com/HighlanderLab/jbancic_alphasimr_plants`
  - EA framework + both wheat scripts: `https://github.com/AHassanpour88/Evolutionary_Snakemake`
    (`script_wheatline/`, `script_wheathybrid/`; license at `.../blob/main/License.md`)

## Engine / filing rationale
- The paper's method is a **simulator-agnostic EA optimization framework**. It is demonstrated on
  **two different simulators**: **AlphaSimR v1.5.3** (wheat line program) and **MoBPS v1.11.64** (wheat
  hybrid program). Because the case spans both engines under one optimization layer, it is filed under a
  **bridge engine folder `AlphaSimR-MoBPS/`** (the "/" in the engine label is rendered as "-" per the
  case-ID convention).
- This is distinct from single-engine cases in the AlphaSimR and MoBPS tranches; it is the only
  AlphaSimR–MoBPS bridge case in the pool.

## Package build notes
- **Two programs, three scenarios.** model_input defines both the line program (6 parameters, 504,000 $
  budget, two objectives: gain-only and gain+diversity) and the hybrid program (17 parameters,
  2,363,550 $ budget, discounted-gain objective). `optimization_task.json` sets `scenario_count = 3`
  (S1 line gain-only, S2 line gain+diversity, S3 hybrid discounted gain).
- **Leak handling.** model_input is methods/task-only: baseline designs, parameter ranges, budget
  constraints, engines, objectives, horizon, and replication are given; NO optimized parameter values,
  NO gain/diversity percentages, NO winner statements. All author results (optimized designs, +32.6% /
  +4.5% / +8.8% gains, variance and heterozygosity numbers) live only in `literature_reference/`.
- **Figures.** The two scheme diagrams (Figs. 2, 3) are raster-embedded on the PDF; clipped above their
  captions with a tightened left margin to remove page-number artifacts, autocropped, saved at 300 DPI,
  and media-checked leak-free. The three result figures (Figs. 6, 10, 12) were clipped from their precise
  embedded-image bounding boxes (Fig. 6 bbox on p29 = [57.6, 442.2, 537.7, 663.0]), autocropped, saved at
  300 DPI, and media-checked as legible plot-only figures.
- **CSV.** Built with `/workspace/tools/build_hassan25_csv.py`; 37 rows, 19 columns in the standard order;
  value_status ∈ {REPORTED_EXACT ×35, NOT_AVAILABLE ×2}. Re-validated with pandas.

## Leak-verification results
- `leakcheck.py` on `model_input/`: no RESULT_NUMBER tokens, no filename-answer tokens; HIGH-word flags
  reviewed and cleared as task-framing / withholding disclaimers (see build notes in the notebook).
- Targeted answer-grep for all reported result values (32.6 / 73 / 43 / 4.5 / 9 / 8.8 / 28.4 / 29.8 / 30.5;
  optimized params 401 / 275 / 5614 / 8800 / 24 / 87 / 11052 / 9469 / 92%; recycling shares) and winner
  phrases: expected CLEAN in model_input (values appear only in literature_reference/).
