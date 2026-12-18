---
permalink: /research/
title: ""
author_profile: true
---


# Research Overview

My research uses geospatial data science and AI to characterize flood and dam-failure hazards and the buildings and communities exposed to them. I combine observation-based flood modeling and dam-breach inundation modeling with building-use and neighborhood information to support exposure assessment and hazard preparedness.

# Current Projects 

- ***Dam-breach hazards and preparedness*** (NSF I-GUIDE Aging Dams Convergence Project): Leading the development of a physics-guided deep learning surrogate for dam-breach inundation mapping, using dam-breach inundation maps harmonized from three agencies (USACE/NID, California DSOD, and Virginia DCR), covering 1,494 dams and 1,823 breach floods. The model is under active development; first results on held-out dams were presented at AGU 2026 ([poster](https://claude.ai/artifact/XuDWF7dEXMt8sk89q7qgsx)). I also host the project's biweekly meetings of hydrologists, statisticians, GIScientists, and social scientists studying downstream vulnerability and emergency preparedness.
- ***Observation-based flood-depth prediction***: Built a benchmark of USGS high-water marks from 39 U.S. flood events and a multimodal model that predicts flood peak depth ahead of the peak, evaluated on 11 held-out events including the June 2022 Montana flood ([arXiv:2611.05220](https://arxiv.org/abs/2611.05220)). Ongoing work extends the point model to rapid post-event flood depth maps, trained jointly on surveyed high-water marks and official USGS flood maps ([AGU 2026 poster](https://claude.ai/artifact/5b64uh6ZUUjDxmcnLAG7vg)).
- ***Geospatial foundation models for urban livability***: Co-developed a framework evaluating AlphaEarth, AnySat, and TerraMind embeddings for urban livability prediction where socioeconomic data are scarce (ACM SIGSPATIAL 2026).
- ***Hydrographic feature delineation***: Contributing to workflow and experimental design for nationwide multi-task hydrographic feature delineation using multiple geospatial data sources and foundation models.


# Datasets and Software

- ***Multimodal Urban Livability Evaluation Dataset and Model***: About 52,000 samples from urban areas in the Netherlands combining remote sensing imagery, digital surface models, night-light imagery, and point-of-interest text, with labels for an overall livability score and five domain scores. Released with a pretrained model on [Hugging Face](https://huggingface.co/datasets/Vinjou/Multimodal_urban_livability_evaluation_dataset) (CC BY-NC 4.0).
- ***Doctoral Research Data and Code***: Data and code supporting four doctoral studies on building-use classification and urban livability, archived at DANS ([DOI 10.17026/PT/VFTW9X](https://doi.org/10.17026/PT/VFTW9X)).
- ***USGS High-Water-Mark Flood Peak Dataset***: Benchmark pairing USGS high-water-mark surveys from 39 U.S. flood events with terrain, Earth observation embeddings, and meteorological forcing; hosted on [Hugging Face](https://huggingface.co/datasets/Vinjou/USGS-High-Watermark-Flood-Peak) with gated access (requests are reviewed manually) while the dataset is being finalized.


# Research Areas

### Flood and dam-failure hazards
- ***Observation-based flood depth prediction and mapping***: Multimodal deep learning models that predict flood peak depth from surveyed high-water marks, terrain, Earth observation embeddings, and meteorological time series.
- ***Dam-breach inundation mapping***: Physics-guided deep learning surrogates for breach inundation extent, built on harmonized agency inundation maps.

### Buildings, urban function, and livability
- ***Urban livability evaluation***: Multi-task multimodal deep learning that estimates livability scores from remote sensing imagery, digital surface models, night-light imagery, and point-of-interest text.
- ***Building use classification***: Hierarchical and mixed-use building classification from satellite imagery and geospatial text.
- ***Urban functional zones***: Delineating urban functional zones from very-high-resolution imagery.

### GeoAI methods and remote sensing
- ***Multimodal geospatial data fusion***: Combining remote sensing, GIS, text, and time-series data in one model.
- ***Geospatial foundation models***: Evaluating foundation-model embeddings for tasks where labelled or socioeconomic data are scarce.
- ***Object-based image analysis and cropland mapping***: Scale parameter estimation, stratified classification, and farmland extraction from high-resolution imagery (earlier work).


# Reviewer
- Remote Sensing of Environment
- ISPRS Journal of Photogrammetry and Remote Sensing
- IEEE Transactions on Geoscience and Remote Sensing
- Cities
- International Journal of Remote Sensing
- International Journal of Digital Earth
- International Journal of Geographical Information Science
- IEEE Access
- Cartography and Geographic Information Science
- Asian Geography
- Computational Urban Science



# Previous Research Highlights

### Ph.D. Research (2020-2025)
- ***Estimating urban livability using multiple data sources based on multi-modal deep learning***
   - Developed innovative approaches to assess urban livability by integrating diverse data sources
   - Applied multi-modal deep learning techniques to create comprehensive urban livability indices

- ***Exploring the mechanism between building spatial and functional characteristics and urban livability***
   - Investigated the relationships between physical building characteristics and urban quality of life
   - Analyzed how building spatial patterns influence overall urban livability metrics

- ***Extracting hierarchical building use information from multiple data sources using deep learning methods***
   - Developed methods to classify buildings into broad categories, detailed categories, and mixed-use classifications
   - Created hierarchical classification systems for urban building functional analysis

- ***Broad building functional information extraction using feature fusion based multimodal Transformer network considering mixed-use information***
   - Implemented advanced Transformer networks for building functional classification
   - Integrated multiple data modalities to improve classification accuracy, especially for mixed-use buildings

### Master's Research (2016-2019)
- **Urban functional information extraction from high-resolution remote sensing images based on deep learning**
  - Developed deep learning approaches for extracting urban functional information from high-resolution satellite imagery
  - Implemented stratified processing methods to improve classification accuracy and efficiency

