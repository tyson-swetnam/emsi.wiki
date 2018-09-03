I calculated the NDVI of various EOS satellite data in GEE's javascript API using [Top of Atmosphere (TOA)](https://explorer.earthengine.google.com/#detail/LANDSAT%2FLC8_L1T_TOA) and [Surface Reflectance](https://explorer.earthengine.google.com/#detail/LANDSAT%2FLC08%2FC01%2FT1_SR) bands; in some cases GEE provides a pre-calculated [NDVI product](https://explorer.earthengine.google.com/#detail/LANDSAT%2FLC8_L1T_8DAY_NDVI). 

[NDVI function calculator tutorial](https://developers.google.com/earth-engine/tutorial_api_06)

Prior to calculating NDVI, I attempted to remove any pixels with cloud, cloud shadow, or snow from the layers. While this operation was successful for most of the images, there are still pixels which have uncharacteristic spectral reflectances. Upon further investigation, I found these low values are typically cloud, shadow, or snow pixels that was not properly flagged by GEE's masking algorithms. I removed these points later in the analysis, once the data are in R.

Example for MODIS data with quality control flags:
 
```
// Mask out clouds, shadows, and snow
var tmp1_masked = modis_SA.map(function(image){ 
  return image.updateMask(image.select(['SummaryQA']).eq(0))
});
```

SummaryQA: Pixel reliability summary QA

* `-1` Fill/No data: Not processed
* `0` Good data: Use with confidence
* `1` Marginal data: Useful but look at detailed QA for more information
* `2` Snow/ice: Pixel covered with snow/ice
* `3` Cloudy: Pixel is cloudy

Be setting the flag to only use "Good data" equal to `0` I hope to only have quality pixels in my extraction.

[Example import of MODIS data](https://geohackweek.github.io/GoogleEarthEngine/06-time-series/) with the 16-day NDVI pre-calculated [MODIS/MOD13Q1](https://explorer.earthengine.google.com/#detail/MODIS%2F006%2FMOD13Q1) product: 

```
var modis_collection = ee.ImageCollection("MODIS/MOD13Q1"),
```

Example of computing NDVI from the [VIIRS Surface Reflectance](https://explorer.earthengine.google.com/#detail/NOAA%2FVIIRS%2F001%2FVNP09GA) spectral bands: 

```
// Compute the Normalized Difference Vegetation Index (NDVI).
// Use this function to add variables for NDVI, time and a constant
var calc_ndvi = function(tmp1_masked) {
  return tmp1_masked
    .addBands(tmp1_masked.normalizedDifference(['M7', 'M5']).rename('NDVI')).float()
    // Add a constant band.
    .addBands(ee.Image.constant(1));
};
```

The GEE query defaults to 5,000 layers at a time. Some of EOS time series are long, and the interval daily, the GEE engine times out for these long time series when the range of dates is set too long. I re-ran the query several times, typically at a decadal scale, to generate exportable .csv files and simply merged them post-hoc.

I have provided javascript scripting examples for each EOS:

|examples|
|----|
|[viirs](https://github.com/tyson-swetnam/fmsi/blob/master/javascripts/viirs_rincon_ndvi.js)|
|[modis](https://github.com/tyson-swetnam/fmsi/blob/master/javascripts/modis_rincon_ndvi.js)|
|[landsat](https://github.com/tyson-swetnam/fmsi/blob/master/javascripts/landsat_rincon_ndvi.js)|
|[avhrr]()|
|[sentinel2]()|
