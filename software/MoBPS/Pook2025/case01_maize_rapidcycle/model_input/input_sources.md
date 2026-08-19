# Input Sources — MoBPS_Pook2025_maize_rapidcycle (model_input provenance)

Maps each piece of the model_input package to its location in the source paper, and confirms that
NO result / recommendation content was included. Source: Pook T., Tost M.L., Simianer H. (2025).
*Optimization of recurrent rapid cycle breeding in maize for sustained long-term genetic improvement
via stochastic simulations.* G3 Genes|Genomes|Genetics 15(7):jkaf100.
DOI 10.1093/g3journal/jkaf100. PMC12239619. Open access, CC BY.

## Provenance of model_input content

| model_input element | Source location | Notes |
|---|---|---|
| Rapid-cycle scheme (409 DH -> select -> half-diallel -> ~1035 F2 -> select 30 -> 15 pairs) | Materials & methods, p2-3; Fig. 1 | Baseline scheme description; structure/counts only. |
| 3 plant-height traits (V4, V6, final), DH & cross variants | Methods, p2 | From MAZE project / Hölker et al. 2019. |
| Heritabilities & genetic/environmental correlations | Methods, p2 (Table 1) | Taken from Hölker et al. 2019; Table 1 values are trait-model inputs, not results. |
| QTL architecture (500 add, 500 dom, 100 qual-epi, 100 quant-epi per trait) | Methods, p2 | MoBPS n.additive/n.dominant/n.qualitative/n.quantitative. |
| Selection index (equal weight on 3 traits) | Methods, p3 | Index definition. |
| 30-cycle horizon | Methods, p3 | Long-term focus. |
| Lever 1: training-data update {none / crosses (2-cyc lag) / DH (200 of 1035, 4-cyc lag)} | Methods "Additional phenotyping", p3 | Options and lags described as design choices. |
| Lever 2: external material share {10/20/30/50/70/100 %} | Methods "Introducing new genetic material", p3 | Baseline 20%; ranges are design inputs. |
| Lever 3: AlphaMate angle TargetDegrees {10..70} | Methods, p3 | Optimum-contribution selection; LimitContributionsMax=1; 15 mating pairs. |
| Lever 4: selection intensity (founder DH 5-50; F2 per cycle 10-200) | Methods "Selection intensity", p3-4 | Baselines 10 and 30 respectively. |
| Evaluation metrics (gain gSD, diversity variance, %het, %fixed, prediction accuracy) | Methods "Evaluation metrics", p4 | Metric DEFINITIONS only (no values). |
| 250 simulations per scenario | Methods, p4 | Replication count (neutral method detail). |
| Software versions (MoBPS v1.9.06, AlphaMate v0.2.0) | Data availability, p8 | Reproducibility. |
| `image_01.png` | Figure 1 (supplementary `jkaf100f1.jpg`) | Schematic overview of the rapid-cycle scheme. Method diagram only; media-checked leak-free (only population counts / stage labels: 409, 10, 45, 1035, 30, 15 pairs — NO gSD/percent/accuracy result values). |

## Leak-avoidance confirmation
The following were DELIBERATELY EXCLUDED from model_input (they live only in
`literature_reference/`):
- All realized genetic-gain values (gSD) for every scenario and their percentage changes.
- The optimal AlphaMate angle per base scenario and the associated gains.
- The optimal / trade-off number of selected F2 lines and founder DH lines and their gains.
- All genetic-diversity outcome values (variance reduction %, % heterozygous, % fixed markers) and
  prediction-accuracy values.
- Figures 2-7 (genetic-gain and diversity curves), which display outcome values.
- The abstract's headline numbers (e.g. gains after 30 cycles with/without phenotyping, and with
  introduced material).

## Notes
- The baseline counts that DO appear in model_input (409 founders, ~1035 F2/cycle, select 30, 15
  mating pairs, baseline 10 DH / 20% external / angle sweep) are SCHEME-DESIGN inputs (they define
  the program and the search ranges), not results — they do not reveal which setting performs best.
- Table 1 (heritabilities/correlations) is a trait-model INPUT taken from prior literature (Hölker
  et al. 2019); it is part of the simulation setup, not an outcome of this study, so its use in
  context is appropriate. The table itself is not reproduced as an image in model_input.
- The scheme is a pre-breeding / landrace-enhancement example, explicitly "not directly transferable
  to a commercial breeding program" (authors' caveat).
