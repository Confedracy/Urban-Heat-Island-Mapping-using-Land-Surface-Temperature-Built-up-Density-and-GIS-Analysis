# Urban Heat Island Mapping of Surat Using Remote Sensing and GIS

## Overview

This project investigates the spatial distribution of **Urban Heat Island (UHI)** conditions in **Surat, Gujarat, India**, using satellite-based remote sensing and geospatial analysis. The study derives **Land Surface Temperature (LST)** from Landsat 8 imagery and examines its relationship with vegetation and built-up density using the **Normalized Difference Vegetation Index (NDVI)** and **Normalized Difference Built-up Index (NDBI)**.

The analysis was implemented using **Google Earth Engine (GEE)** and Python-based geospatial tools, with the objective of identifying areas experiencing elevated surface temperatures and assessing how vegetation and urban development are associated with the observed thermal patterns.

---

## Objectives

The project aims to:

* Derive Land Surface Temperature (LST) from Landsat 8 thermal imagery.
* Calculate NDVI to characterize vegetation cover.
* Calculate NDBI to identify built-up and impervious areas.
* Generate spatial maps of LST and urban heat conditions.
* Classify the study area into different UHI intensity zones.
* Quantify the spatial extent of each heat zone.
* Examine the relationship between LST, vegetation, and built-up density.
* Identify potential urban thermal hotspots relevant to sustainable urban planning.

---

## Study Area

**Location:** Surat, Gujarat, India

Surat is a rapidly urbanizing city with extensive residential, industrial, and transportation infrastructure. Its combination of dense built-up development, industrial activity, vegetation, and the Tapi River makes it a suitable study area for examining spatial variations in urban surface temperature.

The analysis uses a defined **Area of Interest (AOI)** covering Surat and clips the satellite imagery to the study region before performing the subsequent calculations.

---

## Data Sources

### Landsat 8 Collection 2 Level-2

Satellite imagery was obtained through the **Google Earth Engine Data Catalog**.

The analysis uses imagery acquired during **April–June 2024**, representing the summer period when thermal differences across urban surfaces are particularly pronounced.

### Bands Used

| Band   | Description        | Application                    |
| ------ | ------------------ | ------------------------------ |
| SR_B2  | Blue               | True-color visualization       |
| SR_B3  | Green              | True-color visualization       |
| SR_B4  | Red                | True-color visualization, NDVI |
| SR_B5  | Near Infrared      | NDVI, NDBI                     |
| SR_B6  | Shortwave Infrared | NDBI                           |
| ST_B10 | Thermal Infrared   | Land Surface Temperature       |

---

## Methodology

The overall workflow is:

```text
Define Area of Interest
        ↓
Load Landsat 8 Imagery
        ↓
Filter by Date and Cloud Cover
        ↓
Cloud Masking
        ↓
Create Composite Image
        ↓
Calculate NDVI
        ↓
Calculate NDBI
        ↓
Derive Land Surface Temperature
        ↓
Calculate UHI Intensity
        ↓
Classify UHI Zones
        ↓
Calculate Spatial Area of Each Zone
        ↓
Statistical Analysis
        ↓
Visualize Results
```

### 1. Image Acquisition and Pre-processing

Landsat 8 Collection 2 Level-2 imagery was filtered according to:

* Area of Interest
* Study period
* Cloud-cover threshold

Cloud-contaminated pixels were removed using the **QA_PIXEL** quality-assurance band.

A median composite was subsequently generated and clipped to the study area.

### 2. NDVI

Vegetation abundance was estimated using:

[
NDVI = \frac{NIR-Red}{NIR+Red}
]

For Landsat 8:

[
NDVI = \frac{SR_B5-SR_B4}{SR_B5+SR_B4}
]

Higher NDVI values generally indicate greater vegetation cover.

### 3. NDBI

Built-up density was estimated using:

[
NDBI = \frac{SWIR-NIR}{SWIR+NIR}
]

For Landsat 8:

[
NDBI = \frac{SR_B6-SR_B5}{SR_B6+SR_B5}
]

Higher NDBI values generally indicate greater concentrations of built-up or impervious surfaces.

### 4. Land Surface Temperature

Land Surface Temperature was derived from the Landsat 8 thermal band **ST_B10** after applying the appropriate Collection 2 radiometric scaling factor and converting the resulting temperature from Kelvin to Celsius.

### 5. UHI Classification

UHI intensity was calculated relative to the mean LST of the study area:

[
UHI = LST-\overline{LST}
]

The analysis also classified LST into five heat zones:

| Class | Temperature Range | Interpretation |
| ----- | ----------------- | -------------- |
| 1     | < 30°C            | Very Low       |
| 2     | 30–35°C           | Low            |
| 3     | 35–40°C           | Moderate       |
| 4     | 40–45°C           | High           |
| 5     | ≥ 45°C            | Very High      |

The spatial extent of each class was calculated using Google Earth Engine's `pixelArea()` function.

