# Result Sources — Pook, Tost & Simianer (2025), MoBPS maize rapid-cycle

**Reviewer-only (Part B).** Maps every headline result used in `reference_summary.md` and
`candidate_results.csv` to its exact location in the source paper. Page numbers refer to the
published G3 PDF (`source/paper.pdf`, 11 pp). Figures are the article figures; the extracted copies
live in `result_figures/` (web-resolution supplementary versions jkaf100f2–f7).

**Citation:** Pook T., Tost M.L., Simianer H. (2025) *Optimization of recurrent rapid cycle breeding
in maize for sustained long-term genetic improvement via stochastic simulations.* G3 15(7):jkaf100.
DOI 10.1093/g3journal/jkaf100. PMC12239619. CC BY 4.0.

Units: genetic standard deviations (gSD) after 30 breeding cycles unless stated; percentages are
relative to the respective basic scenario; every scenario is the mean of 250 stochastic simulations.

---

## Baseline dynamics (the plateau / failure mode)
| Result | Value | Location |
|---|---|---|
| Baseline gains (cross / DH) after 30 cycles | 3.40 / 4.28 gSD | Results p4–5, abstract; **Fig. 2a** |
| Most gain in first ~2 cycles; per-cycle gain decays to ~0 | qualitative + curve | Results p4–5; **Fig. 2a,b** |
| Diversity (gSD) reduced after 30 cycles | ~74% | Results p4; **Fig. 3c** |
| Prediction accuracy fall (cycle 1 → 30) | 0.72 → 0.18 | Results p4; **Suppl. Fig. S5** |
| Heterozygous variants (cycle 0 → 30) | 10.9% → 1.6% | Results p4 (text) |
| Markers fixed after 30 cycles | 94.3% | Results p4 (text) |

## Training-data update (lever 1)
| Result | Value | Location |
|---|---|---|
| Phenotype crosses: cross-trait gain | 6.80 gSD (+100%) | Results p5, abstract; **Fig. 3a** |
| Phenotype crosses: DH-trait gain | 4.54 gSD (+6%) | Results p5; **Fig. 3b** |
| Phenotype crosses: prediction accuracy stabilized | ~0.55 | Results p5; **Suppl. Fig. S5** |
| Phenotype DH lines: DH-trait gain (abstract headline) | 6.95 gSD | abstract; **Fig. 3b** |
| Abstract "cross/DH" headline pairing across strategies | 6.80 / 6.95 gSD | Abstract |

## External germplasm (lever 2)
| Result | Value | Location |
|---|---|---|
| Early-cycle penalty with external material (cycles 1–3) | ~3.37 / 4.10 gSD (−1% / −4%) | Results p4; **Fig. 4** |
| On par by ~cycle 15–20, higher thereafter | qualitative + curve | Results p4; **Fig. 4a,b** |
| External + phenotype crosses: cross / DH | 9.34 (+174%) / 5.48 (+28%) gSD | Results p4; **Fig. 4** |
| External + phenotype DH: cross / DH | 6.65 (+95%) / 7.78 (+82%) gSD | Results p4; **Fig. 4** |
| Abstract best-trait pairing with external material (cross / DH) | 9.34 / 7.89 gSD | Abstract |
| Diversity retained with external material | ~60% of initial; ~12% het; ~35% fixed | Results p4 (text) |

## Mating allocation via AlphaMate (lever 3)
| Result | Value | Location |
|---|---|---|
| Baseline base: optimal angle → gain | angle 40 → 3.70 gSD (+9%) | Results p5; **Fig. 5a** |
| Phenotype-crosses base: optimal angle → gain | angle 50 → 8.71 gSD (+29%) | Results p5; **Fig. 5** (b) |
| External-material base: best angle → gain | angle 40 → 9.77 gSD (+4%) | Results p5; **Fig. 5** (c) |
| "angle ~40 best overall; lower = short-term, higher = long-term" | qualitative | Discussion p6 |

## Selection intensity (lever 4)
| Result | Value | Location |
|---|---|---|
| High intensity (10–20 F2/cycle), 3 bases | 2.86 / 5.04 / 9.09 gSD (−15% / −26% / −3%) | Results p5; **Fig. 6** |
| Basic scenario overtakes 10/20-line after ~5–7 cycles | qualitative + curve | Results p5; **Fig. 6a** |
| Lower intensity (more F2 selected) overtakes baseline after ~10–15 cycles | 3.63 gSD (+7%) | Results p5; **Fig. 6a** |
| 5 founder DH lines (two no-external bases) | 3.15 / 6.29 gSD (−7% / −7%) | Results p6; **Fig. 7** |
| 50 founder DH lines (no external material) | 3.59 / 6.98 gSD (+6% / +3%) | Results p6; **Fig. 7** |
| With external material, founder counts 10/20/30/50 ≈ equal | qualitative | Results p6; **Fig. 7** |

## Recommended coordinated strategy & trade-offs
| Content | Location |
|---|---|
| Rapid cycling valuable but needs proper design + diversity management | Discussion p5 (opening) |
| Training-data updating is of major importance; phenotype cross vs DH per target trait | Discussion p5 |
| External diversity important for long-term progress; may be skippable for pure pre-breeding (first ~15 cycles) | Discussion p5 |
| Weaker selection: lower short-term but substantial long-term gain (no external material) | Discussion p6 |
| AlphaMate OCS a "strict improvement" when no external diversity; angle ~40 best | Discussion p6 |
| Caveat: simulations tend to over-estimate diversity loss | Discussion p6 |

## Figure inventory (extracted to result_figures/)
- `figure_02_genetic_gain_per_cycle_baseline.png` — **Fig. 2**: genetic gain across (a) and per (b) cycle, F2 lines (CXF2) and DHs (CXF2-DH). Baseline dynamics / plateau.
- `figure_03_gain_and_diversity_phenotyping.png` — **Fig. 3**: genetic gain on index for crosses (a) and DHs (b) + remaining diversity for crosses (c) and DHs (d), by phenotyping strategy and anti-inbreeding action.
- `figure_04_gain_external_germplasm.png` — **Fig. 4**: genetic gain vs the no-new-material scenario for crosses (a) and DH lines (b), by amount of external diversity per cycle.
- `figure_05_gain_by_alphamate_angle.png` — **Fig. 5**: genetic gain relative to basic scenario by AlphaMate angle, for baseline (a), phenotype-DH (b), and phenotype+external (c).
- `figure_06_gain_by_selected_F2_lines.png` — **Fig. 6**: genetic gain relative to basic scenario by number of F2 lines selected per cycle, across base scenarios.
- `figure_07_gain_by_founder_DH_lines.png` — **Fig. 7**: genetic gain relative to basic scenario by number of initially selected founder DH lines, across base scenarios.
- (Fig. 1 = breeding-scheme diagram is in `model_input/image_01.png`; it is method/structure only, no outcome values.)

**Note on figure resolution:** result figures were extracted from the journal's supplementary
image set (jkaf100f2–f7, web resolution ~750 px wide). They are legible for review (axes, curves,
legends readable) but are not the 300-DPI print masters; the authoritative source remains
`source/paper.pdf`.
