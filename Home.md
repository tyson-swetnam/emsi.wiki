# Welcome to the EMSI wiki!

You can also view are materials here: https://tyson-swetnam.github.io/emsi

The following pages are to help guide you through our process for calculating the Ecosystem Moisture Stress Index (EMSI) for any available EOS platform, on Google's Earth Engine.

***

<a href="https://www.lucidchart.com/documents/view/d98c6a1a-2ffa-4b74-b67d-b0728f912a76/0"><img src="https://github.com/tyson-swetnam/emsi/blob/master/images/EMSIfig2.png" width="1000">

The EMSI is derived using the formula for the [standard score](https://en.wikipedia.org/wiki/Standard_score) or **z-score** where the pixel (_xy_) or area average value, _τ<sub>i</sub>_, of the [Normalized Difference Vegetation Index (NDVI)](https://en.wikipedia.org/wiki/Normalized_difference_vegetation_index) for Julian day or period of interest (_t_); minus the NDVI mean (_μ_), divided by NDVI standard deviation (_σ_) for the same date/period across the entire time series or reference time period (_T_). A coefficient _ρ_ is used to normalize or give a positive or negative sign to the index.

In our examples, we calculate EMSI using the familiar NDVI. Other [vegetation spectral indices](https://github.com/tyson-swetnam/emsi/wiki/6.-Calculating-EMSI-with-alternate-difference-indices) may be more useful for specific use cases.

The EMSI of each pixel is thus placed in its distinctive statistical location in a 'normal distribution'  that is defined by all a given pixel's NDVI values for the same Julian date across the reference period.

Tracking the EMSI for a given pixel's 'phenoperiod' roughly yields, with some statistical rigor, interannual trends in (as we like to say) 'climate forcing' and are amenable to inferential analyses. 