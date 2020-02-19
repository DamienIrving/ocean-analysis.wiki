![](https://github.com/DamienIrving/ocean-analysis/blob/master/visualisation/drift_paper/cmip6_water_budget.png)

The diagram above is an attempt to map the global mass budget using (monthly timescale) CMIP6 diagnostics.
The full budget (left side of vertical dashed line) involves a number of water reservoirs
(atmosphere, land, sea ice, icebergs, ocean) and the fluxes between them.

| Variable name | Units | Long name | Standard name | Model realm | Comments |
| ---           | ---   | ---       | ---           | ---         | ---      |
| clwvi | kg m-2 | Condensed Water Path | atmosphere mass content of cloud condensed water | atmos | Mass of condensed (liquid + ice) water in the column divided by the area of the column (not just the area of the cloudy portion of the column). Includes precipitating hydrometeors ONLY if the precipitating hydrometeor affects the calculation of radiative transfer in model. |
| evspsbl | kg m-2 s-1 | Evaporation Including Sublimation and Transpiration | water evapotranspiration flux | atmos | At surface; flux of water into the atmosphere due to conversion of both liquid and solid phases to vapor (from underlying surface and vegetation) |
| pr | kg m-2 s-1 | Precipitation | precipitation flux | atmos | At surface; includes both liquid and solid phases from all types of clouds (both large-scale and convective) |
| prw | kg m-2 | Water Vapor Path | atmosphere mass content of water vapor | atmos | Vertically integrated through the atmospheric column. |