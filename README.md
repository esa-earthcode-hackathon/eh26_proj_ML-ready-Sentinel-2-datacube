# Complexity-Guided Multi-Resolution Sentinel-2 Data Cube

**A prototype for allocating spatial resolution according to local
Earth-observation complexity, and evaluating the resulting
representation with a U-Net crop-classification experiment.**

------------------------------------------------------------------------

## 1. What is this project?

Satellite data cubes store observations across **space, time and
spectral bands**. A conventional Sentinel-2 cube usually keeps one
spatial resolution across the entire study area. However, not every
location contains the same amount of information.

For example:

-   A visually homogeneous agricultural field may not need the same
    spatial detail as a heterogeneous area with field boundaries, mixed
    vegetation or fine spatial patterns.
-   Keeping every pixel at 10 m can create a large data volume, even in
    areas where a coarser representation may be sufficient.
-   Using one coarse resolution everywhere can remove useful spatial
    information from complex areas.

This project explores a **complexity-guided multi-resolution
Earth-observation (EO) cube**. It estimates the complexity of local
spatial windows and assigns one of three target resolutions:

  Complexity class     Target resolution   Aggregation factor from 10 m
  ------------------ ------------------- ------------------------------
  High                              80 m            8 × 8 native pixels
  Medium                           160 m          16 × 16 native pixels
  Low                              320 m          32 × 32 native pixels

The current implementation is a prototype. The resolution allocation is
based on exploratory complexity indicators and should ultimately be
validated against downstream task performance.

## 2. Understand the 3D EO data cube

A Sentinel-2 time series can be represented as a three-dimensional array
for one spectral band:

\[ X `\in `{=tex}`\mathbb{R}`{=tex}\^{T `\times `{=tex}Y
`\times `{=tex}X} \]

-   **Time (T):** successive satellite acquisitions.
-   **Y:** rows in the projected spatial grid.
-   **X:** columns in the projected spatial grid.

Each horizontal image is one observation date. Stacking the images along
the time axis creates the third dimension.

The full multi-band dataset adds a spectral dimension:

\[ X `\in `{=tex}`\mathbb{R}`{=tex}\^{T `\times `{=tex}Y
`\times `{=tex}X `\times `{=tex}C} \]

where (C) represents spectral bands such as B02, B03, B04, B08, B11 and
B12.

### 3D concept: space × space × time

``` text
                    TIME
                     ↑
             ┌───────────────┐
            /│              /│
           / │  Date 3     / │
          ┌───────────────┐  │
          │  │            │  │
          │  ├────────────│──┤
          │ /  Date 2     │ /
          │/              │/
          └───────────────┘
          ────────────────→ X
         /
        ↙ Y

Each horizontal slice = one spatial image at one date.
The stack of slices = the temporal data cube.
```

The project changes the **spatial representation** of local windows
while retaining the time dimension. In other words, the intention is not
to discard the temporal sequence: each allocated spatial tile should
retain its observations through time.

## 3. Study area and input data

The prototype uses a Sentinel-2 L2A data cube with the following
configuration:

  Property                     Current configuration
  ---------------------------- ----------------------------------
  Time range                   1 March 2020 -- 31 December 2020
  Number of dates              122
  Native spatial resolution    10 m
  Spatial dimensions           1000 × 1000 pixels
  Approximate spatial extent   10 km × 10 km
  CRS                          EPSG:3035
  Spectral bands               B02, B03, B04, B08, B11, B12
  Quality layer                SCL
  Source format                Zarr

The original cube also contains the Scene Classification Layer (SCL). It
is used to identify observations suitable for the complexity
calculations and feature generation.

### SCL masking

The primary valid-observation mask uses:

-   **SCL 4:** vegetation
-   **SCL 5:** not vegetated / bare soil

Bare soil is retained because agricultural fields can be bare during
sowing, harvesting or between crop-growth stages.

Clouds, cloud shadows, water and other unwanted classes are excluded
from the primary mask. A pixel-level temporal eligibility threshold of
at least **31 valid observations** was used in the primary complexity
analysis.

> The valid-observation mask is applied per acquisition. The
> 31-observation threshold determines whether a pixel has sufficient
> temporal coverage for the primary analysis. Pixels failing the
> threshold should be treated as invalid, not as zero-complexity pixels.

## 4. Complexity-guided resolution allocation

The study area is divided into non-overlapping **128 × 128 pixel
windows** at the native 10 m grid.

Each full window covers:

\[ 128 `\times 10`{=tex} = 1280 `\text{ m}`{=tex} \]

or approximately **1.28 km × 1.28 km**.

For each window, three indicators are calculated.

### 4.1 Spatial spectral complexity

Measures the spatial variation of spectral reflectance within a window.

