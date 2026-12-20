---
layout: page
title: Explainable, uncertainty-aware groundwater modelling
description: Current direction. How much should we trust a machine-learning explanation of a groundwater forecast?
importance: 0
category: research
---

_Current research direction (from December 2026). This page sets out the question I am building towards and how I plan to test it; results will be added as the work progresses._

### The question

Calibrating a groundwater model to field data (history matching) never gives one "true" aquifer. It gives a whole **ensemble of models that
all fit the observations equally well**. Hydrologists call this _equifinality_; machine-learning researchers call it the _Rashomon effect_ or
_underspecification_. Each of those plausible aquifers can give a different answer to the question "what drives this forecast?".

Explainable AI tools such as SHAP are now routinely applied to groundwater models and their machine-learning surrogates, but almost always to
a single model. My aim is to treat an explanation as **uncertain in its own right**: measure how much attributions vary across a
history-matched ensemble, separate the part that comes from real uncertainty about the aquifer from the part that comes from surrogate error
or estimator noise, and ask **which measurements would make the model's reasoning trustworthy**, not just its forecasts.

### Research questions

1. How much do attributions of a groundwater forecast (heads, baseflow, streamflow depletion) vary across a history-matched posterior
   ensemble compared with the prior, and how much of that spread is aquifer uncertainty, surrogate error and estimator noise?
2. Do surrogate-based SHAP rankings agree with physics-based baselines such as Sobol' indices and Shapley effects of the full model, FOSM
   parameter contributions and adjoint sensitivity maps? When they disagree, which step of the explanation chain failed?
3. How do interventional and observational Shapley values differ under the parameter correlations that history matching creates?
4. Which observations most reduce _explanation_ uncertainty, and is that the same set that most reduces _forecast_ uncertainty?

### Approach

- **Synthetic benchmark first.** A Freyberg-type MODFLOW 6 model with a known "true" field, synthetic observations and forecasts.
- **Prior and posterior ensembles.** Geostatistical priors (variograms, Karhunen–Loève fields) and history matching with PESTPP-IES, with
  linear (FOSM) analysis as the reference.
- **Surrogates and explanations.** Machine-learning emulators validated by coverage on spatial and scenario hold-outs (including conformal
  prediction), then SHAP, integrated gradients and Shapley effects computed for each ensemble member.
- **Analysis.** Variance decomposition of attributions, rank stability across members, agreement with physics-based sensitivity, and an
  "explanation data worth" analysis that extends FOSM data worth from forecasts to explanations.
- **Real case study** once the method is proven on the benchmark.

This builds directly on my earlier work combining [conformal prediction and explainable ML]({{ '/projects/research_slope_stability/' | relative_url }}) for
geotechnical problems, and on my experience with groundwater monitoring and flow modelling in Ghana.

### Toolchain

MODFLOW 6 and FloPy; PEST++ (GLM, IES, SEN) and pyEMU; GSTools; SALib; scikit-learn, PyTorch and GPyTorch; shap and Captum; MAPIE for
conformal prediction.

### Learning plan

I am working through a structured 24-week curriculum covering groundwater flow physics, how MODFLOW solves it, inverse problems and
calibration, geostatistics, Bayesian uncertainty quantification, global sensitivity analysis, surrogate modelling and the theory of
explainable AI, with a coded milestone for each module (for example, my own finite-volume solver checked against MODFLOW, and a FOSM vs.
ensemble vs. MCMC comparison on the Freyberg model).

**Key reading:** Beven (2006) on equifinality; Fisher et al. (2019) and D'Amour et al. (2020) on Rashomon sets and underspecification;
White et al. (2020) on PEST++.
