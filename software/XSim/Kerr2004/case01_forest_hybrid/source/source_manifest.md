# Source manifest — XSim_Kerr2004_forest_hybrid

## Publication (decision/results paper — the case source)
- **Title:** Simulation of the comparative gains from four different hybrid tree breeding strategies
- **Authors:** R. J. Kerr, M. J. Dieters, B. Tier (with H. S. Dungey)
- **Journal:** Canadian Journal of Forest Research (2004) 34(1): 209-220
- **DOI:** 10.1139/x03-180
- **Publisher:** NRC Research Press / Canadian Science Publishing
- **Simulation engine:** bespoke stochastic forest-tree breeding simulator "XSIM" (Kerr et al., 2004)

## Companion methods/software paper (cited only; NOT the decision source)
- **Title:** Simulation of hybrid forest tree breeding strategies
- **Journal:** Canadian Journal of Forest Research (2004) 34(1): 195-208
- **DOI:** 10.1139/x03-181
- Describes the XSIM program (generates two related outcrossing tree species, settable genetic correlation
  between parental and hybrid performance, BLUP across ancestral + progeny of both parents and hybrid).

## DOI retarget note (IMPORTANT)
- The build queue originally referenced **DOI 10.1139/x03-181** (the methods/software paper, pp.195-208).
- The case was **RETARGETED to DOI 10.1139/x03-180** (the results/decision paper, pp.209-220), because that
  paper contains the four-strategy comparison (RRS, RRS-SF, SYN, PSS) and the cost-effectiveness
  recommendation that constitute the AI4B decision. The methods paper (x03-181) is retained only as the
  engine (XSIM) description.

## Engine naming note (IMPORTANT — anachronism trap)
- The engine is the authors' bespoke **"XSIM (Kerr et al. 2004)"**, a 2004 forest-genetics simulator.
- This is **NOT** the later (2015) "XSim" animal-breeding simulator (Cheng et al.); the shared name is
  coincidental. The case is filed under the `XSim/` bucket for organizational consistency with the queue
  label, but the model-input files, case overview, and reviewer package all explicitly distinguish the two.

## Open-access status and archival exception (MARKED)
- **Open-access status:** NON-open-access. 2004 NRC Research Press / Canadian Science Publishing. No PMCID.
  Publisher landing page is bot-walled; no green/gold OA copy was located.
- **PDF on disk:** NONE. **Marked exception: full-text PDF pending manual archive.**
- **Consequence:** this case is built from the ABSTRACT and public bibliographic/descriptive information
  only. All quantitative per-strategy results, figures/tables, and the exact genetic-structure grid remain
  in the paywalled full text and are recorded as NOT_AVAILABLE in
  `../literature_reference/candidate_results.csv`. Reviewer findings in `reference_summary.md` and
  `important_discussion.txt` are drawn from and clearly labelled as based on the abstract (paraphrase, not
  verbatim, since no full text is available to quote).

## Files on disk
| File | Description |
|---|---|
| source_manifest.md | (this file) Provenance, DOI retarget, engine distinction, and non-OA exception. |
| (paper.pdf) | ABSENT — full text is non-OA; pending manual archive. |

## Figures
- **`../literature_reference/result_figures/` is EMPTY** — the full text and its figures are non-OA and not
  archived. **`../model_input/input_images/` is intentionally EMPTY** — no leak-free design schematic available.

## Code availability
- No public code repository. XSIM is the authors' bespoke simulator (described in the companion methods
  paper x03-181) and is not distributed.

## Retrieval report
```json
{
  "pdf": {"ok": false, "reason": "non-open-access (2004 NRC Research Press); no green/gold OA copy located; marked exception: PDF pending manual archive", "tried": ["cdnsciencepub.com/doi/10.1139/x03-180"]},
  "supp": {"ok": false, "reason": "no PMCID; full text not accessible"},
  "code": {"ok": false, "reason": "bespoke XSIM simulator, not distributed"},
  "doi_retarget": {"queue_doi": "10.1139/x03-181 (methods paper)", "case_doi": "10.1139/x03-180 (results/decision paper)"},
  "engine_note": "XSIM (Kerr et al. 2004) forest simulator; distinct from 2015 XSim (Cheng et al.)"
}
```
