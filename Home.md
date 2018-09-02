# Welcome to the EMSI wiki!

Fuel Moisture Stress Index (FMSI) was first proposed by [Yool (2001)](http://www.tandfonline.com/doi/abs/10.1080/10106040108542177), as a means of measuring the variation in live fuel moisture and thus its relative rigor or stress.



The original per pixel EMSI, derived using the formula for the [standard score](https://en.wikipedia.org/wiki/Standard_score), is computed using the pixel's [NDVI](https://en.wikipedia.org/wiki/Normalized_difference_vegetation_index) recorded for a given time step/period in a given year, and the NDVI mean and NDVI standard deviation for the same time step/period across the entire time series. The FMSI of each pixel is thusly placed in its distinctive statistical location in a 'normal distribution'  that is defined by all a given pixel's FMSI values for the same time period (i.e., same 'Julian' period) across the entire time series.

Tracking the EMSI for each year for a given pixel's 'phenoperiod' roughly yields, with some statistical rigor, interannual trends in (as we like to say) 'climate forcing' and are amenable to inferential analyses. 

[Burgan and Hartford (1993)](https://www.fs.fed.us/rm/pubs_int/int_gtr297.pdf) computed Relative Greenness similarly in terms of using the same 'phenoperiod', producing descriptive statistics for NDVI in the context of live fuel moistures. The FMSI took the next step, converting the NDVI values to standard scores to enable inferential statistics and timeseries analyses. 

# Updates

We are using [Google Earth Engine](https://code.earthengine.google.com/) to extract local and area values of the NDVI from a range of NASA and ESA satellites (Table 1), the [Daymet v3](https://daymet.ornl.gov/) gridded climate series and the [Gridmet](https://climate.northwestknowledge.net/METDATA/) [NFDRS fire danger indices](https://www.wfas.net/nfdrs2016/index.php/en/component/tags/tag/8-fire-danger-indices)(Table 2).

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

Table 2: Google Earth Engine climate and fire fuels products

| Platform |Data type|Spatial (meters)|Temporal (days)|Dates Available|
|----------|---------|----------------|---------------|---------------|
|[Daymet](https://daymet.ornl.gov/)| temperature (C), vapor pressure (pascal), precipitation (mm)|1 km|daily|1980-Present|
|[Gridmet](https://climate.northwestknowledge.net/METDATA/)|climate, [NFDRS fire danger indices](https://www.wfas.net/nfdrs2016/index.php/en/component/tags/tag/8-fire-danger-indices)|~4 km|daily|1979-2013|