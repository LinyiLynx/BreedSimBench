# Reference summary (reviewer-only) — SLiM_Somo2020_cassava_selfing

> Somo M, Jannink J-L. *Incorporating selfing to purge deleterious alleles in a cassava genomic
> selection program.* bioRxiv 2020.04.04.025841 (preprint, 2020-04-05).
> doi:10.1101/2020.04.04.025841. CC0 (US Government work).

**This file contains the answer and is for reviewers only. Do NOT expose to the model.**

> **Engine:** SLiM (forward natural-selection simulator, used to build the founder population with
> realistic recessive deleterious mutations) coupled with the **BreedingSchemeLanguage (BSL)** R
> package for the breeding program. Filed under the `SLiM` engine bucket.

## 1. What was compared
Whether to insert a **generation of self-fertilization** (with phenotypic "purging" selection on
selfed S1 progeny) into a **cassava genomic-selection** program, to purge recessive deleterious
alleles. Three schemes (equal cycle time):
- **NoSelf** — no selfing; 60 GEBV-selected parents intermated at random (main selection only).
- **Self** — parents selfed (10 S1 each), S1 phenotyped as seedlings, best 5/family kept (purging
  selection), retained S1 random-mated to 1,000 outbred progeny, best 60 selected on GEBV.
- **Self+** — as Self, but S1 family means fed back into the genomic-prediction training population.

Primary metric: change in mean genotypic value over **5 GS cycles** (24 reps). Secondary axes:
founder size {200, 600, 1500}, markers/chromosome {1,200, 3,600}, selection intensity {10%/6%,
5%/3%}, and gene-action model {directional dominance, additive}.

## 2. Headline results (the answer)
Most results are **figure/text based** (Figs 1-7); the one numeric results **table is Table 2**
(inbreeding depression).

1. **Selfing raises the population mean but the picture is subtle.** Self and Self+ achieved higher
   mean genetic value than NoSelf (Fig. 1). But under directional dominance the trajectory was
   *rapid gain in cycle 1, diminished gain cycle 2, a LOSS in cycle 3, then recovery in cycles 4-5*,
   so the **net gain from generation 1 to 5 was NOT statistically significant**.
2. **Gene action matters more than the scheme.** Genomic selection was **less effective under the
   directional-dominance model** than under the additive models usually assumed in simulations.
   Under additivity the response was **steady gain** across founder sizes (Fig. 2); the gain-loss-
   recovery pattern is specific to directional dominance.
3. **Favorable alleles up, but deleterious homozygotes also up (apparent paradox).** Favorable-allele
   frequency increased with selection across all effect classes, yet deleterious-homozygote genotype
   frequency **also increased** (Fig. 3). The authors attribute this to the drop in effective
   population size during breeding (Ne ~60 vs ~500 in founders): drift causes fixation at some loci.
   The effect is stronger under **high selection intensity** (Fig. 4) and **small founder size**
   (Fig. 5), which cause more severe bottlenecks.
4. **Selfing hurts genomic-prediction accuracy over cycles.** Inserting a selfing generation
   **decreased the relatedness** between the genomic-prediction training population and the selection
   candidates, which **lowered prediction accuracy** in the selfing schemes. Purging selection was
   effective in the **first** cycle but **not in later cycles** for this reason.
5. **Inbreeding depression (Table 2, lower = better purging; SE 0.08, 24 reps).**

   | Founders | Self+ | Self | NoSelf |
   |---|---|---|---|
   | 200  | 5.24 | 4.83 | 4.84 |
   | 600  | 5.12 | 4.76 | 4.89 |
   | 1500 | 5.18 | 4.73 | 4.79 |

   **Self** gives the **lowest** inbreeding depression at every founder size; **Self+** the
   **highest**; NoSelf intermediate. The authors argue Self+ shows *greater* inbreeding depression
   not because it purges less but because the Self+ population is **less inbred** than the Self
   population. Founder-population size was **not** significantly related to inbreeding depression.
6. **Outbred improvement lower than intuited.** Selection on one-generation-selfed (partially
   inbred) individuals did increase the mean of the partially inbred population, but with only a
   **small** increase in favorable-allele frequencies, so improvement in the **outbred** population
   was **lower than might have been intuited** (Fig. 7).

## 3. What a "recommended combination" looks like
The study is **cautionary rather than a clean "do this" endorsement**. Incorporating selfing (Self)
does modestly raise the population mean and gives the lowest inbreeding depression, but under the
realistic directional-dominance model the net multi-cycle gain is not significant, purging works
only in the first cycle, and the added selfing generation *reduces genomic-prediction accuracy* by
lowering training/candidate relatedness. If selfing is used, the plain **Self** scheme is preferable
to **Self+** for purging (lowest inbreeding depression); **Self+**'s faster training-population
update does not translate into better purging. The broader message: benefits of selfing-based
purging in a GS program are **smaller and more transient than intuition suggests**, and standard
additive-model simulations **overstate** achievable gain.

## 4. Design settings (not results)
Founder genome: SLiM, mutation rate 1e-7/bp/gen, 12,000 generations, census size 500. QTL effect
classes 0.04/0.08/0.16/0.30 (S/M/L/XL), weights 4/8/16/30, favorable allele dominant (Table 1).
Standard scheme: 60 parents, 10 S1/parent, 5/family kept, 1,000 outbred, 1,200 markers/chr, 10%/6%
selection intensity, 5 cycles, 24 reps. These are placed in the model input; they are not outcomes.

---
### Category / difficulty (reviewer note)
AI4B category **B/C** (leaning C): a decision among three schemes whose "winner" is conditional and
where the scientifically important content is a set of **trade-offs and a cautionary mechanism**
(directional dominance + reduced Ne + training/candidate relatedness) rather than a single dominant
recommendation. Difficulty **Hard**: two coupled simulators (SLiM + BSL), a directional-dominance
genetic-load model, mostly figure-based results, a counter-intuitive favorable-allele-up /
deleterious-homozygote-up paradox, and an accuracy-degradation mechanism the agent must surface. The
case tests whether the agent recognises that (i) a selfing/purging generation can *lower* genomic-
prediction accuracy, (ii) additive-model simulations overestimate gain relative to directional
dominance, and (iii) the plain Self scheme purges better than Self+.
