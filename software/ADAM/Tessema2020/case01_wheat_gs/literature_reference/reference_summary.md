# Reference summary — ADAM_Tessema2020_wheat_gs (REVIEWER-ONLY)

> Tessema BB, Liu H, Sørensen AC, Andersen JR, Jensen J. *Strategies Using Genomic Selection to
> Increase Genetic Gain in Breeding Programs for Wheat.* Front. Genet. 2020;11:578123.
> doi:10.3389/fgene.2020.578123. Open access (CC BY 4.0).

## What the study did
1. Stochastic simulation (ADAM) of a **conventional inbred-line wheat-breeding program** running
   25 years with overlapping annual cycles (F1->F8, ~8 years/variety).
2. Compared two selection strategies: **phenotypic selection (PS)** vs **genomic selection (GS)**,
   with GS using GEBV from stage F5 onward and a reference population growing 750 genotypes/year
   (introduced at year 9 after an 8-year phenotypic burn-in).
3. Studied five levels of **genetic correlation between PYT and AYT** yield (0.1, 0.3, 0.5, 0.7,
   0.9); three traits (BVP h2=0.1, PYT h2=0.2, AYT h2=0.3, AYT the breeding goal).
4. Metrics: annual genetic gain (regress AYT true breeding value on year 9-25), selection
   accuracy, and additive genetic variance within-cycle and over the 25-year horizon. 10
   replicates/scenario.

## Headline result (the answer)
- **Genomic selection markedly increased genetic gain.** Annual genetic gain (genetic SD/yr) for
  the AYT breeding goal was **PS 0.035-0.049** vs **GS 0.183-0.186** across the five correlation
  levels — the authors summarise this as genetic gain being **"tripled" / a ~3-fold increase**
  under GS (Table 1; Abstract; Discussion).
- The gain advantage of GS held **across all five correlation levels**; the different PYT-AYT
  correlation levels did **not** produce significant differences in AYT gain, though the effect of
  correlation on **PYT** gain was visible (higher PYT-AYT correlation -> higher PYT gain under GS).
- **Selection accuracy** was higher under GS than PS, which is the mechanism driving the higher
  gain.
- **Genetic-variance trade-off:** GS eroded additive genetic variance faster than PS. By the end
  of the program (at genetic correlation 0.9) **PS retained ~40% more genetic variance than GS**.
  Within a single cycle, genetic variance rose F1->F5 (recombination) then fell with selection in
  both schemes.

## Recommendation (as stated by authors) — REVIEWER-ONLY
Genomic selection is a **promising strategy** and is recommended to increase genetic gain in
conventional wheat-breeding programs; the ~3-fold gain comes chiefly from higher selection
accuracy, but the accompanying faster loss of genetic variance should be managed for long-term
sustainability.

## Uncertainty / limitations noted
- SD of the genetic-response estimate: PS 0.310-0.378, GS 1.127-1.143 (Table 1) — GS estimates
  carry larger between-replicate SD.
- Genotyping cost of the training population is acknowledged; optimum training-population size not
  optimised here.
- No GxE assumed in yield trials.

---
### Category / difficulty (reviewer note)
- **AI4B category:** B (strategy comparison with a secondary modulating factor; a single dominant
  recommendation with a quantified effect size).
- **Difficulty:** Moderate. The primary decision (PS vs GS) has a clear, large-effect answer; the
  nuance is the correlation-level modulation (mostly affecting PYT, not the AYT goal) and the
  genetic-variance trade-off, plus correctly reading Table 1's column order (Delta_G_PS,
  Delta_G_GS, SD_GS, SD_PS).
