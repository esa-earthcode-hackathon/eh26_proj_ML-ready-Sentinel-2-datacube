<div align="center">

# Complexity-Guided Multi-Resolution Sentinel-2 Data Cube (CG-MREC)

**Adaptive spatial resolution allocation for machine-learning-ready Earth observation data**

ESA EarthCODE Hackathon 2026 · ESA-ESRIN, Frascati

![Complexity-guided multi-resolution data cube](docs/images/hero_cube.png)

| **143×** fewer feature values | **8.8×** faster window reads | **3.2×** smaller Zarr store | **0.629** overall accuracy (vs 0.595 native) |
|:---:|:---:|:---:|:---:|

</div>

---

## Contents

1. [Overview](#1-overview)
2. [Problem statement](#2-problem-statement)
3. [Concept](#3-concept)
4. [Study area and data](#4-study-area-and-data)
5. [Methodology](#5-methodology)
6. [Results](#6-results)
7. [Adaptive Zarr store](#7-adaptive-zarr-store)
8. [Repository structure](#8-repository-structure)
9. [Getting started](#9-getting-started)
10. [Limitations and future work](#10-limitations-and-future-work)
11. [Acknowledgements](#11-acknowledgements)

---

## 1. Overview

Sentinel-2 data cubes are normally stored at one spatial resolution everywhere. CG-MREC tests a different approach. The study area is split into **1.28 km windows**, the complexity of each window is measured, and each window is stored at **80, 160 or 320 m**. All **122 acquisitions** are kept in every window.

The resulting cube is evaluated with a downstream crop-type classification experiment. The same U-Net is trained on native 10 m data and on the adaptive data.

**Research question.** Can complexity-guided resolution allocation reduce data volume while preserving downstream classification performance?

---

## 2. Problem statement

| Root cause | Consequence | Proposed approach |
|---|---|---|
| Conventional data cubes apply a single spatial resolution (10 m), irrespective of local landscape structure. | Homogeneous fields are oversampled: 4.5 GB for 100 km² and one season. Uniform coarsening instead degrades field boundaries and heterogeneous parcels. | Allocate resolution per window from measured spectral, spatial and temporal complexity, while retaining the full time series. |

---

## 3. Concept

### One cube, spatially adaptive resolution

![Adaptive cube with mixed resolutions](docs/images/adaptive_cube.png)

Each 1.28 km window is stored at the resolution it was allocated. The colours on the top face are the reference crop parcels. The side faces show the time axis, which is preserved in every window.

| Allocated resolution | Tile size per acquisition | Windows | Typical landscape |
|---|---|---:|---|
| **80 m** | 16 × 16 px | 20 | heterogeneous parcels, dense boundaries |
| **160 m** | 8 × 8 px | 20 | intermediate complexity |
| **320 m** | 4 × 4 px | 21 | large homogeneous fields |

### One window at four spatial resolutions

![One window at four resolutions](docs/images/tiles_triptych.png)

| Native 10 m | 80 m | 160 m | 320 m |
|:---:|:---:|:---:|:---:|
| 122 × 128 × 128 | 122 × 16 × 16 | 122 × 8 × 8 | 122 × 4 × 4 |
| 16,384 px per acquisition | 256 px | 64 px | 16 px |

> The 128 × 128 px window is the **allocation unit**, not the output pixel size. Aggregation is applied in space only.

---

## 4. Study area and data

<table>
<tr>
<td width="58%">

| Component | Specification |
|---|---|
| Area | 10 × 10 km agricultural region, Flevoland, the Netherlands |
| Imagery | Sentinel-2 L2A via CDSE STAC (`xcube-stac`) |
| Period | 1 March – 31 December 2020, 122 acquisitions |
| Grid | 1000 × 1000 px at 10 m, EPSG:3035 |
| Bands | B02, B03, B04, B08, B11, B12 and SCL |
| Reference | Dutch crop parcel registry 2020 (BRP), GeoParquet |
| Classes | 20 most frequent crop types, rasterised to the S2 grid |
| Labelled pixels | 582,216 |

</td>
<td width="42%">

![Crop reference map](docs/images/label_map.png)
<sub>Reference labels with the 8 × 8 grid of analysis windows</sub>

</td>
</tr>
</table>

Crop labels are categorical throughout. They use nearest-neighbour reprojection and majority aggregation, so class codes are never averaged.

---

## 5. Methodology

![Methodology flowchart](docs/images/methodology_flowchart.png)

### 5.1 Clear-sky mask

Only scene classification classes 4 (vegetation) and 5 (bare soil) are kept. Bare soil is retained on purpose, because fields are bare around sowing and harvest.

$$M_{t,y,x} = \mathbb{1}\left[\mathrm{SCL}_{t,y,x} \in \{4,5\}\right], \qquad N_{\mathrm{valid}}(y,x) = \sum_t M_{t,y,x} \geq 31$$

| Minimum clear dates | Pixels kept | Coverage | Use |
|---:|---:|---:|---|
| 31 | 924,468 | 92.45% | primary |
| 41 | 590,534 | 59.05% | sensitivity |
| 49 | 61,297 | 6.13% | rejected |

### 5.2 Complexity indicators (per 128 × 128 window)

![Complexity computation](docs/images/complexity_detail.png)

| Indicator | Captures | Definition |
|---|---|---|
| **Spectral heterogeneity** $C_s$ | within-window spectral dispersion | masked spatial variance per band and date, averaged over valid dates |
| **Spatial gradient** $C_g$ | local reflectance transitions, field boundaries | mask-aware central-difference gradient magnitude |
| **Temporal variability** $C_t$ | seasonal surface dynamics | per-pixel standard deviation through time, averaged per window |

$$V_{t,c,w} = \frac{1}{N_{t,w}}\sum_{(y,x)\in w} M_{t,y,x}\left(X_{t,y,x,c}-\mu_{t,c,w}\right)^2$$

$$G = \sqrt{G_x^2 + G_y^2}, \qquad G_x = \frac{X_{x+1,y}-X_{x-1,y}}{2\Delta x}$$

$$\sigma_c(y,x) = \sqrt{\frac{1}{N_{\mathrm{valid}}}\sum_t M_{t,y,x}\left(X_{t,y,x,c}-\bar{X}_{y,x,c}\right)^2}$$

Each indicator is min-max normalised per band and averaged over the six bands. A date counts for a window only if at least 25% of its pixels are valid.

<table>
<tr>
<td width="50%">

| Pair | Pearson r | Spearman ρ |
|---|---:|---:|
| spectral – gradient | −0.137 | −0.141 |
| spectral – temporal | 0.565 | 0.480 |
| gradient – temporal | −0.660 | −0.566 |

None of the indicators is redundant, so all three are retained.

</td>
<td width="50%">

![Indicator correlations](docs/images/indicator_correlations.png)

</td>
</tr>
</table>

**Worked examples.** Different indicators drive different windows (real values from the run):

![Worked examples](docs/images/indicator_examples.png)

### 5.3 Integrated Complexity Score and allocation

$$\mathrm{ICS}(w) = \frac{C_s(w) + C_g(w) + C_t(w)}{3}$$

<table>
<tr>
<td width="45%">

![Resolution allocation map](docs/images/allocation_map.png)

</td>
<td width="55%">

The 61 valid windows are split into terciles of the ICS (equal weights as a baseline):

| Resolution | Rule | Windows | Mean ICS |
|---|---|---:|---:|
| 80 m | ICS > 0.477 | 20 | 0.534 |
| 160 m | 0.402 < ICS ≤ 0.477 | 20 | 0.442 |
| 320 m | ICS ≤ 0.402 | 21 | 0.308 |

An equal-interval split (11 / 31 / 19 windows) is kept as a sensitivity analysis. Three windows lacked enough valid observations and were excluded.

</td>
</tr>
</table>

### 5.4 Aggregation

$$\bar{X}_{i,j} = \frac{1}{f^2}\sum_{a=0}^{f-1}\sum_{b=0}^{f-1} X_{fi+a,\,fj+b}, \qquad f \in \{8, 16, 32\}$$

- **Continuous variables** (reflectance, indices): block mean
- **Categorical variables** (crop labels, SCL): majority class

### 5.5 Downstream evaluation

![U-Net configuration](docs/images/unet_architecture.png)

The 122 dates are summarised into 33 feature channels, so the model is a **2D U-Net** on a 33 × 128 × 128 tensor, not a 3D CNN. It uses 3 × 3 convolutions with BatchNorm and ReLU, 2 × 2 max-pooling, 2 × 2 transposed convolutions and a 1 × 1 head, about 4.4 M parameters in total.

| Setting | Value |
|---|---|
| Features | 33 channels at 10 m: 6 band medians, 9 index medians (NDVI, EVI, SAVI, GNDVI, NDMI, MNDWI, NBR, NBR2, BSI), p10 / p90 / std of 5 indices, seasonal NDVI medians |
| Experiment A | native 10 m features |
| Experiment B | the same features, aggregated per window according to the allocation |
| Model | U-Net, 4 levels (24 → 384 channels), identical for A and B |
| Split | 39 complete windows, 27 / 6 / 6, stratified by tile resolution |
| Training | AdamW (lr 1e-3, weight decay 1e-4), batch 8, up to 80 epochs, early stopping (patience 12), ReduceLROnPlateau, class-weighted cross-entropy, train-only normalisation |
| Evaluation | both experiments scored on the same allocated grid (558 px) |

Indices are computed **before** aggregation, so A and B use exactly the same features.

---

## 6. Results

### 6.1 Data efficiency

![Efficiency results](docs/images/efficiency_results.png)

| Metric | Native 10 m | Adaptive | Change |
|---|---:|---:|---:|
| Feature values (39 windows) | 21,086,208 | 147,312 | −99.3% (143×) |
| Mean read time per window | 8.73 s | 0.99 s | −88.6% |
| Zarr storage | 4.49 GB | 1.39 GB | −69% |

The storage gain is smaller than the reduction in values because many small tiles add chunk and metadata overhead.

### 6.2 Crop-type classification

![Classification results](docs/images/classification_results.png)

| Experiment | Overall accuracy | Macro F1 | Weighted F1 |
|---|---:|---:|---:|
| A · native 10 m | 0.595 | **0.435** | 0.593 |
| B · adaptive 80/160/320 m | **0.629** | 0.355 | **0.610** |

Overall accuracy is maintained, but minority classes are affected: macro F1 drops by 0.08. The 80 m windows gain the most, and the 320 m windows lose the most.

![Per-class F1](docs/images/per_class_f1.png)

The adaptive input does better on several frequent classes (2, 4, 6, 10) and worse on minority classes (7, 9, 11, 12). Classes 13–20 are rare or absent in the test windows.

> **Evaluation protocol.** Both experiments are trained on the same coarse target. Predictions are reduced by block mode to each window's allocated grid. The references are majority-aggregated labels, not independently surveyed ground truth at 80, 160 or 320 m.

### 6.3 Scope of evidence

| Supported by the current run | Not yet established |
|---|---|
| Overall accuracy 62.9% (adaptive) vs 59.5% (native) | Generalisation beyond this small test sample |
| Macro F1 0.355 (adaptive) vs 0.435 (native) | Statistical superiority of adaptive over native |
| Measured read time −88.6% and Zarr size −69% | Optimality of equal weights and tercile thresholds |
| 61 windows allocated 20 / 20 / 21 | Accuracy at 10 m from the coarse evaluation |

**Take-home message:** spatial resolution is a design variable, not a fixed property of a data cube.

---

## 7. Adaptive Zarr store

```text
CG_MREC_adaptive_cube.zarr/
├── resolution_80/
│   ├── window_0_3/        (time: 122, y: 16, x: 16)
│   └── ...
├── resolution_160/
│   ├── window_1_4/        (time: 122, y: 8,  x: 8)
│   └── ...
└── resolution_320/
    ├── window_0_2/        (time: 122, y: 4,  x: 4)
    └── ...
```

Every tile is self-describing. Its attributes are `window_y`, `window_x`, `target_resolution_m`, `aggregation_factor`, `native_resolution_m`, the CRS and its coordinates. The original cube is left unchanged.

---

## 8. Repository structure

```text
.
├── final_notebooks/
│   ├── 1.Fevo_data_extraction.ipynb                       # cube generation with xcube-multistore
│   ├── 2.Fevo_Adaptive Spatial Resolution.ipynb           # masking, indicators, ICS, allocation, adaptive Zarr
│   ├── 3.Fevo_CG_MREC_UNet_2020_Expanded_Indices (1).ipynb  # features, U-Net experiments A and B, benchmarks
│   └── config.yml                                         # data-store configuration
├── data/
│   └── crop_type_2020_top20_labels.tif                    # rasterised reference labels (20 classes)
├── contributor_folders/                                   # individual working notebooks
└── docs/images/                                           # figures used in this README
```

---

## 9. Getting started

1. **Environment.** Use the DeepESDL hackathon environment, or install `xcube`, `xcube-stac`, `xcube-multistore`, `xarray`, `zarr`, `rasterio`, `scikit-learn` and `torch`.
2. **Credentials.** Generate CDSE S3 keys and add them to `config.yml` under `stac-store`. Do not commit credentials.
3. **Build the cube.** Run notebook `1` to write `bucket/design_cube/sen2.zarr`.
4. **Build the adaptive cube.** Run notebook `2` to compute the indicators, the ICS, the allocation and `CG_MREC_adaptive_cube.zarr`.
5. **Evaluate.** Run notebook `3` to train experiments A and B and write the metrics, prediction GeoTIFFs and benchmark CSVs.

Study area (EPSG:3035): `bbox = [4015480, 3274360, 4025480, 3284360]`, 2020-03-01 to 2020-12-31.

---

## 10. Limitations and future work

**Limitations**

- Small test set (6 windows, 558 px); no significance testing
- A random window split may introduce spatial autocorrelation
- Reduced performance on minority classes (macro F1 −0.08)
- Equal weights and tercile thresholds are untuned baselines
- Experiment B is upsampled back to 128 × 128 for the U-Net

**Future work**

- Publish the adaptive cube in the EarthCODE Open Science Catalogue (STAC, Zarr)
- Extend to larger areas with geographically independent validation
- Optimise indicator weights and thresholds against downstream performance
- Develop multi-scale architectures that read adaptive tiles without upsampling
- Use larger Zarr chunks to reduce per-tile storage overhead

---

## 11. Acknowledgements

Developed during the **ESA EarthCODE Hackathon 2026** at ESA-ESRIN, using DeepESDL and the xcube ecosystem.
Sentinel-2 data: Copernicus Data Space Ecosystem. Crop reference data: Basisregistratie Gewaspercelen (BRP), the Netherlands.

**Team:** Kalyani Khamgaonkar · [team members]

Licensed under the terms in [LICENSE](LICENSE).
