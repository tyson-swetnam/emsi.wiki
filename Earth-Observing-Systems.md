
**EOS sense in radiometric wavelengths (𝜆) in the visible and near infrared (400 - 700 nanometer [nm]) spectra**

Table 1: Satellites with NDVI radiometric bands, spatial, temporal resolution, and available dates.

|Satellite|Red|NIR|Spatial (meters)|Temporal (days)|Dates Available|
|---------|---|---|----------------|---------------|---------------|
|[PlanetScope](https://www.planet.com/)|590 - 670 (Band 3)|780 - 860 (Band 4)|3|daily|7/2014-Present|
|[Sentinel-2](https://sentinel.esa.int/web/sentinel/home)|645.5 - 683.5 (Band 4)|762.6 - 906.7 (Band 8)|10|10 days|7/2105-Present|
|[Landsat 4]()|band3|band4|30|7,16|8/1982-12/1998?|
|[Landsat 5](https://landsat.usgs.gov/landsat-5-history)|630 - 690 (Band 3)|770 - 900 (Band 4)|30|7,16|4/1984-11/2011|
|[Landsat 7](https://landsat.gsfc.nasa.gov/landsat-7/)|631 - 692 (Band 3)|772- 898 (Band 4)|30|7,16|6/1999-Present | 
|[Landsat 8](https://landsat.usgs.gov/landsat-8)|636 - 673 (Band 4)|851 - 879 (Band 5)|30|16|4/2013-Present|
|[MODIS](https://modis.gsfc.nasa.gov/)|620 - 670 (Band 1)|841 - 876 (Band 2)|250, 500|daily,16|2/2000-Present|
|[AVHRR](http://noaasis.noaa.gov/NOAASIS/ml/avhrr.html)|580 - 680 (Band 1)|725 - 1100 (Band 2)|1090|daily|6/1981-Present|
|[VIIRS](https://jointmission.gsfc.nasa.gov/viirs.html)|600 - 680 (Band I1)|846 - 885 (Band I2)|375|daily|1/2012-Present|

The current fleet of EOS available on Google Earth Engine include:

## Sentinel-2

<img src="https://github.com/tyson-swetnam/emsi/blob/master/images/Sentinel_2-IMG_5873-trans.png" width="250">

[Sentinel-2](https://www.esa.int/Our_Activities/Observing_the_Earth/Copernicus/Sentinel-2), launched in June 2015, administered by the European Space Agency (ESA) as part of the Copernicus Program, performs terrestrial observations for forest monitoring, land cover change detection, and natural disaster management. There are currently two identical satellites, Sentinel 2A and 2B, in orbit. The two platforms have minor 1 to 5 nm differences in the radiometric calibrations of their spatial and spectral resolutions. 

## Landsat 4/5/7/8

<img src="https://github.com/tyson-swetnam/emsi/blob/master/images/ldcm_still1_COL11.png" width="250">

Since 1972, the [Landsat](https://landsat.usgs.gov/) series has continuously acquired space-based images of the Earth’s land surface, providing data for land use and land change research. The Landsat continuity mission, now Landsat 8 carries both the Operational Land Imager (OLI) and Thermal Infrared Sensor (TIRS). Landsat has a 16-day interval with multi-spatial resolution. 

We use the [LEDAPS](https://landsat.usgs.gov/landsat-surface-reflectance-data-products) surface reflectance product, hosted by GEE. 

[LEDAPS Product Guide](https://landsat.usgs.gov/sites/default/files/documents/ledaps_product_guide.pdf)

## MODIS

<img src="https://github.com/tyson-swetnam/emsi/blob/master/images/Aqua_spacecraft_model.png" width="250">

[Moderate Resolution Imaging Spectroradiometer (MODIS)](https://modis.gsfc.nasa.gov/about/) on board the NASA Terra and Aqua satellites began collecting data in 1999. MODIS has a 16-day interval, multi-spatial resolution, products for vegetation greenness. There are two indices, the NDVI which provides continuity with the NOAA AVHRR NDVI time series for long-term historical and climate change applications, and the enhanced vegetation index (EVI) which minimizes canopy soil noise in dense vegetation. 

## AVHRR Series

<img src="https://github.com/tyson-swetnam/emsi/blob/master/images/NOAA19.png" width="250">

The primary mission of the [Advanced Very High Resolution Radiometer (AVHRR)](https://podaac.jpl.nasa.gov/AVHRR-Pathfinder) has been to monitor clouds and thermal emissions from the Earth surface. AVHRR data have been collected continuously since 1981. Due to the long period of observational data the sensor has also been used to monitor global land use and land change. 

## VIIRS
 
<img src="https://github.com/tyson-swetnam/emsi/blob/master/images/14400221455_f97c692bb3_b.jpg" width="250">
 
The [Visible Infrared Imaging Radiometer Suite (VIIRS)](https://jointmission.gsfc.nasa.gov/viirs.html) began operation in October 2011. VIIRS observes atmosphere, ocean, and land surface at the same temporal resolution as AVHRR and MODIS platforms with several improvements. VIIRS produces two data sets, one used by the National Oceanic and Atmospheric Administration (NOAA) for use by the National Weather Services (NWS), and the other for NASA known as the Earth System Data Records (ESDR). The VIIRS ESDR data are used to monitor and investigate changes in vegetation and land cover / land use as well as the Earth’s energy budget at regional to global scale.

# Private EOS data

## PlanetScope	
<img src="https://github.com/tyson-swetnam/emsi/blob/master/images/dove.png" width="250">

[PlanetScope](https://www.planet.com/products/planet-imagery/) (3 m) is a global 4-band daily image product operated by [Planet Labs](https://www.planet.com/) which began operation in mid 2015. The PlanetScope satellite constellation constitutes a 140+ CubeSat 3U form factor (10 cm × 10 cm × 30 cm) flock of ‘dove’ satellites. Planet Labs recently announced its Mission 1: “to image the entire terrestrial Earth surface every day,” to be complete and operational. These represent approximately 150 million km²/day of new imagery for use by resource managers.
