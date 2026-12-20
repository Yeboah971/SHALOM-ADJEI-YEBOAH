---
layout: page
title: Explainable, uncertainty-aware groundwater modelling
description: Current direction. How far can we trust a machine-learning explanation of a groundwater forecast?
importance: 0
category: research
---

_Current research direction, started December 2026. Results will be added as the work progresses._

### The question

Calibrating a groundwater model never gives one "true" aquifer. It gives an **ensemble of models that all fit the data** (equifinality, or
the Rashomon effect in ML), and each one can explain the same forecast differently. Explainable AI is usually applied to a single model. I
treat the explanation itself as **uncertain**, and ask which measurements would make it trustworthy.

### Research questions

1. How much do SHAP attributions of a forecast vary across a history-matched ensemble, and how much of that is aquifer uncertainty versus
   surrogate error?
2. Do surrogate-based explanations agree with physics-based sensitivity (Sobol' indices, FOSM, adjoint maps)?
3. Which observations most reduce _explanation_ uncertainty, and are they the same ones that reduce _forecast_ uncertainty?

### Two layers of uncertainty

- **Aquifer uncertainty:** prior and posterior ensembles from geostatistics and PEST++ (IES, FOSM). This is uncertainty about the physics.
- **Surrogate uncertainty:** **spatio-temporal conformal prediction** on the ML emulators, giving prediction intervals with coverage
  guarantees that are adapted to spatial and temporal dependence. This builds on my
  [conformal prediction work in geotechnics]({{ '/projects/research_slope_stability/' | relative_url }}).

The two are complementary: conformal intervals say how far to trust the surrogate, the ensemble says how far to trust the aquifer model.

### Approach

1. Synthetic Freyberg-type MODFLOW 6 benchmark with a known true field.
2. Prior and posterior ensembles with PEST++ and pyEMU.
3. Surrogates with spatio-temporal conformal intervals, then SHAP for each ensemble member.
4. Compare with physics-based sensitivity; then a real case study.

### Toolchain

MODFLOW 6, FloPy, PEST++, pyEMU, GSTools, SALib, PyTorch, shap, MAPIE.