### 6. Statistical Analysis

A random sample of pixels was extracted from the combined LST, NDVI and NDBI dataset.

Pearson correlation analysis was used to examine:

* NDVI vs. LST
* NDBI vs. LST

Scatter plots were also generated to visualize these relationships.

---

## Results

### LST Statistics

| Parameter          |  Result |
| ------------------ | ------: |
| Minimum LST        | 27.81°C |
| Maximum LST        | 63.74°C |
| Mean LST           | 42.90°C |
| Standard Deviation |  4.97°C |

### NDVI Statistics

| Parameter    | Result |
| ------------ | -----: |
| Minimum NDVI | -0.176 |
| Maximum NDVI |  0.464 |
| Mean NDVI    |  0.148 |

### NDBI Statistics

| Parameter    | Result |
| ------------ | -----: |
| Minimum NDBI | -0.362 |
| Maximum NDBI |  0.225 |
| Mean NDBI    | -0.041 |

### UHI Spatial Distribution

| UHI Class | Category  | Area (km²) |
| --------- | --------- | ---------: |
| Class 1   | Very Low  |       5.63 |
| Class 2   | Low       |      91.06 |
| Class 3   | Moderate  |     151.90 |
| Class 4   | High      |     369.44 |
| Class 5   | Very High |     416.66 |

The results indicate that a substantial proportion of the study area falls within the **High and Very High** surface-temperature classes. The analysis also indicates that densely developed and industrial regions tend to exhibit higher surface temperatures, while vegetated regions and areas surrounding the Tapi River tend to exhibit comparatively lower temperatures.

The statistical analysis indicates a **negative relationship between vegetation and surface temperature** and a **positive relationship between built-up density and surface temperature**, consistent with the expected thermal effects of vegetation and impervious urban surfaces.

---

## Key Findings

* Industrial and densely built-up regions exhibited comparatively higher LST.
* Vegetated regions generally exhibited lower surface temperatures.
* Areas surrounding the Tapi River showed comparatively lower thermal conditions.
* Higher built-up density was generally associated with increased surface temperature.
* Vegetation demonstrated a cooling association with LST.
* Approximately **416.66 km²** was classified as Very High UHI, while **369.44 km²** was classified as High UHI.

---

## Limitations

* The analysis primarily represents a single seasonal observation period rather than a multi-year time series.
* LST represents **land surface temperature**, not ambient air temperature.
* Atmospheric conditions and emissivity assumptions can introduce uncertainty into LST estimation.
* Landsat's spatial resolution may not capture very small-scale thermal variations within heterogeneous urban environments.
* Correlation analysis identifies association rather than causality.

---

## Future Scope

Potential extensions include:

* Multi-year and seasonal UHI analysis.
* Integration of rainfall, humidity, wind speed and other meteorological variables.
* Higher-resolution satellite data such as Sentinel-2 and ECOSTRESS.
* Machine-learning-based UHI prediction.
* Analysis of the effect of urban greening on thermal conditions.
* Spatial regression or geographically weighted regression to investigate local relationships between urbanization, vegetation and LST.

---

## Technologies and Tools

* **Python**
* **Google Earth Engine**
* **Google Colab**
* **GeoPandas**
* **Rasterio**
* **Geemap**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **SciPy**

---

## Repository Structure

```text
Project-2-UHI-Surat/
│
├── source_code_p2_urban_heat_islands.py
├── README.md
└── ShrinivasKarekar_P2.pdf
```

* `source_code_p2_urban_heat_islands.py` — Python source code exported from Google Colab.
* `ShrinivasKarekar_P2.pdf` — Detailed project report containing methodology, maps, results and discussion.
* `README.md` — Project documentation.

---

## How to Run

The project was developed for **Google Colab** with Google Earth Engine.

1. Open the Python source file in Google Colab.
2. Install any missing dependencies, particularly `geemap` and `osmnx`.
3. Authenticate with Google Earth Engine.
4. Configure an active Google Earth Engine project.
5. Update the Area of Interest and data paths if required.
6. Execute the notebook/script sequentially.

> **Note:** The exported `.py` file contains Colab-specific commands and Earth Engine authentication/project configuration. Some paths and project identifiers may need to be modified before execution in a new environment.

---

## References

1. U.S. Geological Survey (USGS), *Landsat 8 Collection 2 Level-2 Science Product Guide*.
2. Google Earth Engine Developers, *Google Earth Engine Documentation*.
3. Rouse, J. W., Haas, R. H., Schell, J. A., & Deering, D. W. (1974), *Monitoring Vegetation Systems in the Great Plains with ERTS*.
4. Zha, Y., Gao, J., & Ni, S. (2003), *Use of Normalized Difference Built-up Index in Automatically Mapping Urban Areas from TM Imagery*.
5. Weng, Q. (2009), *Thermal Infrared Remote Sensing for Urban Climate and Environmental Studies*.

