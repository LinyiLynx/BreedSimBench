# Reference summary (reviewer-only) — MoBPS_Martin2024_merino_gs

**Paper:** Martin R, Pook T, Bennewitz J, Schmid M. "Genomic selection strategies for the
German Merino sheep breeding programme – A simulation study." *J Anim Breed Genet* (2025)
142:251–262. DOI 10.1111/jbg.12897. CC BY.

This file contains the ANSWERS (author findings, recommendation, trade-offs) deliberately
withheld from the model-input package. All numeric values are also in
`candidate_results.csv`; figure/table locations are in `result_sources.md`.

## Genetic gain (Table 2; mean true breeding value in gSD, 100 runs, after 10 cycles)
1. **All six GS (ssGBLUP) scenarios significantly increased genetic gain over the
   pedigree-BLUP reference (Ped)** for both cohorts and both traits (p<0.05).
2. **Genetic gain rose with the number of genotyped lambs**, but with **diminishing
   marginal returns**. The **largest marginal gain was Ped → GSTop25** (genotyping just
   the top 25% of male lambs): ~**+13% for both traits** in the breeding ram cohort.
3. Breeding **ram** cohort, relative gain vs Ped, health (production):
   GSTop25 +13% (+13%); GSTop50 +18% (+17%); GS100 +26% (+21%). Adding female genotyping
   (GS100+Top25 / +Top50 / +100) raised ram-cohort gain to **33–34% (health) / 30–31%
   (production)**; the three female-genotyping scenarios were **not significantly
   different from each other** on the ram side.
4. Breeding **ewe** cohort, relative gain vs Ped: male-only genotyping gave a smaller
   effect, from **+5% (health) / +4% (production)** (GSTop25) up to **+13% / +9%**
   (GS100). Adding female genotyping raised ewe-cohort gain to **+20/22/23% (health)** and
   **+17/20/20% (production)** for GS100+Top25 / +Top50 / +100. For the ewe cohort,
   genotyping 50% or all females gave significantly more gain than genotyping only 25%.
5. **Absolute** gain was larger for the higher-heritability production trait; **relative**
   gain from GS was larger for the low-heritability health trait.
6. Highest overall gain: **GS100+100** (all animals genotyped) — but on the ram side it
   was not significantly above GS100+Top25/+Top50.

## EBV accuracy (Table 3; correlation true BV vs EBV, 100 runs, after 10 cycles)
7. Accuracy increased with the number of genotyped lambs; highest in GS100+100. Accuracy
   was higher in the breeding ram/ewe cohorts than in the lamb cohorts, and higher for
   the production trait than the health trait.
8. **Male side:** largest marginal accuracy gain was **Ped → GSTop25** — male lamb cohort
   +12% (health) / +10% (production); breeding ram cohort +11% / +8%.
9. **Female side:** largest marginal accuracy gain was **GS100 → GS100+Top25** (i.e. only
   when female genotypes are first added) — female lamb cohort +11% / +11%; breeding ewe
   cohort +9% / +8%.

## Inbreeding and heterozygosity (Figures 3 & 4; 20 runs; graph-only)
10. Inbreeding rose ~linearly over the 10 cycles and was **lower in all GS scenarios than
    in the pedigree-BLUP reference**; correspondingly, **heterozygosity was higher** under
    GS. Mechanism: pedigree selection tends to pick whole families (similar EBVs), whereas
    GS enables more between-family selection and better captures the Mendelian-sampling
    term, reducing inbreeding. Differences between scenarios were small — the authors note
    10 cycles was too short (and Merino diversity too high) to resolve pronounced inbreeding
    differences. (No per-scenario table; captured as NOT_AVAILABLE in the CSV with figures
    cited.)

## Mechanism and design notes
11. Because both traits were recorded at the same time and own performance was measured,
    **generation intervals were identical across scenarios** — so gain differences arise
    purely from **higher EBV accuracy**, not from shortened generation intervals.
12. GS was **more beneficial on the male side** than the female side, because of the much
    higher male selection intensity (2% of males vs 20% of females selected) and the
    greater genetic contribution of rams (more offspring per male). Consistent with
    Granleese et al. (2019).
13. Preselecting the lambs to genotype (by parentally informed EBV) beat **random**
    selection of lambs to genotype (evaluated but not shown), and is more economically
    realistic for a low-input system.

## Author recommendation (the withheld "answer")
14. **Genomic selection (ssGBLUP) is worthwhile for German Merino sheep** and can
    substantially improve gain over pedigree-BLUP, especially for low-heritability
    (health) traits, while also slightly reducing inbreeding.
15. **Genotyping ALL animals (GS100+100) maximises absolute genetic gain and accuracy.**
    However, **genotyping the top 25% of preselected male lambs (GSTop25) has the greatest
    RELATIVE benefit** and is the most attractive from a practical/economic standpoint
    (only 25% of male lambs genotyped) in a low-input system — this is the headline
    recommendation for cost-conscious implementation.
16. The value of additionally genotyping females is limited on the male (ram) side but
    clear on the female (ewe) side.
17. **Caveat:** the authors stress that a proper **economic evaluation** (genotyping cost
    vs benefit, and transfer of gain to production herds) is needed before practical
    implementation; economics were outside this study's scope.

## Category / difficulty (reviewer note)
- **AI4B category: B/C.** Multi-level genotyping-strategy selection with an explicit
  gain-vs-cost trade-off and a male-vs-female dimension; two traits differing in
  heritability; secondary inbreeding/diversity axis.
- **Difficulty: Medium–Complex.** Seven scenarios across two design axes (proportion of
  males; whether/how many females), two cohorts, two traits, plus accuracy and inbreeding.
  The nuanced answer distinguishes "maximum absolute gain" (genotype everything) from
  "best marginal/economic choice" (GSTop25). Code public (MoBPS + Data S1 script).
