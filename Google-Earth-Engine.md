I calculated the NDVI of various EOS satellite data using GEE's java-script based API from the [Top of Atmosphere (TOA)](https://explorer.earthengine.google.com/#detail/LANDSAT%2FLC8_L1T_TOA) and [Surface Reflectance](https://explorer.earthengine.google.com/#detail/LANDSAT%2FLC08%2FC01%2FT1_SR) spectral bands; in some cases GEE provides a pre-calculated [NDVI product](https://explorer.earthengine.google.com/#detail/LANDSAT%2FLC8_L1T_8DAY_NDVI). 

[NDVI function calculator tutorial](https://developers.google.com/earth-engine/tutorial_api_06)

Prior to calculating NDVI, I attempted to remove any pixels that had cloud, cloud shadow, or snow from the image. While this operation was successful for most of the images, there are still pixels which have uncharacteristic spectral reflectances - which upon investigation are typically cloud, shadow, or snow that was not properly classified by GEE's masking algorithms.

Example for VIIRS data with quality control flags:

```
// SR Cloud QA Bit Flags
// Mask out clouds, shadows, and snow
var tmp1_masked = viirs_SA.map(function(image){ 
  return image.updateMask(image.select(['QF1']).neq(0))
});
```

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

|file|
|----|
|[viirs](/javascripts/viirs_rincon_ndvi.js)|
|[modis]()|
|[landsat]()|
|[avhrr]()|
|[sentinel2]()|
|[planetscope]()|