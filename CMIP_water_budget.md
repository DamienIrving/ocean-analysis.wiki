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
| evs | kg m-2 s-1 | Water Evaporation Flux Where Ice Free Ocean over Sea | water evapotranspiration flux | ocean | Computed as the total mass of water vapor evaporating from the ice-free portion of the ocean  divided by the area of the ocean portion of the grid cell. |
| evspsbl | kg m-2 s-1 | Evaporation Including Sublimation and Transpiration | water evapotranspiration flux | atmos | At surface; flux of water into the atmosphere due to conversion of both liquid and solid phases to vapor (from underlying surface and vegetation) |
| flandice | kg m-2 s-1 | Water Flux into Sea Water from Land Ice | water flux into sea water from land ice | ocean | Computed as the water flux into the ocean due to land ice (runoff water from surface and base of land ice or melt from base of ice shelf or vertical ice front) into the ocean divided by the area ocean portion of the grid cell. |
| friver | kg m-2 s-1 | Water Flux into Sea Water from Rivers | water flux into sea water from rivers | ocean | Computed as the river flux of water into the ocean divided by the area of the ocean portion of the grid cell. |
| masso | kg | Sea Water Mass | sea water mass | ocean | Total mass of liquid sea water. For Boussinesq models, report this diagnostic as Boussinesq reference density times total volume. | 
| mrtws | kg m-2 | Terrestrial Water Storage | land water amount | land | Mass of water in all phases and in all components including soil, canopy, vegetation, ice sheets, rivers and ground water.
| pr | kg m-2 s-1 | Precipitation | precipitation flux | atmos | At surface; includes both liquid and solid phases from all types of clouds (both large-scale and convective) |
| prra | kg m-2 s-1 | Rainfall Flux | rainfall flux | atmos | Computed as the total mass of liquid water falling as liquid rain  into the ice-free portion of the ocean divided by the area of the ocean portion of the grid cell. |
| prsn | kg m-2 s-1 | Snowfall Flux | snowfall flux | atmos | Computed as the total mass per unit time of solid-phase precipitation falling into the ice-free portion of the ocean divided by the area of the ocean portion of the grid cell. (Snowfall flux includes all types of solid-phase precipitation.) |
| prw | kg m-2 | Water Vapor Path | atmosphere mass content of water vapor | atmos | Vertically integrated through the atmospheric column. |