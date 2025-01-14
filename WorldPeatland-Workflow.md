# WorldPeatland Bio-geophysical parameters

To generate WorldPeatland BioGeoPhysical Vegetation parameters, from now on referred to as BGPV params, you can follow the stepped approach below.
The BGPV params are based on two different data sources with different spatial resolution and for a different time period. BGVP params generated from [MODIS](https://modis.gsfc.nasa.gov/data/) and/or from [Sentinel](https://sentinels.copernicus.eu/web/sentinel/home) data. 

### Coarse resolution - MODIS workflow


1.  Output Directory

Start by creating an output directory - a directory to save the data generated in.

2. Template config 

There is a template config file: this config as its name indicates is a template that the code will use to create a site specific template for your specific file and will then refer to the site specific config file to check data catalogue, and the start and end date of the time period you want to generate data for. 
The template is set by default to process the time period of 10 years when the MODIS data is first available. You can change the dates in the config before starting any of the below steps. But after you start your downloaders do not edit the site specific config. 

3. Downloaders

This step will download all the MODIS data needed to generate the coarse resolution BGPV params. 
Downloaders could take a couple of days to run, thus it is best to run it in the background to avoid breaking the workflow:

`nohup python -m downloader_wp_test [path to the geojson you previously created] [Root data directory] > [path to the log file to insert all loggings] &`

The downloader will automatically create a site specific output directory inside the output directory path.

4. Create time series

This step will create the time series for all the datasets downloaded:
python -m ts_generator_wp <site specific output path> <path to same site specific geojson file used in downloaders>

5. Apply QA settings

python apply_qa.py <site specific output path>

6. Smoothing 

python smoothing.py <site specific output path>

7. Descaling and/or detrending

This script will descale the data and if you add argument false: the data will not be detrended
if you input a True the data will be detrended meaning seasonal trends will be remove. 

python pixel_ts.py <site specific output path> False 


And now you should have a geotif file for each data products for BGPV params cleaned and descaled in the form of a timeseries over the time period indicated in the config file. 

***
### Sentinel workflow
1. Downloaders:
 - Google Earth Engine
 - Creodias 
***


