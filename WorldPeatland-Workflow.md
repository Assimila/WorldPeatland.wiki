# WorldPeatland Bio-geophysical parameters

To generate WorldPeatland BioGeoPhysical Vegetation parameters, from now on referred to as BGPV params, you can follow the steps below.
The BGPV params are based on two different data sources with different spatial resolution and for a different time period. BGVP params generated from [MODIS](https://modis.gsfc.nasa.gov/data/) and/or from [Sentinel](https://sentinels.copernicus.eu/web/sentinel/home) data. 

## Coarse resolution - MODIS workflow

### 1. Template config

There is a template configuration file `WorldPeatland/code/template_config.yml` which governs which data to fetch and process for all sites. To add a new site we use the template config to generate a site specific config.

By default we process a time period of 10 years from 2013 to 2023. You may wish to edit `start_date` and `end_date` in the template config. Do this before running any downloaders. Do not edit the generated site specific config. 

### 2. Downloaders

This step will download all the MODIS data needed to generate the coarse resolution BGPV params. 
Downloaders could take a couple of days to run, thus it is best to run it in the background (with [nohup](https://linux.die.net/man/1/nohup) or [screen](https://linux.die.net/man/1/screen)) to avoid breaking the workflow.

Navigate to your code directory and run

```bash
python -m WorldPeatland.code.download_modis <site-geojson>
```

where `site-geojson` is the path to the geojson file which defines your site of interest.

The downloader will create a site-specific data directory inside the `ROOT_DATA_DIR` that you define in your `settings.py` file.
You will need to use this site-specific root data directory in later steps.

After running, your `ROOT_DATA_DIR` should have the following structure

```
├── <site>
│   ├── MODIS
│   │   ├── <product>
│   │   │   └── <tile>
│   │   │       ├── <symlink>.hdf
│   │   │       └── ...
│   │   └── ...
│   └── <site>_config.yml
└── raw_tiles
    └── MODIS
        ├── <product>
        │   └── <tile>
        │       ├── <data>.hdf
        │       └── ...
        └── ...
```

The file `<site>_config.yml` is the site specific config, generated from the template config.

We store the modis data in `raw_tiles` directory so that it can be shared across multiple sites.

### 3. Create time series

This step will create the time series for all the datasets downloaded:

```bash
python -m WorldPeatland.code.ts_generator_wp <path-to-site-data> <site-geojson>
```

where `<path-to-site-data>` is the path `ROOT_DATA_DIR/<site>`

This will extract each variable from the MODIS data products and build a datacube (virtual raster dataset), adding directories to `ROOT_DATA_DIR`:

```
├── <site>
│   ├── MODIS
│   │   ├── <product>
│   │   │   └── <tile>
│   │   │       ├── <variable>
│   │   │       │   ├── <variable>.vrt
│   │   │       │   ├── <first>.tif
│   │   │       │   ├── <second>.tif
│   │   │       │   ├── ...
```

### 4. Apply QA settings

For a first run you can use the default QA settings. But if you think a lot of data is missing or the default QA setting is too strict then you can refer to how to change QA settings in the [git wiki](./Change-MODIS-QA-settings).

```bash
python -m WorldPeatland.code.apply_qa <path-to-site-data> <path-to-qa-settings>
```

where `<path-to-qa-settings>` is a directory, and might be `WorldPeatland/QA_settings` to use the default QA settings.

This step will add `interpolated/` directories to `ROOT_DATA_DIR`:

```
├── <site>
│   ├── MODIS
│   │   ├── <product>
│   │   │   └── <tile>
│   │   │       └── <variable>
│   │   │           └── interpolated
│   │   │               └── <single-file>.tif
```

### 5. Smoothing 

```bash
python -m WorldPeatland.code.smoothing <path-to-site-data>
```

This step will add an additional file to the `interpolated/` directories.

```
├── <site>
│   ├── MODIS
│   │   ├── <product>
│   │   │   └── <tile>
│   │   │       └── <variable>
│   │   │           └── interpolated
│   │   │               ├── <file>.tif
│   │   │               └── <file>.<smooth>.tif
```

### 6. Descaling and/or detrending

This script will descale the data, with the second argument removing seasonal trends.

```bash
python -m WorldPeatland.code.pixel_ts <path-to-site-data> False 
```

This step will add an additional file to the `interpolated/` directories.

```
├── <site>
│   ├── MODIS
│   │   ├── <product>
│   │   │   └── <tile>
│   │   │       └── <variable>
│   │   │           └── interpolated
│   │   │               ├── <file>.tif
│   │   │               ├── <file>.<smooth>.tif
│   │   │               └── <file>.<smooth>.<descaled>.tif
```

The final outputs are placed in `ROOT_DATA_DIR/<site>/MODIS/timeSeries/` for convenience.

### 7. Generating uncertainties for all bio-geophysical parameters

In the `WorldPeatland/code` directory there are two files to generate the uncertainties associated with each bio-geophysical parameter:
- qa_weigthing_lai.py
  - Generates the uncertainties for the LAI/FAPAR MODIS products.
  - `python qa_weigthing_lai.py <site_name>` e.g. `python qa_weigthing_lai.py Degero` will generate the following files in the corresponding `time_series` directory:

    `MCD15A3H.061._Fpar_500m.linear.smoothn.1.5_qa_weighted_std_dev.tif`

    `MCD15A3H.061._Lai_500m.linear.smoothn.1.5_qa_weighted_std_dev.tif`

- qa_weigthing_bpp.py
  - Generates the uncertainties for the MODIS LST day/night, albedo and EVI data products.
  - `python qa_weigthing_bpp.py <site_name>` e.g. `python qa_weigthing_bpp.py Degero` will generate the following files in the corresponding `time_series` directory:

    `MCD43A3.061._Albedo_WSA_Band2.linear.smoothn.0.5_qa_weighted_std_dev.tif`

    `MOD13A2.061._1_km_16_days_EVI.linear.smoothn.0.5_qa_weighted_std_dev.tif`

    `MYD11A1.061._LST_Day_1km.linear.smoothn.0.5_qa_weighted_std_dev.tif`

    `MYD11A1.061._LST_Night_1km.linear.smoothn.0.5_qa_weighted_std_dev.tif`

### Finished

And now you should have a geotiff file for each data products for BGPV params cleaned and descaled in the form of a timeseries over the time period indicated in the config file. 

***

# High Resolution - Sentinel workflow

Follow these steps to download and process the Sentinel based vegetation products. The Sentinel data process is split into two, one for Sentinel-2 and another one for Sentinel-1.

## Sentinel-2

The Sentinel-2 surface reflectance bands are used to generate biogeophysical data products—**LAI (Leaf Area Index), FAPAR (Fraction of Absorbed Photosynthetically Active Radiation), FCover (Fraction of Green Vegetation Cover), and Cab (Leaf Chlorophyll Content A and B)**—through a deep neural network model called **MLEONN**. The Sentinel-2 data will be retrieve for year 2017 onwards only (No data available before 2017).

#### **1. Retrieving Sentinel-2 BOA**  
Sentinel-2 BOA (Bottom of Atmosphere) bands can be obtained through the **[creodias](https://creodias.eu/)** platform. The provided code retrieves the specified Sentinel-2 bands for the dates defined in the configuration file from Creodias.  

⚠ **Note:** This retrieval process is specific to Creodias and may not work on other platforms. However, you can simulate the process on a virtual machine with the same storage system as Creodias.  

```bash
python -m WorldPeatland.code.creodias_boa_retrieval <path-to-site-data> <site-json>
```

#### **2. Create cloud probability**

This step will retrieve the Sentinel-2 TOA (Top of Atmosphere) bands to create the cloud probability (cprob) layer. 

```bash
python -m WorldPeatland.code.creodias_mosaic_acm <path-to-site-data> <site-json>
```

#### **3. MLEONN product generation**

This step apply the cloud mask layer, and generate the MLEONN biogeophysical products. You will get at the end of this step monthly geotif files for each of the 4 biogeophysical parameters (LAI, fapar, fcover and cab) already cloud masked. 

```bash
python -m WorldPeatland.code.s2_pre_processing <path-to-site-data>
```

## Sentinel-1

For this step you will need an active Google Earth Engine account and bucket to retrieve Sentinel-1 datasets. 


