---
layout: page
title: Explainable, uncertainty-aware groundwater modelling
description: Current direction. How far can we trust a machine-learning explanation of a groundwater forecast?
importance: 0
category: research
---

_Current research direction, started December 2026. This is the question I want to build on; it will grow as the work develops._

### The question

Calibrating a groundwater model never gives one "true" aquifer. It gives an **ensemble of models that all fit the data** (equifinality in
hydrology, the Rashomon effect in machine learning), and each one can explain the same forecast differently. Explainable AI is usually
applied to a single model.

**How far can we trust a machine-learning explanation of a groundwater forecast, when many different aquifers fit the same data?**

### Questions I want to explore

1. How much do explanations of a forecast vary across models that all fit the data?
2. Do machine-learning explanations agree with physics-based sensitivity of the groundwater model?
3. Which measurements would make those explanations more trustworthy?

### Tools

MODFLOW 6, FloPy, PEST++, pyEMU, GSTools, SALib, PyTorch, shap.
