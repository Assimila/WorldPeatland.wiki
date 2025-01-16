# Welcome to the WorldPeatland Wiki!

If you've arrived here, it means you want to create BioGeoPhysical vegetation parameters for a peatland site. These parameters are one of the key component of the WorldPeatland Health Indicator.

## Prerequisites

1. A virtual machine running on Creodias, to access the EODATA archive
    * anaconda or miniconda installed
2. Google Earth Engine account
    * Here is the [link](https://code.earthengine.google.com/register) to create your Google Earth Engine account, you can create the free of charge individual one if not associated with a commercial business account.
3. Earth Data account 
   * Here is the [link](https://urs.earthdata.nasa.gov/users/new) to create your Earth Data (LPDACC) account to be able to download MODIS data. 

## Steps to Get Started:

### 1. Create directories

for data and code as you see fit, e.g.

```bash
mkdir ~/data
mkdir ~/code
```

These directories are referred to as `root data directory` and `code directory`.

### 2. Clone repositories

```bash
cd ~/code
git clone git@github.com:Assimila/WorldPeatland.git
cd WorldPeatland
git checkout -b operation origin/operation
cd ..
git clone git@github.com:GerardoLopez/TATSSI.git
cd TATSSI
git checkout -b worldpeatland origin/tatssi_worldpeatland
cd ..
```

### 3. Set Up the Python Environment

```bash
cd ~/code
cd WorldPeatland
conda env create -f worldpeatland_environment.yml
conda activate worldpeatland
```

### 4. Store your credentials on disk

Store your Earth Data username and password in a json file similar to the example below. 
```
{
    "url": "https://e4ftl01.cr.usgs.gov/",
    "username": "<username>",
    "password": "<password>"
}
```
Then add the path to your credential json into `settings.py` under the variable named: `EARTH_DATA_CRED`

### 5. Create a GeoJSON File for Your Peatland Site
FYI do not skip this step, a shapefile with an exact delineation polygon with an outline of peat extent will not work to process and create the vegetation data. You need to create a bounding box over the area, thus this polygon (square, rectangle) can contain peat and non-peat areas.

Follow these steps to create your input peatland site to generate the vegetation parameters:

. i. Use [geojson.io](https://geojson.io/#map=2/0/20) to create a closed polygon (not lines) or a bounding box outlining your peatland site. You can do that by using the 'Draw Rectangular polygon (r)' from the tool bar on the left of the map. Now you have the coordinates of you bounding box. 

. ii. You now need to input attributes to your bounding box.
Go to the 'Table' section and insert a new column for each of these points below:
* one column called: 'site_area' (please use the exact names of the columns) and then write under this column the name of your site (do not include any white spaces in the name of your site). 
* 'country' this column is used to download VIIRS data follow the same country nomenclature VIIRS uses 

. iii. Save your bounding box as a GeoJSON file.

i.e. This is an example geojson site:

```bash
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "site_area": "Degero",
        "country": "Sweden",
        "biome": "boreal",
        "site_condition": "natural peatlands",
        "main_vegetation": "fen "
      },
      "geometry": {
        "coordinates": [
          [
            [
              19.4425930710917,
              64.2372650939366
            ],
            [
              19.6938818612982,
              64.2355569375077
            ],
            [
              19.6956374665168,
              64.0871845721421
            ],
            [
              19.4433997005164,
              64.0867100842452
            ],
            [
              19.4425930710917,
              64.2372650939366
            ]
          ]
        ],
        "type": "Polygon"
      }
    }
  ]
}
```

### 6. Proceed to workflow

Proceed to [workflow](./WorldPeatland-Workflow).
