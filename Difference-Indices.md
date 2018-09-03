# Other EOS vegetation indices

In our example, we worked with the NDVI to examine the z-score over time. Other remotely sensed difference indices can be used in place of the NDVI. Here we provide a quick reference to the nm bands for each alternate index, users should read the source material to establish coefficients (_ρ_) for the indices.

**Table: Other indices of vegetation health which could be explored using alternate band combinations.**

| Index | derivation | Reference |
|-------|------------|-----------|
| Moisture Stress Index (MSI) | <a href="https://www.codecogs.com/eqnedit.php?latex=MSI&space;=&space;\frac&space;{\rho&space;1600}&space;{\rho820}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{200}&space;MSI&space;=&space;\frac&space;{\rho&space;1600}&space;{\rho820}"/></a> |[Hunt and Rock 1989](https://www.sciencedirect.com/science/article/pii/0034425789900461); [Hunt, Rock, and Nobel 1987](https://www.sciencedirect.com/science/article/pii/0034425787900940)|
|Global vegetation moisture index (GVMI) |<a href="https://www.codecogs.com/eqnedit.php?latex=GVMI&space;=&space;\frac{(NIR&space;&plus;&space;0.1)&space;-&space;(SWIR&space;&plus;&space;0.02)}{(NIR&space;&plus;0.1)&space;&plus;&space;(SWIR&space;&plus;&space;0.02)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;GVMI&space;=&space;\frac{(NIR&space;&plus;&space;0.1)&space;-&space;(SWIR&space;&plus;&space;0.02)}{(NIR&space;&plus;0.1)&space;&plus;&space;(SWIR&space;&plus;&space;0.02)}"/></a>|[Ceccato et al. 2001](https://www.sciencedirect.com/science/article/pii/S0034425701001912); [Ceccato, Flasse, and Grégoire 2002](https://www.sciencedirect.com/science/article/pii/S0034425702000366) |
|Water Index (WI)| **_WI = ρ900 nm / ρ970 nm_** | [Peñuelas, Pinol, and Ogaya 1997](https://www.tandfonline.com/doi/abs/10.1080/014311697217396) |
|Normalized Difference Water Index (NDWI) | **_NDWI = (ρ860 nm - ρ1240 nm) / (ρ860 nm + ρ1240 nm)_** |[Gao 1996](https://www.sciencedirect.com/science/article/pii/S0034425796000673)|

