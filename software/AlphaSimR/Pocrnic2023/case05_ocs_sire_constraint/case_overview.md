# AlphaSimR_Pocrnic2023.case05_ocs_sire_constraint

- Publication: Assessment of long-term trends in genetic mean and variance after the introduction of genomic selection in layers: a simulation study
- DOI: 10.3389/fgene.2023.1168212
- Grade: B
- Atomic question: At a 45-degree gain-versus-coancestry target, does constraining GOCS to 120 sires or allowing UGOCS to choose 20–200 sires maximize conversion efficiency over the 20-year evaluation?
- Decision variable: `ocs_sire_count_constraint`
- Candidate/domain: fixed_120_sires, optimized_20_to_200_sires
- Primary metric: conversion_efficiency; slope of achieved genetic gain regressed on lost genic standard deviation, averaged across replicates; selection candidates over the 20-year evaluation trajectory; regression over evaluation years 11 through 30
- Horizon: 10-year 120-sire burn-in followed by 20 evaluation years (30 years total).
- Evaluation scenarios: 1

## Scope

This directory is one independently executable and independently scoreable decision. Other factors from the publication are fixed here or represented by sibling cases.

## Current AI4B-V3 executability

Faithful execution needs a generic genomic optimal-contribution solver that can either constrain sire count or optimize it within biological limits, followed by exact sex-specific contribution realization. Those reusable capabilities and qualifications are absent from production.
