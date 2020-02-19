![](https://github.com/DamienIrving/ocean-analysis/blob/master/visualisation/drift_paper/cmip6_water_budget.png)

The diagram above is an attempt to map the global mass budget using (monthly timescale) CMIP6 diagnostics
(see diagnostic definitions below).
As it stands, the suite of CMIP6 diagnostics is not sufficient to characterize the full mass budget
(shown on the left side of vertical dashed line),
which consists of a number of water reservoirs
(atmosphere, land, sea ice, icebergs, ocean) and the fluxes between them.
One of the reservoirs doesn't map to any diagnostic (mass of icebergs)
and a number of other budget terms weren't listed as high priority diagnostics
and thus many/most modeling groups didn't archive them (e.g. `mrtws`).

It is possible, however,
to fully characterize and assess closure of the mass budget for the
atmosphere and ocean:
- A cumulative atmospheric mass flux (`pr - evspsbl`) should be reflected
in a corresponding change in storage (`clwvi + prw`)
- A cumulative ocean mass flux (`wfo`) should be reflected
in a corresponding change in ocean mass (`masso`)

The residual between the moisture flux out of the atmosphere (`pr - evspsbl`)
and into the ocean (`wfo`) on decadal and longer timescales
represents some combination of a change to terrestrial water storage,
the volume of global ice (in the form of ice sheets, sea ice and icebergs)
and/or mass leakage within/between the land and/or ice components of the model.
A residual much larger than current observed changes in terrestrial water storage
and ice volume would suggest significant mass leakage. 

| Variable name | Units | Long name | Standard name | Model realm | Comments |
| ---           | ---   | ---       | ---           | ---         | ---      |
| clwvi | kg m-2 | Condensed Water Path | atmosphere mass content of cloud condensed water | atmos | Mass of condensed (liquid + ice) water in the column divided by the area of the column (not just the area of the cloudy portion of the column). Includes precipitating hydrometeors ONLY if the precipitating hydrometeor affects the calculation of radiative transfer in model. |
| evspsbl | kg m-2 s-1 | Evaporation Including Sublimation and Transpiration | water evapotranspiration flux | atmos | At surface; flux of water into the atmosphere due to conversion of both liquid and solid phases to vapor (from underlying surface and vegetation) |
| pr | kg m-2 s-1 | Precipitation | precipitation flux | atmos | At surface; includes both liquid and solid phases from all types of clouds (both large-scale and convective) |
| prw | kg m-2 | Water Vapor Path | atmosphere mass content of water vapor | atmos | Vertically integrated through the atmospheric column. |