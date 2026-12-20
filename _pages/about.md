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

I am a **hydrogeologist and geological engineer** and an **Erasmus Mundus Scholar** in the
[Joint Master's in Groundwater and Global Change](https://www.groundwatermaster.eu/) at Instituto Superior Técnico, Universidade de Lisboa.
I hold a BSc in Geological Engineering from UMaT, Ghana, as a
[Pecan Inspire Scholar](https://pecanenergies.com/media-centre/pecan-energies-and-partners-award-scholarships-to-outstanding-ghanaian-students-under-flagship-initiative/).

### Research direction

**Explainable, uncertainty-aware groundwater modelling.** A calibrated groundwater model is never unique: many aquifer models fit the data,
and each can explain the same forecast differently. I combine MODFLOW 6 and PEST++ with machine-learning surrogates, explainable AI and
conformal prediction to ask how far we can trust those explanations, and which measurements would make them trustworthy.
[More]({{ '/projects/research_explainable_groundwater/' | relative_url }})

### Recent work

Conformal prediction for slope stability and subgrade bearing capacity; explainable ML for the residual strength of clay soils
([web app](https://geotechnical01.streamlit.app/)); basin morphometry and flood and landslide susceptibility mapping in Ghana.

### Field experience

Borehole logging, piezometric and pore-pressure monitoring, embankment stability and groundwater flow modelling with the Water Resources
Commission of Ghana; hydrochemical and isotopic aquifer characterisation with Ghana Water Company.

### Tools and service

Reviewer for _Heliyon_ (Elsevier). Developer of the [Kriging Tools](https://plugins.qgis.org/plugins/kriging_plugin/) and
[Auto LULC](https://plugins.qgis.org/plugins/auto_lulc/) QGIS plugins.

{% include figure.liquid loading="eager" path="assets/img/groundwater_system.jpg" title="Hydrogeological cross-section" class="img-fluid rounded z-depth-1" caption="Hydrogeological cross-section" %}

### Research interests

- Explainable, uncertainty-aware groundwater modelling (MODFLOW 6, PEST++, ML surrogates, XAI)
- Groundwater flow and solute transport modelling; aquifer characterisation
- Hydrochemistry and isotope hydrology for recharge and contaminant source assessment
- Groundwater resources under climate and land use change
- Slope stability, seepage and geotechnical risk in mining and embankment settings
- Uncertainty quantification, including spatio-temporal conformal prediction, and explainable ML in the geosciences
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