-   Uses the six Sentinel-2 reflectance bands.
-   Calculates spatial variation across pixels.
-   Helps distinguish homogeneous areas from areas with stronger
    spectral variation.

### 4.2 Spatial gradient complexity

Measures local spatial changes in reflectance.

-   Uses image gradients to capture local edges and transitions.
-   Higher values can indicate stronger spatial structure, boundaries or
    texture.
-   Complements spectral variance because two windows can have similar
    variance but different spatial arrangements.

### 4.3 Temporal complexity

Measures how much reflectance changes over the available observation
dates.

-   Uses the time series for each valid pixel.
-   Calculates temporal standard deviation for each spectral band.
-   Aggregates the band-wise information to obtain a window-level
    indicator.

The temporal indicator is intended to capture changes through the
growing season, rather than only the spatial appearance on one date.

### 4.4 Integrated Complexity Score

The three normalized indicators are combined using an equal-weight
baseline:

\[ ICS(w) = `\frac{
C_s(w) + C_g(w) + C_t(w)
}{3}`{=tex} \]

where:

-   (C_s) = normalized spatial spectral complexity
-   (C_g) = normalized spatial gradient complexity
-   (C_t) = normalized temporal complexity
-   \(w\) = spatial window

The equal-weight score is an exploratory design choice, not a proven
optimal weighting scheme.

### 4.5 Assigning target resolution

The current baseline uses quantile-based allocation:

1.  Rank valid windows by integrated complexity.
2.  Divide the windows into low-, medium- and high-complexity groups.
3.  Assign the target resolution:

  Relative complexity     Assigned resolution
  --------------------- ---------------------
  Low                                   320 m
  Medium                                160 m
  High                                   80 m

This creates a spatially adaptive resolution map: areas with higher
measured complexity retain more detail, while lower-complexity areas are
represented more coarsely.

## 5. From a 128 × 128 window to an adaptive tile

The target resolution is applied by spatial aggregation of native 10 m
pixels.

  -----------------------------------------------------------------------
  Target resolution      Native pixels combined    Output tile for a full
                                                         128 × 128 window
  ------------------- ------------------------- -------------------------
  80 m                                    8 × 8                   16 × 16

  160 m                                 16 × 16                     8 × 8

  320 m                                 32 × 32                     4 × 4
  -----------------------------------------------------------------------

For continuous reflectance variables, the current aggregation approach
uses block means. Categorical variables such as SCL must not be
averaged; they require a categorical aggregation rule such as
mode/majority.

### Important distinction

A 128 × 128 window is the **allocation unit**, not the output pixel
size.

For example, a 128 × 128 window assigned 80 m resolution becomes a 16 ×
16 spatial tile for each acquisition. The time dimension remains 122
observations.

The adaptive representation is therefore a collection of tiles at
different spatial resolutions. It is not one ordinary, uniformly spaced
raster grid.

## 6. Current adaptive Zarr layout

The generated adaptive cube is stored in Zarr groups organised by target
resolution and spatial-window identifier.

Conceptual layout:

``` text
CG_MREC_adaptive_cube.zarr/
│
├── resolution_80/
│   ├── window_0_3/
│   ├── window_1_5/
│   └── ...
│
├── resolution_160/
│   ├── window_0_0/
│   ├── window_7_2/
│   └── ...
│
└── resolution_320/
    ├── window_0_0/
    ├── window_6_0/
    └── ...
```

Each window group contains its spatial tile data and coordinates. For
example, a full 80 m tile has dimensions:

``` text
(time: 122, y: 16, x: 16)
```

A full 160 m tile has:

``` text
(time: 122, y: 8, x: 8)
```

A full 320 m tile has:

``` text
(time: 122, y: 4, x: 4)
```

The exact groups present depend on the allocation table. The allocation
table can be reconstructed from the group names and resolution directory
names.

**Note:** the current adaptive Zarr stores the aggregated spectral-band
tiles created by the chunk-generation workflow. Derived indices for the
U-Net experiment are calculated from the original masked reflectance
cube and then aggregated according to the same allocation.

## 7. Downstream evaluation: U-Net crop classification

The next stage tests whether the adaptive representation can support a
downstream machine-learning task.

Two experiments are planned.

### Experiment A --- Original native-resolution data

-   Input: original Sentinel-2 cube at 10 m.
-   Apply the SCL mask.
-   Derive spectral and vegetation features.
-   Train a U-Net on spatial patches.

### Experiment B --- Complexity-guided adaptive data

-   Use the same original imagery and SCL mask.
-   Calculate the same feature channels at native resolution first.
-   Aggregate features within each 128 × 128 window using its assigned
    resolution.
-   Train the same U-Net architecture on the adaptive representation.

