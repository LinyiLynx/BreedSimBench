# Input sources — XSim_Kerr2004_forest_hybrid

Documents provenance of the model-input package and confirms no result, ranking, or author recommendation
has leaked into it.

## Source publication (decision/results paper)
- **Title:** Simulation of the comparative gains from four different hybrid tree breeding strategies
- **Authors:** R. J. Kerr, M. J. Dieters, B. Tier (with H. S. Dungey)
- **Journal:** Canadian Journal of Forest Research (2004) 34(1): 209-220
- **DOI:** 10.1139/x03-180
- **Open-access status:** NON-open-access (2004, NRC Research Press / Canadian Science Publishing). No PMCID.
  No full-text PDF archived on disk. This package is built from the ABSTRACT and public descriptive
  information; see `../source/source_manifest.md` for the DOI/engine notes and the marked non-OA exception.

### Companion methods paper (software description, cited only, not the decision source)
- "Simulation of hybrid forest tree breeding strategies", Can. J. For. Res. 34(1): 195-208, DOI 10.1139/x03-181.
  This describes the bespoke "XSIM" simulator. The AI4B decision case targets the RESULTS paper (x03-180),
  not this methods paper. (The build queue originally referenced x03-181; the case was retargeted to
  x03-180 because that is the paper containing the strategy-comparison decision.)

## Provenance of each model-input element

| Model-input element | Source | Notes |
|---|---|---|
| Objective / decision framing (prompt.txt) | Abstract (x03-180) + methods paper description | Rephrased into an open decision; no outcome disclosed. |
| Engine = bespoke "XSIM (Kerr et al. 2004)" | Companion methods paper x03-181 | Engine is an input. Explicitly distinguished from the unrelated 2015 "XSim". |
| Two related outcrossing species + hybrid; settable pure<->hybrid genetic correlation; BLUP across ancestral+progeny | Abstract + methods paper | Genetic-model design inputs. |
| Additive vs. dominance/epistatic variance partition varied across scenarios | Abstract | Scenario-design input. |
| Four strategies RRS / RRS-SF / SYN / PSS and their definitions | Abstract | Decision-variable levels. |
| RRS-SF roughly halves generation interval via forward selection | Abstract / methods | Design property of the strategy, not a result. |
| Metric = cost-effective genetic gain per unit time | Abstract (title + framing) | Objective/metric definition, not a value. |

## Input images
- **`input_images/` is intentionally EMPTY for this case.**
- The full text (and therefore any results/design figures) is non-open-access and not archived; no
  leak-free design/workflow schematic is available to supply as a model input. No figure is included.

## Leak-avoidance confirmation
The following categories exist in the source but are DELIBERATELY EXCLUDED from this model-input package
(named by category only; no values, directions, or rankings given). Reviewer copies are in
`../literature_reference/`.

- **Which strategy is most cost-effective, and over what part of the genetic-structure space** (the ranking
  of the four strategies and the specific genetic conditions favouring each) — withheld; reviewer copy in
  `reference_summary.md` and `candidate_results.csv`.
- **The fallback strategy** identified by the authors where the top choice loses its advantage — withheld;
  reviewer copy in `reference_summary.md`.
- **The direction of the effect of the genetic architecture** (how additive vs. dominance variance and the
  pure<->hybrid correlations shift the winner) — withheld; reviewer copy in `reference_summary.md`.
- **The authors' overall recommendation/conclusion** — withheld; reviewer copy in `reference_summary.md`.

No sentence in `prompt.txt`, `context.txt`, or `optimization_task.json` states which strategy is best, under
which conditions, or the direction of any comparison. The task is posed strictly as an open, genetic-structure-
conditional decision to be derived from simulation.
