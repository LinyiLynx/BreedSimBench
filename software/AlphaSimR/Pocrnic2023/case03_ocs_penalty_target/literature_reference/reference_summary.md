# Reviewer reference - AlphaSimR_Pocrnic2023.case03_ocs_penalty_target

> Reviewer-only answer material. Do not expose this directory to the model.

- Source: Assessment of long-term trends in genetic mean and variance after the introduction of genomic selection in layers: a simulation study
- DOI: 10.3389/fgene.2023.1168212
- Atomic decision: `gain_coancestry_penalty_target`
- Primary endpoint: conversion_efficiency; slope of achieved genetic gain regressed on lost genic standard deviation, averaged across replicates; selection candidates over the 20-year evaluation trajectory; regression over evaluation years 11 through 30

## Literature answer

- Supported winner set: GOCS_65deg
- Ranking groups: GOCS_65deg > GOCS_45deg > GTS_no_ocs
- Answer status: REPORTED_EXACT_SINGLE_WINNER
- Interpretation: GOCS_65deg is the conversion-efficiency winner: 75.0 versus 66.4 for GOCS_45deg and 60.9 for GTS.

## Statistical and scientific caveats

- Do not replace conversion efficiency with terminal genetic gain: that would favor GTS and answer a different question.

## Current capability grade

- Grade B: The layer genome and breeding cohorts are representable, but production has no generic optimal-contribution solver, trigonometric gain-versus-coancestry target, sex-specific contribution realization, or runtime qualification for this optimization form.
