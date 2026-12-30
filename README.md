# Land Use and Land Cover Change in Chennai

A multitemporal remote sensing and GIS analysis of land-cover change and urban expansion in Chennai, India, using historical Landsat imagery spanning 1977–2020.

**Author:** Preethi Rajasekaran  
**Institution:** Centre for Ecological Sciences, Indian Institute of Science (IISc)  
**Course:** ST210 — Remote Sensing and Image Interpretation  
**Original project:** 2020–2021

## Project objectives

- Characterize historical changes in land use and land cover.
- Quantify spatial and temporal patterns of urban expansion.
- Examine changes in vegetation and surface water using spectral indices.
- Compare supervised and unsupervised image classification approaches.
- Explore spatial modelling approaches for future urban growth.

## Methodology

### Remote sensing and image processing

- Multitemporal Landsat imagery from 1977, 1988, 1998, 2009 and 2020.
- Image preprocessing and spatial alignment.
- False-colour composite generation.
- Digitization of training and testing polygons.
- Supervised and unsupervised land-cover classification.
- Reclassification of raster outputs into broader land-cover categories.

### Spectral and spatial analysis

- Normalized Difference Vegetation Index (NDVI).
- Modified Normalized Difference Water Index (MNDWI).
- Spatial analysis using grids and concentric buffers.
- Assessment of urban expansion relative to the central business district.
- Exploratory modelling of future land-cover change.

### Classification assessment

Classification agreement was evaluated using confusion matrices, percentage agreement and Cohen's kappa.

| Year | Agreement (%) | Cohen's kappa |
|---|---:|---:|
| 1977 | 77.11 | 0.688 |
| 1988 | 90.80 | 0.850 |
| 1998 | 93.01 | 0.878 |
| 2009 | 90.40 | 0.847 |
| 2020 — Trial 1 | 80.09 | 0.617 |
| 2020 — Trial 2 | 85.70 | 0.747 |

These statistics describe agreement between classification outputs generated using separate sample sets. They should not be interpreted as independently validated ground-truth accuracy estimates.

## Selected visual outputs

### False-colour composites

![False-colour composites](report/FCC.png)

### Classification samples

![Training polygons](report/training_polygons.png)

### Surface water analysis

![MNDWI for 2020](report/2020-MNDWI.png)

## Repository contents

| Directory | Contents |
|---|---|
| `report/` | RMarkdown source, compiled report, bibliographies, figures and build documentation |
| `presentation/` | Original project presentation |
| `data/tables/` | Analytical tables and calculation documents |
| `gis/vectors/` | Selected spatial analysis layers |
| `gis/classification-samples/` | Historical training and testing polygons and other classification samples |
| `gis/classified-rasters/` | Selected training- and testing-based classification raster exports for 1998, 2009 and 2020 |
| `results/accuracy-assessment/` | Original classification agreement outputs, including both 2020 trials |

## Software and tools

- QGIS
- GRASS GIS
- R and RMarkdown
- LaTeX
- Pandoc
- BibTeX

## Report and presentation

- [Full project report](report/report.pdf)
- [Project presentation](presentation/Land%20use%20Land%20Cover%20Change%20Analysis%20for%20Chennai%201970-2020.pdf)
- [RMarkdown source](report/report.rmd)
- [Report compilation instructions](report/BUILD.md)

## Reproducibility and archival scope

This repository contains selected materials from the original coursework rather than a complete copy of the historical GIS workspace.

The RMarkdown report was successfully recompiled in December 2026 using Pandoc 2.19.2 and the Tufte handout format. Compatibility and author metadata changes were made during portfolio preparation without rerunning the original scientific analysis.

Raw satellite imagery, intermediate processing files, complete GIS databases and the original QGIS project are not included. The complete spatial analysis workflow therefore cannot be reproduced from this repository alone.

The archived TIFF files retain their original image content, but their embedded geographic referencing has not been independently reverified during portfolio preparation.

The urban growth modelling component represents exploratory coursework rather than a validated forecasting system.

## Data provenance and attribution

The original analysis used the following data sources:

| Data | Source |
|---|---|
| Landsat satellite imagery | [USGS Earth Explorer](https://earthexplorer.usgs.gov/) |
| Municipal ward and zone boundaries | [DataMeet India community](https://github.com/datameet/Municipal_Spatial_Data), CC BY 4.0 unless otherwise specified |
| Infrastructure and spatial constraints | [OpenStreetMap contributors via BBBike](https://extract.bbbike.org/) |
| Ancillary geographic datasets | [DIVA-GIS](https://www.diva-gis.org/gdata) |
| Geographic reference maps | [Natural Earth](https://www.naturalearthdata.com/) |

Spatial datasets were processed and transformed as part of the original analysis.

The exact source versions and individual layer provenance could not be fully reconstructed during archival preparation in 2026. Third-party data remain subject to their respective licensing and attribution requirements.
## Authorship

The original GIS analysis, classification, spatial modelling, report and presentation were completed by Preethi Rajasekaran in 2020–2021.

AI assistance in December 2026 was limited to portfolio organization, documentation, repository preparation and troubleshooting report compilation.