### Planned feature channels

The current notebook derives temporal summaries from:

**Original reflectance bands** - B02 --- Blue - B03 --- Green - B04 ---
Red - B08 --- Near infrared - B11 --- SWIR 1 - B12 --- SWIR 2

**Vegetation and spectral indices** - NDVI - EVI - SAVI - GNDVI - NDMI -
MNDWI - NBR

**Additional temporal summaries** - NDVI 10th percentile - NDVI 90th
percentile - NDVI standard deviation

The intended feature stack has 16 channels.

### Resolution-aware comparison

The two experiments must be evaluated on a comparable spatial support.

For the adaptive experiment, predictions and reference labels are
compared at the corresponding allocated tile resolution. The reference
crop labels are aggregated categorically using majority class, not by
averaging class codes.

The comparison should report:

-   Overall accuracy
-   Macro F1-score
-   Per-class precision, recall and F1
-   Performance by allocated resolution (80 m, 160 m and 320 m)

The purpose is to test the trade-off between spatial detail and
downstream classification performance.

> **Temporal label caveat:** the Sentinel-2 imagery is from 2020,
> whereas the supplied EUCropMap product is from 2022. Crop rotation and
> land-use change can create label mismatch. Results should therefore be
> treated as a prototype comparison, not as a temporally matched
> benchmark, unless label stability is independently verified.

## 8. Repository and notebook workflow

The project workflow is organised into the following stages:

1.  **Load the original cube** --- open the Sentinel-2 Zarr dataset.
2.  **Inspect SCL** --- examine class distribution and valid-observation
    coverage.
3.  **Calculate complexity indicators** --- spectral, gradient and
    temporal.
4.  **Integrate complexity** --- normalize indicators and calculate the
    ICS.
5.  **Allocate resolutions** --- assign 80 m, 160 m or 320 m to each 128
    × 128 window.
6.  **Generate adaptive tiles** --- aggregate the original time series
    by allocated resolution.
7.  **Prepare classification features** --- calculate spectral and
    vegetation summaries.
8.  **Align crop labels** --- reproject the crop map to the Sentinel-2
    grid using nearest-neighbour resampling.
9.  **Train Experiment A and B** --- keep the U-Net architecture and
    evaluation design consistent.
10. **Compare results** --- report classification quality and
    performance by resolution.

## 9. Reproducibility and methodological cautions

-   Keep the original Sentinel-2 cube unchanged; create adaptive outputs
    in a separate Zarr store.
-   Keep the CRS, spatial transform, time coordinates and tile origin
    metadata with every output tile.
-   Do not average categorical labels or SCL codes.
-   Do not replace missing observations with zero reflectance.
-   Apply the same SCL masking logic to both experiments.
-   Fit feature normalization using training data only, then apply the
    same scaling to validation and test data and to both experiments.
-   Keep spatial windows disjoint between training, validation and test
    sets. For final evaluation, consider geographically separated blocks
    to reduce spatial leakage.
-   Exclude partial boundary windows consistently in both experiments
    unless a deliberate edge-window strategy is implemented.
-   Record the allocation table, feature list, random seed, model
    configuration and package versions.
-   Quantile-based resolution allocation is a baseline. Compare it with
    alternative allocation strategies and validate it against downstream
    performance.

## 10. Current status

  -----------------------------------------------------------------------
  Component                           Status
  ----------------------------------- -----------------------------------
  Sentinel-2 source cube              Loaded and inspected

  SCL-based valid-observation         Completed
  analysis                            

  128 × 128 spatial-window design     Defined

  Spectral, gradient and temporal     Calculated
  complexity                          

  Integrated Complexity Score         Calculated

  80 m / 160 m / 320 m allocation     Generated

  Adaptive Zarr tiles                 Generated

  Crop-map alignment                  U-Net workflow prepared; verify
                                      overlap and class distribution

  Vegetation feature generation       Notebook implementation prepared

  U-Net Experiment A vs B             Pending successful execution and
                                      validation
  -----------------------------------------------------------------------

## 11. Intended contribution

The project investigates a practical question:

**Can spatial resolution in an EO data cube be allocated according to
local spatial and temporal complexity, while preserving useful
information for downstream machine-learning tasks?**

Rather than assuming that one spatial resolution is suitable everywhere,
the approach explores a tile-based representation in which the spatial
detail varies according to measured complexity.

The U-Net comparison is the downstream test of whether this
representation is useful, and what accuracy--resolution trade-offs it
introduces.

------------------------------------------------------------------------

*Project: Complexity-Guided Multi-Resolution EO Cube (CG-MREC)*\
*Input data: Sentinel-2 L2A time series and EUCropMap crop labels*\
*Primary CRS: EPSG:3035*
