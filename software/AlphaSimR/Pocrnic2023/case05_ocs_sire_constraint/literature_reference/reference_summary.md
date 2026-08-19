# Reviewer reference - AlphaSimR_Pocrnic2023.case05_ocs_sire_constraint

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Assessment of long-term trends in genetic mean and variance after the introduction of genomic selection in layers: a simulation study
- DOI: 10.3389/fgene.2023.1168212
- Atomic decision: `ocs_sire_count_constraint`
- Primary endpoint: conversion_efficiency; slope of achieved genetic gain regressed on lost genic standard deviation, averaged across replicates; selection candidates over the 20-year evaluation trajectory; regression over evaluation years 11 through 30

## Literature answer

- Supported winner set: fixed_120_sires
- Ranking groups: fixed_120_sires > optimized_20_to_200_sires
- Answer status: REPORTED_EXACT_SINGLE_WINNER
- Interpretation: For conversion efficiency, fixed_120_sires wins 66.4 to 47.6, despite the unconstrained solution's higher terminal gain.

## Statistical and scientific caveats

- The declared conversion-efficiency endpoint is essential: terminal gain alone reverses the ranking (21.1 versus 17.6).
- The unconstrained candidate's 20 sires is a realized average, not an independently fixed decision level.

## Current capability grade

- Grade B: Faithful execution needs a generic genomic optimal-contribution solver that can either constrain sire count or optimize it within biological limits, followed by exact sex-specific contribution realization. Those reusable capabilities and qualifications are absent from production.
