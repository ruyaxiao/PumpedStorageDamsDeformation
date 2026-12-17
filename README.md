# InSAR deformation data for the Jurong and Liyang pumped-storage hydropower plants


This dataset accompanies the manuscript *Deformation Signatures of Pumped-Storage Dams Across Engineering Stages: Insights from Decadal InSAR Observations*.

## 📊 Dataset overview

Ascending-track Sentinel-1 observations cover the Jurong (JR) and Liyang (LY) pumped-storage hydropower plants and their surroundings in Jiangsu Province, China. The dataset includes mean line-of-sight (LOS) velocities for both sites, LOS displacement time series for 23 representative points, and interferometric baseline data for Liyang.

| Site | Observation period | Valid measurement points | Representative points |
| :--- | :--- | ---: | ---: |
| Jurong (JR) | January 2022 to June 2026 | 15,618 | 11 |
| Liyang (LY) | April 2015 to June 2026 | 30,684 | 12 |

## Processing software

We used [DSIPro 2.0] developed by Prof. Mi Jiang (https://faculty.csu.edu.cn/jiangmi/zh_CN/index.htm) for distributed scatterer (DS) processing. Prof. Jiang began developing DSIPro at [Sun Yat-sen University](https://sges.sysu.edu.cn/geodesy/en/article/198) and continued its development at Central South University.

We used [StaMPS (Stanford Method for Persistent Scatterers)](https://github.com/dbekaert/StaMPS) developed by Prof. Andy Hooper for PS processing, phase unwrapping and deformation time-series analysis. Prof. Hooper led the development of StaMPS, which began at Stanford University.

## 📁 Data files and manuscript figures

| File | Description | Manuscript reference |
| :--- | :--- | :--- |
| `baselines_info.txt` | Acquisition dates and spatial and temporal baselines for 1,585 interferometric pairs at Liyang | Fig. 2d |
| `liyang_vel.csv` | Mean LOS velocities at the Liyang plant and in the surrounding area | Fig. 6a |
| `jurong_vel.csv` | Mean LOS velocities at the Jurong plant and in the surrounding area | Fig. 6b |
| `JRU1.csv`–`JRU6.csv` | Displacement time series for six points at the JuRong Upper reservoir. JRU1, JRU2, and JRU4 were used for piecewise linear fitting. | Figs. 7a and 8a–c |
| `JRL1.csv`–`JRL4.csv` | Displacement time series for four points at the JuRong Lower reservoir | Fig. 7b |
| `JR01.csv` | Displacement time series for one point in the area surrounding the JuRong plant | Fig. 7b |
| `LYU1.csv`–`LYU6.csv` | Displacement time series for six points at the LiYang Upper reservoir. All six series were detrended for wavelet analysis. | Figs. 9a and 10a–f |
| `LYL1.csv`, `LYL2.csv` | Displacement time series for two points at the LiYang Lower reservoir | Fig. 9b |
| `LY01.csv`–`LY04.csv` | Displacement time series for four points in the area surrounding the LiYang plant | Fig. 9b |

White circles in Figs. 6a and 6b mark the representative points at Liyang and Jurong, respectively.

## 📋 Data fields

### Velocity and displacement time series (CSV)

Each velocity file contains one row per point and the first three fields below. Each time-series file contains one point, with acquisition dates as column headers from the fourth column onward. The Jurong files have 117 date columns each, and the Liyang files have 319.

| Field in the CSV | Description | Unit |
| :--- | :--- | :--- |
| `LON` | Longitude of the measurement point | ° |
| `LAT` | Latitude of the measurement point | ° |
| `VEL` | Mean LOS velocity over the observation period | mm/yr |
| Date column, e.g., `2022/1/25` | LOS displacement on the acquisition date | mm |

The mean LOS velocity in each time-series file matches the corresponding entry in `jurong_vel.csv` or `liyang_vel.csv`.

Positive values indicate motion toward the satellite, and negative values indicate motion away from it. Blank date cells denote missing observations. The valid point counts exclude the `0,0,NaN` row in each velocity file.

### Interferometric baselines (TXT)

`baselines_info.txt` is a space-delimited file with one row per interferometric pair.

| Field | Description | Format or unit |
| :--- | :--- | :--- |
| `Interferograms` | Acquisition dates of the two SAR images | `YYYYMMDD-YYYYMMDD` |
| `Spatial-baseline(m)` | Spatial baseline | m |
| `Temporal-baseline(d)` | Temporal baseline | d |