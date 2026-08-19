# AlphaSimR_Kang2025.case01_tg_strategy_by_gxe

- Publication: Genomic selection strategies to overcome genotype by environment interactions in biosecurity-based aquaculture breeding programs
- DOI: 10.1186/s12711-025-00949-3
- Grade: C
- Atomic question: For each reported initial NE-CE genetic correlation, which selective-genotyping strategy for 50 TG animals maximizes cumulative CE body-weight genetic gain from G0 to G30 when ssGBLUP and 50 SG genotypes per family are fixed?
- Decision variable: `tg_selective_genotyping_strategy`
- Candidate/domain: RAN, TOP, T&B
- Primary metric: cumulative_genetic_gain_bodyweight_CE; mean across 10 replicates; nucleus population evaluated for commercial-environment breeding value; generation G30 relative to G0
- Horizon: 31 generations, G0 through G30.
- Evaluation scenarios: 3

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution requires sexed aquatic animals in full-sib families, a biosecurity-preserving TG/SG split, two genetically correlated environments, selective genotyping feeding ssGBLUP, and optimum-contribution mating. The current architecture cannot represent this joint population and information-flow state.
