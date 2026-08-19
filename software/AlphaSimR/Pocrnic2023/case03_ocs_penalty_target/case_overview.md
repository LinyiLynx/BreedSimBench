# AlphaSimR_Pocrnic2023.case03_ocs_penalty_target

- Publication: Assessment of long-term trends in genetic mean and variance after the introduction of genomic selection in layers: a simulation study
- DOI: 10.3389/fgene.2023.1168212
- Grade: B
- Atomic question: With 120 sires fixed, which gain-versus-coancestry target maximizes long-term conversion efficiency: genomic truncation without an OCS penalty, GOCS at 45 degrees, or GOCS at 65 degrees?
- Decision variable: `gain_coancestry_penalty_target`
- Candidate/domain: GTS_no_ocs, GOCS_45deg, GOCS_65deg
- Primary metric: conversion_efficiency; slope of achieved genetic gain regressed on lost genic standard deviation, averaged across replicates; selection candidates over the 20-year evaluation trajectory; regression over evaluation years 11 through 30
- Horizon: 10-year shared burn-in followed by 20 evaluation years (30 years total).
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

The layer genome and breeding cohorts are representable, but production has no generic optimal-contribution solver, trigonometric gain-versus-coancestry target, sex-specific contribution realization, or runtime qualification for this optimization form.
