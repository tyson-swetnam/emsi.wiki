# Welcome to the EMSI wiki!

The following pages are to help guide the user through calculating an EMSI for any available EOS platform on Google's Earth Engine.

***

EMSI is calculated using the NDVI (or some [other vegetation spectral index](https://github.com/tyson-swetnam/emsi/wiki/6.-Calculating-EMSI-with-alternate-difference-indices)) 

<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{200}&space;EMSI_{t}&space;=&space;\rho&space;\frac&space;{x_{t}&space;-&space;\mu_{T}}&space;{\sigma_{T}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{200}&space;EMSI_{t}&space;=&space;\rho&space;\frac&space;{x_{t}&space;-&space;\mu_{T}}&space;{\sigma_{T}}" title="EMSI_{t} = \rho \frac {x_{t} - \mu_{T}} {\sigma_{T}}" /></a>

The original per pixel EMSI, derived using the formula for the [standard score](https://en.wikipedia.org/wiki/Standard_score), is computed using the pixel _x<sub>t</sub>_ [NDVI](https://en.wikipedia.org/wiki/Normalized_difference_vegetation_index) recorded for a given date (_t_) in a given year, and the NDVI mean (_μ_) and NDVI standard deviation (_σ_) for the same date/period across the entire time series or reference time period (_T_). A coefficient _ρ_ is used to normalize or give a positive or negative sign to the index.

The EMSI of each pixel is thus placed in its distinctive statistical location in a 'normal distribution'  that is defined by all a given pixel's EMSI values for the same time period (i.e., same 'Julian' period) across the entire time series.

Tracking the EMSI for each year for a given pixel's 'phenoperiod' roughly yields, with some statistical rigor, interannual trends in (as we like to say) 'climate forcing' and are amenable to inferential analyses. 