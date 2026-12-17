## Estimating Missed Emergency Department Hospitalizations in Massachusetts During COVID-19

M.S. Biostatistics thesis, UMass Amherst (2025), in partnership with the Massachusetts Department of Public Health.

## Overview
Using weekly emergency department admissions from January 2019 to January 2025 across nine ICD-10 categories, this project estimates how many ED hospitalizations were missed during the COVID-19 pandemic.

## Methods
- Adapted the `excessmort` R package, rewriting its functions to detect deficits instead of excess
- Quasi-Poisson expected count models with trend and Fourier seasonality
- Spline models for deficits over time

## Key findings
- About 123,941 missed ED hospitalizations from March 2020 to December 2024
- Pneumonia (72% of a typical year) and infectious respiratory admissions (57%) were hit hardest; renal admissions were affected least (9%)

## Data
The MDPH data are not publicly available and are not included in this repository.

## Tools
R, excessmort, tidyverse
