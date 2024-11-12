The WorldPeatland Integrated Indicators will consolidate data from key variables to monitor peatland condition. These variables include a combination of hydrological variables  (soil moisture, water table, etc), surface motion (vertical speed rate) and different vegetation bio-geophysical parameters (LAI, albedo, temperature, etc.).

### Variables

1. **Hydrology**
   - Bias-corrected Water Level ($WL_{\text{7D}}$) will be generated at 100m with weekly temporal resolution. Time period 2015-01 - 2023-12

2. **Surface motion**
   - Ground deformation ($GD_{\text{12D}}$) will be generated at 15m every 12 days. Time period 2021-01 - 2024-02 

3. **Vegetation bio-geophysical parameters**
   - Land Surface Temperature ($LST_{\text{1D}}$) at 1km with daily temporal resolution. Time period 2013-06 - 2023-06
   - Enhance Vegetation Index ($EVI_{\text{16D}}$) at 1km with 16-day temporal resolution. Time period 2013-06 - 2023-06
   - Leaf Area Index and Fraction and Fraction of Absorbed Photosynthetically Active Radiation ($LAI_{\text{8D}}$) / ($FAPAR_{\text{8D}}$) at 500m with 8-day temporal resolution. Time period 2013-06 - 2023-06
   - Albedo ($A_{\text{16D}}$) at 500m with daily temporal resolution. Time period 2013-06 - 2023-06
   - Net evapotranspiration ($ET_{\text{8D}}$) at 500m with 8-day temporal resolution. Time period 2013-06 - 2023-06
   - Burned area ($BA_{\text{1Y}}$) at 500m produced annually. Time period 2013-06 - 2023-06
   - SAR cross-polarisation ratio ($CR_{\text{12D}}$) at 10m with 12-day temporal resolution. Time period 2016-01 - 2023-03
   - Sentinel-2 ($LAI_{\text{10D}}$) / ($FAPAR_{\text{10D}}$) at 20m with 10-day temporal resolution. Time period 2017-01 - 2023-12


### Data Pre-processing

1. **Spatial and Temporal Alignment**:
   - Ensure that all data sets are spatially aligned (same grid or region) and temporally consistent (same time period). The baseline spatial resolution and coordinate reference system (CRS) to be used is the corresponding UTM zone for every site at 20m pixel size.

   **All datasets should be reprojected/subsetted to match that grid/resolution.**

### Per-time step indicator
For every variable standardise anomalies should be created. To calculate the standardised anomaly for a specific observation $(x)$ of a variable:

$\[
z = \\frac{x - \\mu}{\\sigma}
\]$

where:

- $z$ is the standardised anomaly or z-score,
- $x$ is the observed value of the variable,
- $\mu$ is the climatology mean (the long-term average for the variable at a particular time step),
- $\sigma$ is the climatology standard deviation (the measure of variability around the mean at a particular time step).

Since we are subtracting the climatology mean from the observation and then divides by the climatology standard deviation, this results in a z-score that indicates how many standard deviations the observation $(x)$ is from the mean $(\mu)$. 

This z-score is a dimensionless quantity, hence the approach allows such inherently different variables to be combined in a single index/indicator while preserving the accuracy of the components. For any individual variable, the z-score corresponds to how unusual that day's/week’s/season’s value is, compared to the reference period mean and standard deviation for that day/week/season. Hence, each component is in units of the standard deviation of that quantity.

The expression for WorldPeatland integrated indicator will be

$\[
WPII = \\mu( WL_{\text{z}} + GD_{\text{z}} + VBGP_{\text{z}} )
\]$

### Multi-temporal indicator

To obtain an indicator that combines the temporal trends of individual variables into a single indicators, it is possible to categorise each variable’s trend (e.g., increasing, decreasing, stable)

Increasing = +1
Stable = 0
Decreasing = -1

then set some trend scores by defining some weights for each variable

then apply the defined rules to combine trend scores from each variable...
