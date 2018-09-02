# Welcome to the EMSI wiki!

Fuel Moisture Stress Index (FMSI) was first proposed by [Yool (2001)](http://www.tandfonline.com/doi/abs/10.1080/10106040108542177), as a means of measuring the variation in live fuel moisture and thus its relative rigor or stress.



The original per pixel EMSI, derived using the formula for the [standard score](https://en.wikipedia.org/wiki/Standard_score), is computed using the pixel's [NDVI](https://en.wikipedia.org/wiki/Normalized_difference_vegetation_index) recorded for a given time step/period in a given year, and the NDVI mean and NDVI standard deviation for the same time step/period across the entire time series. The FMSI of each pixel is thusly placed in its distinctive statistical location in a 'normal distribution'  that is defined by all a given pixel's FMSI values for the same time period (i.e., same 'Julian' period) across the entire time series.

Tracking the EMSI for each year for a given pixel's 'phenoperiod' roughly yields, with some statistical rigor, interannual trends in (as we like to say) 'climate forcing' and are amenable to inferential analyses. 

[Burgan and Hartford (1993)](https://www.fs.fed.us/rm/pubs_int/int_gtr297.pdf) computed Relative Greenness similarly in terms of using the same 'phenoperiod', producing descriptive statistics for NDVI in the context of live fuel moistures. The FMSI took the next step, converting the NDVI values to standard scores to enable inferential statistics and timeseries analyses. 

# Updates

We are using [Google Earth Engine](https://code.earthengine.google.com/) to extract local and area values of the NDVI from a range of NASA and ESA satellites (Table 1), the [Daymet v3](https://daymet.ornl.gov/) gridded climate series and the [Gridmet](https://climate.northwestknowledge.net/METDATA/) [NFDRS fire danger indices](https://www.wfas.net/nfdrs2016/index.php/en/component/tags/tag/8-fire-danger-indices)(Table 2).