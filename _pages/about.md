---
layout: about
title: about
permalink: /
subtitle: Hydrogeologist · Geological Engineer · Erasmus Mundus Scholar (MSc Groundwater and Global Change)

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p>Instituto Superior Técnico</p>
    <p>Universidade de Lisboa</p>
    <p>Lisbon, Portugal</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

I am a **hydrogeologist and geological engineer** working on groundwater systems, hydro-environmental processes and geohazards. As an
**Erasmus Mundus Scholar**, I am pursuing the [**Joint Master's in Groundwater and Global Change: Impact and Adaptation**](https://www.groundwatermaster.eu/) at Instituto
Superior Técnico, Universidade de Lisboa. I hold a BSc in Geological Engineering from the University of Mines and Technology (UMaT),
Tarkwa, Ghana, completed as a
[Pecan Inspire Scholar](https://pecanenergies.com/media-centre/pecan-energies-and-partners-award-scholarships-to-outstanding-ghanaian-students-under-flagship-initiative/).

My research couples **field characterisation, numerical modelling and statistical learning** to quantify subsurface behaviour and its
uncertainty. Recent work includes conformal prediction for slope stability and subgrade bearing capacity, explainable machine learning for
the residual shear strength of clay soils (deployed as a free [web app](https://geotechnical01.streamlit.app/) that predicts the residual
friction angle from soil index properties), DEM-based basin morphometry of the Pra, Tano, Ankobra and Bia river basins, and GIS-based flood
and landslide susceptibility mapping in southern Ghana.

**Where I am heading.** I am now building towards **explainable, uncertainty-aware groundwater modelling** that joins process-based
models (MODFLOW 6, PEST++) with machine learning. Calibrating a groundwater model yields many aquifer models that fit the data equally well,
and each can explain the same forecast differently. My question is how far we should trust a machine-learning explanation of a groundwater
forecast, and which measurements would make it trustworthy. [Read more about this direction]({{ '/projects/research_explainable_groundwater/' | relative_url }}).

With the Groundwater and Dam Safety Unit of the Water Resources Commission of Ghana, I carried out borehole logging and lithological
characterisation, monitored piezometric heads and pore-water pressures, assessed embankment stability under varying hydraulic
conditions, and supported groundwater flow and contaminant transport simulations. Earlier, at Ghana Water Company, I worked on the
hydrochemical and isotopic characterisation of aquifers, including principal component analysis of groundwater isotopic data to constrain
recharge sources and fluoride provenance.

I serve as a reviewer for _Heliyon_ (Elsevier) and develop open geospatial tools, including the
[Kriging Tools](https://plugins.qgis.org/plugins/kriging_plugin/) (ordinary and universal kriging with variogram diagnostics) and
[Auto LULC](https://plugins.qgis.org/plugins/auto_lulc/) QGIS plugins.

{% include figure.liquid loading="eager" path="assets/img/groundwater_system.jpg" title="Hydrogeological cross-section" class="img-fluid rounded z-depth-1" caption="Hydrogeological cross-section" %}

### Research interests

- **Explainable, uncertainty-aware groundwater modelling:** MODFLOW 6, history matching and Bayesian UQ (PEST++), ML surrogates and XAI
- Groundwater flow and solute transport modelling; aquifer characterisation
- Hydrochemistry and isotope hydrology for recharge and contaminant source assessment
- Groundwater resources under climate and land use change
- Slope stability, seepage and geotechnical risk in mining and embankment settings
- Uncertainty quantification (conformal prediction) and explainable machine learning in the geosciences
- Geospatial analysis: DEM morphometry, geostatistics (kriging), flood and landslide susceptibility

### Skills

<div class="skills-table" markdown="1">

| Area                | Methods and tools                                                                                                            |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Hydrogeology        | Piezometric and pore-pressure monitoring, groundwater flow and contaminant transport modelling                               |
| Hydrochemistry      | Physicochemical and microbiological water analysis, isotopic data interpretation, multivariate statistics (PCA)              |
| Engineering geology | 3D limit-equilibrium and FE slope analysis (Rocscience Slide3, RS3); UCS, BTS, triaxial, direct shear and point load testing |
| Field geology       | Borehole and core logging, lithological and rock-face mapping, geochemical sampling, auger drilling QA/QC                    |
| Geospatial analysis | ArcGIS Pro, QGIS (PyQGIS plugin development), SRTM DEM morphometry, kriging, Landsat / Sentinel-2 LULC                       |
| Data science        | Python, scikit-learn, TensorFlow / Keras, conformal prediction, SHAP and other XAI methods                                   |

</div>
