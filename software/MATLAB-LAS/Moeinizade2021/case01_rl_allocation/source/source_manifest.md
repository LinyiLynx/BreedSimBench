# Source manifest — MATLAB-LAS_Moeinizade2021_rl_allocation

- DOI: 10.1016/j.iswa.2022.200076
- Journal: Intelligent Systems with Applications 14:200076 (2022)
- arXiv: 2107.10901 (v1, 26 Jul 2021) — Creative-Commons-licensed preprint of the same work
- PMCID: none (not in PMC)
- Engine: custom MATLAB (R2021-a) simulator built on look-ahead selection (LAS); NOT AlphaSimR
- Open access: version of record is behind an Elsevier bot wall; archived source is the
  openly licensed arXiv preprint

## Retrieval report

```json
{
  "pdf": {
    "ok": true,
    "source": "arXiv:2107.10901 (CC-licensed preprint)",
    "url": "https://arxiv.org/pdf/2107.10901",
    "bytes": 445351,
    "pages": 18,
    "note": "Elsevier version of record (10.1016/j.iswa.2022.200076) is bot-walled; the arXiv preprint is the same study and is the basis for source/paper.pdf. An earlier 7-page curl was an older/partial fetch and was replaced by the full 18-page copy."
  },
  "supp": {
    "ok": false,
    "reason": "no separate supplementary files distributed with the preprint"
  },
  "code": {
    "ok": false,
    "reason": "no public code repository provided by the authors"
  }
}
```

## Curation notes (Stage B build)

- Full title: "A reinforcement learning approach to resource allocation in genomic selection."
- Authors: Saba Moeinizade, Guiping Hu, Lizhi Wang (Iowa State University).
- Study: dynamic allocation of a fixed breeding budget across a finite horizon, framed as a
  Markov Decision Process and solved with value-based reinforcement learning (random-forest
  value-function approximation + backward greedy policy) wrapped around the authors'
  look-ahead selection (LAS) breeding simulation.

### Engine correction (why this is under MATLAB-LAS, not AlphaSimR)
- The paper was originally slotted under AlphaSimR in the case pool, but the source text
  (Simulation Results, p12) states the 300 independent simulations were run "using MATLAB
  (R2021-a)", and the breeding environment is the authors' custom LAS framework
  (Moeinizade et al. 2019, G3 9:2123-2133) — NOT AlphaSimR or any off-the-shelf package.
- Per the user's engine-mismatch decision, the case was rebuilt under a new engine folder,
  `MATLAB-LAS/`. The old empty AlphaSimR placeholder directory for this case was removed.

### Package build
- PDF read in full (18 pp). Sections mapped: Intro pp1-3 (LAS background); Methods pp3-9
  (MDP formulation, state/action, integer-linear-program potential matrix C, RL solution);
  Simulation Settings pp10-11 (maize data, action set, k=5/m=5, baseline); Simulation Results
  p12 (RF diagnostics, comparison); Figs. 4-5 pp13-14.
- model_input/: prompt.txt, context.txt, optimization_task.json (17 keys, scenario_count=2),
  input_sources.md, image_01.png. image_01.png = Fig. 2 ("simulation flowchart"), clipped from
  source/paper.pdf page 11 (region above the Fig. 2 caption), rendered at 400 dpi, autocropped
  to 300 DPI. Media-check PASS, leak-free (method flow diagram only, loop variables only).
- literature_reference/: candidate_results.csv (10 rows x 19 cols; 4 REPORTED_EXACT [random-forest
  OOB MSE diagnostics], 6 NOT_AVAILABLE [qualitative CDF / policy-shape results, findings recorded
  in the notes column]; pandas-validated), reference_summary.md (13 pts + trailer),
  important_discussion.txt (7 verbatim EN excerpts + Chinese notes), result_sources.md (page/figure map).
- result_figures/: figure_04_cdf_optimal_vs_even.png (Fig. 4, p13 — CDFs of final-generation
  maximum GEBV [A] and top-50 average GEBV [B], optimal vs even), figure_05_allocation_histograms.png
  (Fig. 5, p14 — per-generation budget-allocation histograms under the optimal strategy). Both
  clipped above their captions, autocropped, 300 DPI. Both media-checked PASS (legible, not
  truncated). Reviewer-only figures — leaks acceptable here.
- case_overview.md: 16 fields + Missing information. Category B, Difficulty Complex.

### Figure handling / leak notes
- Fig. 1 (RL system representation, pp6-7): leak-free schematic, not exported (Fig. 2 was
  sufficient as the single input image).
- Fig. 3 (sample C-matrix heatmap, p11): intentionally kept OUT of model_input. Although it is
  an illustration of one state's potential matrix (resource x time) rather than the optimal-vs-even
  comparison, it displays GEBV magnitudes, so exporting it would leak result-scale numbers. Retained
  in reviewer context (result_sources.md) only.

### Leak verification (model_input)
- leakcheck.py: 0 RESULT_NUMBER, 0 filename tokens. Remaining HIGH_WORD flags all cleared:
  prompt "recommended/recommendation" (x3) = task framing (describing what AI4B must deliver);
  context "optimal" (x1, L78) = inside the explicit "outcomes ... are deliberately NOT included
  here" negation disclaimer. SOFT "best/maximum/highest" = metric/method vocabulary
  (best individual = GEBV metric; max GEBV; greedy chooses highest estimated value).
- Targeted answer-grep on model_input: CLEAN for all result values — random-forest OOB MSE
  2.39/2.41/2.31/2.25 (model-fit diagnostics, not breeding outcomes) and C-matrix magnitudes
  58.96–74.42 — and CLEAN for all winner/conclusion phrases ("optimal outperforms even",
  "almost all percentiles", "wider gap", "invest most in final generation", "spend ~half of budget",
  "moderate-early / low-middle / high-final", "more sensitive to resources than time").
- Leak-tightening applied this build: the phrase "the terminal-generation optimal action is to
  spend all remaining budget" was removed from context.txt and optimization_task.json (it softly
  hinted at the heavy-final-generation answer shape) and replaced with a neutral finite-horizon-MDP
  boundary-condition description (terminal generation T seeds the backward induction because it has
  no successor). Method fidelity preserved; the empirical spending shape is withheld.

### Value-status note
- The headline optimal-vs-even comparison and the optimal allocation shape are reported
  graphically (CDFs, histograms), not tabulated, so those CSV rows are NOT_AVAILABLE with the
  qualitative finding in the notes column. Only the random-forest OOB MSE values are tabulated
  exactly (REPORTED_EXACT); the enum contains no invalid values.

### Code availability
- No public code repository (code.ok=false). The simulator is custom MATLAB (R2021-a) on the LAS
  framework; the MDP, state/action definitions, RF value approximation, and backward greedy policy
  are specified in the Methods, and the maize data derive from Moeinizade et al. (2019), so the
  approach is reproducible from the description. source/code/ and source/supplementary/ intentionally
  left empty.
