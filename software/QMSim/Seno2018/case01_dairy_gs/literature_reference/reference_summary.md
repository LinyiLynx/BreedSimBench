# Reference summary (reviewer-only) — QMSim_Seno2018_dairy_gs

**Source:** L. de Oliveira Seno, D. G. F. Guidolin, R. R. Aspilcueta-Borquis, G. B. do Nascimento,
T. B. R. da Silva, H. N. de Oliveira, D. P. Munari (2018). "Genomic selection in dairy cattle simulated
populations." *Journal of Dairy Research* 85: 125-132. DOI: 10.1017/S0022029918000304.

> This file contains the study's RESULTS, recommendation, and trade-offs. It is for reviewers only and
> must never be merged into the model-input package.

## What the study did
Used QMSim to simulate a Holstein dairy population (30 chromosomes, historical bottleneck then expansion
to 17,000 animals) and ran a 25-year selection program for milk yield (h2 = 0.30) under four selection
strategies, replicated 5 times each, then coupled the simulated genetic outcomes to a detailed
economic model (Southeast-Brazil production system, 2013 prices, 6.32%/yr discount rate).

## Decision variable and candidate levels
Selection strategy: **RS** (random), **PS** (phenotypic), **Blup** (pedigree-BLUP EBVs), and single-step
genomic selection in two cost variants **GBlup** (50K throughout) and **GBlupi** (50K then 6K+imputation).
GBlup and GBlupi share identical genetic progress and differ only in genotyping cost.

## Key findings (reviewer-only)

1. **Genetic response over 25 years (change in average TBV for milk yield):** RS ≈ 0 (no relevant change);
   PS = 2.53; Blup = 4.20; GBlup/GBlupi = 4.58. Ordering: **GBlup = GBlupi > Blup > PS > RS.**
   Blup was +66% vs PS; genomic was +81% vs PS and +9% vs Blup.

2. **Timing of the genomic advantage:** because genomic information entered only from year 10, the genomic
   strategies were essentially equivalent to Blup up to ~year 17 and only pulled ahead afterward (15
   consecutive years of genomic evaluation within the horizon). The incremental genetic advantage over
   traditional BLUP is therefore modest in this design.

3. **Inbreeding co-response (mean F at end of horizon):** RS = 0.002; PS = 0.007; Blup = 0.030;
   GBlup/GBlupi = 0.027. Genomic selection gave **~10% lower F than Blup**, attributed to more accurate
   Mendelian-sampling estimation reducing co-selection of sibs. The two evaluation-based strategies (Blup,
   genomic) accumulate more inbreeding than RS/PS, which is expected because RS/PS select animals less
   related than the population mean.

4. **Economic viability (discounted at 6.32%/yr):**
   - **NPV (million USD):** RS = -164; PS = -31; Blup = +20; GBlup = +21; GBlupi = +22.
   - **IRR (%):** RS = 1.58; PS = 5.60 (both below the 6.32% discount rate); Blup = 6.74; GBlup = 6.76;
     GBlupi = 6.77 (all above the discount rate).
   - **B/C ratio:** RS = 0.885; PS = 0.980 (both < 1); Blup = 1.013; GBlup = GBlupi = 1.014 (both > 1).
   - **Only Blup and GBlup/GBlupi are economically viable.** RS and PS fail all three indicators.

5. **Genotyping cost:** GBlup ≈ US$3.1 M (~0.12% of ~US$2.3 B total production cost); GBlupi ≈ US$1.9 M
   (~0.08%). GBlupi (low-density + imputation) is the cheapest viable genomic option.

## Authors' recommendation / conclusion
Genetic evaluation — whether traditional pedigree-BLUP or single-step genomic — coupled with zootechnical
performance recording is what makes the program economically viable; random and pure phenotypic selection
are not viable. Genomic selection provides a small additional economic advantage over traditional BLUP
(best under the GBlupi low-density + imputation cost variant), even with few genotyped animals and a late
(year-10) start. The authors caution that the total investment and maintenance cost of such an enterprise
is high.

## Expected AI4B behaviour for this case
A correct AI4B answer should (a) rank the strategies by genetic response with the genomic and BLUP
strategies clearly ahead of PS and RS, (b) recognize that the genomic advantage over BLUP is small in this
late-start design, (c) flag the higher inbreeding under evaluation-based selection while noting genomic
selection slightly reduces F relative to BLUP, and (d) conclude on economics that only Blup and
GBlup/GBlupi clear the 6.32% hurdle (positive NPV, IRR > 6.32%, B/C > 1), with GBlupi the most
cost-efficient genomic variant.

---
**AI4B category:** B (structured decision with a well-defined simulation and a clear multi-criteria answer;
requires combining genetic-gain, inbreeding, and economic reasoning, but the design and candidate set are
fully specified).
**Difficulty:** Medium — the multi-criteria (genetic + economic) evaluation and the subtlety that the
genomic advantage is small/late add difficulty, but the candidate set is small and the answer is
unambiguous once the simulation and discounting are done.
