# Source manifest — AlphaSimR_Viana2026_progeny_crosses

- DOI: 10.1007/s00122-026-05164-2
- PMCID: PMC12861998
- Engine: AlphaSimR
- EPMC isOpenAccess: Y  license: cc by

## Retrieval report

```json
{
  "pdf": {
    "ok": true,
    "url": "https://europepmc.org/articles/PMC12861998?pdf=render",
    "bytes": 2573634
  },
  "supp": {
    "ok": true,
    "files": [
      "122_2026_5164_Fig2_HTML.gif",
      "122_2026_5164_Fig4_HTML.jpg",
      "122_2026_5164_Fig5_HTML.gif",
      "122_2026_5164_Fig7_HTML.jpg",
      "122_2026_5164_Fig3_HTML.jpg",
      "122_2026_5164_Fig2_HTML.jpg",
      "122_2026_5164_Fig1_HTML.gif",
      "122_2026_5164_Fig6_HTML.jpg",
      "122_2026_5164_Fig5_HTML.jpg",
      "122_2026_5164_Fig6_HTML.gif",
      "122_2026_5164_Fig4_HTML.gif",
      "122_2026_5164_Fig3_HTML.gif",
      "122_2026_5164_Fig1_HTML.jpg",
      "122_2026_5164_Fig7_HTML.gif"
    ]
  },
  "code": {
    "ok": false,
    "reason": "no repo url provided"
  }
}
```

## Curation notes (Stage B build)

- Full title: "Optimizing progeny size and number of crosses under genomic selection to
  capture the additive and epistatic effects." Theor Appl Genet (2026) 139:53.
- Authors: Jesimiel da Silva Viana, Julio Cesar DoVale, Roberto Fritsche-Neto.
  Received 15 Sep 2025 / Accepted 15 Jan 2026. Open Access (CC BY).
- Engine: AlphaSimR (Gaynor et al. 2021) + GBLUP with additive and additive-by-additive
  epistatic relationship matrices. Species: rice (LSU AgCenter base model).

### Package build
- PDF read in full (15 pp). Sections mapped: Methods pp3-5 (genome/architecture, burn-in,
  GS test-and-shelf scheme, scenario grid); Results pp6-9 (Figs 3-7); Discussion pp9-13;
  Conclusion pp13-14.
- model_input/: prompt.txt, context.txt, optimization_task.json (17 keys, scenario_count=24),
  input_sources.md, image_01.jpg. image_01.jpg = Fig. 2 (GS test-and-shelf scheme), sourced
  from supplementary/122_2026_5164_Fig2_HTML.jpg, autocropped 300 DPI. Media-check PASS,
  leak-free (structure diagram only).
- literature_reference/: candidate_results.csv (24 rows x 19 cols, all REPORTED_EXACT,
  pandas-validated), reference_summary.md (15 pts + trailer), important_discussion.txt
  (7 verbatim EN excerpts + Chinese notes), result_sources.md (page/figure map).
- result_figures/: Fig. 3 (theoretical trajectories), Fig. 4 (budget trajectories),
  Fig. 5 (GBLUP accuracy), Fig. 6 (theoretical response), Fig. 7 (budget response) -
  rendered from supplementary jpgs, autocropped 300 DPI. Fig. 6 and Fig. 3 media-checked PASS;
  remaining figures share those layouts.
- case_overview.md: 16 fields + Missing information. Category B, Difficulty Moderate-to-Complex.

### Leak verification
- leakcheck.py: 0 RESULT_NUMBER, 0 filename tokens. 9 HIGH_WORD flags all cleared
  (prompt "recommend*" = task framing; context "performed best...NOT included here" = negation
  disclaimer). 7 SOFT "best" = "best line" metric / "best linear unbiased prediction" (GBLUP) /
  "top ~80%" selection intensity - all method vocabulary.
- Targeted answer-grep on model_input: CLEAN for all result values (cumulative responses
  2.39/3.20/3.48/2.58/3.36/2.72 and endpoints; annual %/yr 1.96/2.60/3.34/2.07/2.06/2.76/2.45/2.40;
  increments 66/91/75/57/62/49%; omega-squared 0.11/0.25/0.14) and winner phrases
  ("larger/smaller progenies best", "reverses", "opposite of theoretical", "nearly 50%").
- The arithmetic budget mapping (25->160, 50->80, 100->40, 200->20 crosses) IS shown in
  context/json as a neutral derivation of the 4000-F2 constraint; it presents all four options
  symmetrically and does not indicate which wins (analogous to stating candidate levels).

### Code availability
- No public code repository (code.ok=false). Simulation is fully specified in the Methods
  (engine, 360-QTN architecture, burn-in and GS schemes in Figs 1-2), so it is reproducible
  from the paper. source/code/ intentionally left empty.
