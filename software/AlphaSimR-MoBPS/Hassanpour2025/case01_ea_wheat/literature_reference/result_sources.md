# Result Sources — Hassanpour et al. 2025 (page / figure / table map)

**REVIEWER-ONLY.** Locates every reported result in the source PDF so a reviewer can verify
the values in `candidate_results.csv` and `reference_summary.md`. Page numbers are PDF pages.
Source: bioRxiv 10.1101/2025.05.01.651521 (all-rights-reserved preprint; NON-OA exception).

---

## Scenario 1 — Wheat LINE program, gain-only objective (AlphaSimR v1.5.3)

| Result | Value | Location | value_status |
|---|---|---|---|
| Genetic-gain increase vs baseline (year 20) | +32.6% | Narrative p28→p29; **Fig. 6A** (p29) | REPORTED_EXACT |
| Genetic-variance reduction (rel. year 1), EA | 73% | Narrative p29; **Fig. 6B** (p29) | REPORTED_EXACT |
| Genetic-variance reduction (rel. year 1), baseline | 43% | Narrative p29; **Fig. 6B** (p29) | REPORTED_EXACT |
| Optimized design parameters (n_Cross 401, n_DH 14, n_Cross×n_DH 5614, n_PYT 407, n_AYT 230, n_EYT 14, n_ParentsReplace 46=92%) | see values | **Table 6** (p29), "EA gain breeding scheme" column | REPORTED_EXACT |
| EA convergence (line) | stabilizes ~iter 50–90 | **Fig. S1A** (referenced p28) | NOT_AVAILABLE (graphical) |

## Scenario 2 — Wheat LINE program, gain+diversity objective (AlphaSimR v1.5.3)

| Result | Value | Location | value_status |
|---|---|---|---|
| Genetic-gain increase vs baseline (year 20) | +4.5% | Narrative p30; **Fig. 6A** (p29) | REPORTED_EXACT |
| Remaining-diversity increase vs baseline | +9% | Narrative p30; **Fig. 6B** (p29) | REPORTED_EXACT |
| Optimized design parameters (n_Cross 275, n_DH 32, n_Cross×n_DH 8800, n_PYT 677, n_AYT 26, n_EYT 5, n_ParentsReplace 10=20%) | see values | **Table 6** (p29), "EA diversity breeding scheme" column | REPORTED_EXACT |

## Scenario 3 — Wheat HYBRID program, discounted-gain objective (MoBPS v1.11.64)

| Result | Value | Location | value_status |
|---|---|---|---|
| Additional genetic gain, female side (year 20) | +8.8% | Narrative p32; **Fig. 10A** (p32) | REPORTED_EXACT |
| Additional genetic gain, male side (year 20) | +4.5% | Narrative p32; **Fig. 10B** (p32) | REPORTED_EXACT |
| Heterozygosity year 20, EA | 28.4% | Narrative p33; **Fig. 12** (p34) | REPORTED_EXACT |
| Heterozygosity year 20, baseline | 29.8% | Narrative p33; **Fig. 12** (p34) | REPORTED_EXACT |
| Heterozygosity year 0 (both) | 30.5% | Narrative p33; **Fig. 12** (p34) | REPORTED_EXACT |
| Optimized design parameters (rep_TC2_YTf FALSE; n_Cross_f 24, n_Cross_m 87; n_DH_f 11052, n_DH_m 9469; n_OBS3f 15, n_OBS3m 21; recycling shares f 0.42/0.21/0.17, m 0.55/0.10/0.15) | see values | **Table 7** (p31) | REPORTED_EXACT |
| Selection intensity (i) per step + cumulative ΔG (female 1.97 EA / 1.94 base; male 1.91 EA / 1.79 base) | see values | **Table 8** (p33) | REPORTED_EXACT |
| rep_TC2_YTf exclusion fixed from iteration 14 | qualitative | **Fig. S4A / S5** (p32) | REPORTED_EXACT (narrative) |
| EA convergence (hybrid) | ~iteration 75; rep_TC2 fixed iter 14 | **Fig. S3** (referenced p28) | NOT_AVAILABLE (graphical) |

---

## Design / setup locations (for context verification, not results)

| Item | Location |
|---|---|
| EA framework procedure diagram | Fig. 1 (p9) |
| Wheat line scheme diagram | Fig. 2 (p11) → `model_input/image_01_line_scheme.png` |
| Line baseline costs | Table 1 (p11) |
| Line design-parameter ranges | Table 2 (p14) |
| Line budget constraint (504,000 $/cycle) | p11–13 (`n_Cross·n_DH·45 + n_PYT·100 + n_AYT·750 + n_EYT·1000 ≤ 504000`) |
| Wheat hybrid scheme diagram | Fig. 3 (p17) → `model_input/image_02_hybrid_scheme.png` |
| Hybrid baseline costs/features | Table 3 (p18) |
| Hybrid trait correlation matrix | Table 4 (p20) |
| Hybrid design-parameter ranges | Table 5 (p26) |
| Hybrid budget constraint (2,363,550 $/cycle) | p24–25 |
| Compute/implementation (AlphaSimR/MoBPS versions, Snakemake, SLURM) | Methods 2.3 (p28) |
| Author conclusion / recommendation | Conclusion (p39) |
| Public code repos + patent note | Data availability (p15, p17, p27, p39) |

## Result figures extracted to `result_figures/`
- `figure_06_line_genetic_trends.png` — Fig. 6 (p29), line-program panels A (gain) + B (variance), baseline vs EA gain vs EA diversity.
- `figure_10_hybrid_genetic_gain.png` — Fig. 10 (p32), hybrid-program panels A (female) + B (male) genetic gain, baseline vs EA.
- `figure_12_hybrid_diversity.png` — Fig. 12 (p34), hybrid-program heterozygosity over years, baseline vs EA (female + male).
