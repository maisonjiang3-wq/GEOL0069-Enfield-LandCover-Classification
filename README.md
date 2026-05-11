# Evaluating Supervised and Unsupervised Land-Cover Classification in Urban Environments

## A Sentinel-2 Case Study of Enfield, London

This project compares **K-means clustering** and **Random Forest classification** for four-class urban land-cover mapping in the London Borough of Enfield. The analysis uses an April-August 2021 Sentinel-2 Level-2A seasonal composite, Sentinel-2 cloud probability masking, and a remapped ESA WorldCover 2021 reference layer.

## Research Question

How do supervised and unsupervised methods differ in their representation of borough-scale urban land cover in Enfield, and what does this reveal about interpretability, reference-label agreement, and computational cost?

## Study Area

Enfield was selected because its mixed urban landscape presents a practical land-cover classification challenge. Dense residential areas, parks, reservoirs, river corridors, transport infrastructure, agricultural edges, and sparsely vegetated surfaces occur within the same borough and often lie close together. At Sentinel-2 resolution, this spatial mixture can create spectral overlap between built-up, vegetation, water, and open land classes.

![Study area](figures/study_area.png)

## Data and Pre-processing

The workflow combines:

- Sentinel-2 Level-2A surface reflectance
- Sentinel-2 cloud probability
- ESA WorldCover 2021
- London Borough of Enfield boundary

The analysis uses **April-August 2021** imagery to capture leaf-on vegetation conditions and reduce unnecessary seasonal variation. The local fallback rasters are stored in **EPSG:32630 (UTM Zone 30N)** with a **20 m x 20 m** pixel size, allowing area estimates to be calculated using metre-based projected coordinates.

![Sentinel-2 RGB composite](figures/sentinel2_rgb.png)

## Methods

Both methods use the same Sentinel-2 feature stack:

- K-means clustering is used as an unsupervised spectral baseline.
- Random Forest is trained using remapped WorldCover-derived reference labels.
- The comparison uses four target classes: Built-up / Urban, Vegetation, Water, and Open land / Bare.

## Results

Random Forest produced the cleaner four-class thematic map, while K-means exposed more spectral fragmentation in mixed urban and low-vegetation surfaces.

![Final classification maps](figures/final_classification_maps.png)

## Random Forest Evaluation

The supervised model is evaluated against the WorldCover-derived reference labels using a spatial hold-out split. The reported scores should therefore be interpreted as **reference-label agreement**, not independent field-validated accuracy.

![Random Forest evaluation](figures/rf_evaluation.png)

## Spatial Hold-out Design

The spatial hold-out split makes the evaluation design visible and reduces the risk of over-optimistic agreement compared with a purely random pixel split.

![Spatial hold-out design](figures/spatial_holdout.png)

## Key Findings

- Random Forest provided clearer semantic class boundaries and stronger agreement with the reference label layer.
- K-means was useful for revealing spectral ambiguity and mixed urban surfaces.
- Water and dense vegetation were more stable across both methods.
- Open land / Bare was the weakest class due to limited reference samples and spectral overlap with dry grass, bare soil, concrete, and bright roofs.
- The workflow had a small computational footprint because it used CPU-only classical machine learning and a borough-scale area of interest.

## Repository Structure

```text
GEOL0069-Enfield-LandCover-Classification/
├── Enfield_LandCover_KMeans_RF_GEOL0069.ipynb
├── README.md
├── requirements.txt
├── data/
│   ├── enfield_boundary_gla.geojson
│   ├── enfield_s2_features_2021_20m.tif
│   └── enfield_worldcover4_2021_20m.tif
└── figures/
    ├── study_area.png
    ├── sentinel2_rgb.png
    ├── final_classification_maps.png
    ├── rf_evaluation.png
    └── spatial_holdout.png
```

## Reproducibility

Open the notebook in Google Colab or Jupyter and run all cells from top to bottom. If Earth Engine authentication is unavailable, keep `USE_EE = False` and use the local GeoTIFF fallback inputs in the `data/` folder.

Install dependencies with:

```bash
pip install -r requirements.txt
```

## References

Full references are provided in the notebook.