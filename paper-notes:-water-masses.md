## Outline

In terms of the CMIP6 analysis, we could consider:
* model fidelity compared to observed mean state 
* modeled trends (in historical and perhaps HighResMIP experiments) versus observed trends
* influence of different forcings (DAMIP, SSPs) 
* water mass variability

## Models

First batch (models with historical and ssp585 data for wfo and thetao/so):
- ACCESS-CM2
- ACCESS-ESM1-5
- CanESM5
- CNRM-CM6-1
- CNRM-ESM2-1
- EC-Earth3-Veg
- IPSL-CM6A-LR
> - GISS-E2-1-G (bad wfo - pr dominates)
> - GISS-E2-1-G-CC (bad wfo - pr dominates)
- MIROC-ES2L
- MPI-ESM1-2-HR
> - SAM0-UNICON (bad wfo data)
- UKESM1-0-LL

Second batch (historical data for wfo and thetao/so):
- NorESM2-LM
- NorESM2-MM
- GISS-E2-2-G (request)
> - MRI-ESM2-0 (calculated volume slightly too large - try gr)
- MPI-ESM1-2-LR
- MPI-ESM1-2-HAM
- EC-Earth
- E3SM-1-0
- E3SM-1-1
- FGOALS-g3 (ESGF)
- FGOALS-f3-L
- CNRM-CM6-1-HR (request)
- NESM3

## Data

From the README at `/scratch/public/dbi599`...

Each of the data files has extensive documentation in the file metadata.

The following is a summary of the variables contained in each directory.

Note that the coordinates used in the data files include:
- `year`, "year"
- `so`, "Sea Water Salinity"
- `thetao`, "Sea Water Potential Temperature" or tos, "Sea Surface Temperature"
- `basin`, "Region Selection Index"
  - 11: north_atlantic
  - 12: south_atlantic
  - 13: north_pacific
  - 14: south_pacific
  - 15: indian
  - 16: arctic
  - 17: marginal_seas_and_land
  - 18: globe

(Where the globe includes everything except marginal seas and land.)

The code used for defining the basins can be found at:  
https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_basin.py

#### `areao-tsdist` directory

These files contain the ocean surface area in TS coordinates.
They were calculated using the following script:  
https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_vol_ts_dist.py

The temperature and salinity values used represent the 2005-2014 monthly climatology:  
https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_monthly_climatology.py

Variables:
- `areacello(so, thetao, basin)`, "Grid-Cell Area for Ocean Variables"

#### `surface-water-mass` directory

These files contain a variety of variables used in surface ocean water mass analysis.
They were calculated using the following script:  
https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_water_mass_components.py

Variables:
- `areacello_sbin(year, so, basin)`,
  "Grid-Cell Area binned by salinity"
- `areacello_tbin(year, thetao, basin)`,
  "Grid-Cell Area binned by temperature"
- `so_areacello_sbin(year, so, basin)`,
  "Sea Water Salinity times Grid-Cell Area binned by salinity"
- `so_areacello_tbin(year, thetao, basin)`,
  "Sea Water Salinity times Grid-Cell Area binned by temperature"
- `thetao_areacello_sbin(year, so, basin)`,
  "Sea Water Potential Temperature times Grid-Cell Area binned by salinity"
- `thetao_areacello_tbin(year, thetao, basin)`,
  "Sea Water Potential Temperature times Grid-Cell Area binned by temperature"

#### `water-mass` directory

These files contain a variety of variables used in (full depth) ocean water mass analysis.
They were calculated using the following script:  
https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_water_mass_components.py

Variables:
- `volcello_sbin(year, so, basin)`,
  "Ocean Grid-Cell Volume binned by salinity"
- `volcello_tbin(year, thetao, basin)`,
  "Ocean Grid-Cell Volume binned by temperature"
- `so_volcello_sbin(year, so, basin)`,
  "Sea Water Salinity times Ocean Grid-Cell Volume binned by salinity"
- `so_volcello_tbin(year, thetao, basin)`,
  "Sea Water Salinity times Ocean Grid-Cell Volume binned by temperature"
- `thetao_volcello_sbin(year, so, basin)`,
  "Sea Water Potential Temperature times Ocean Grid-Cell Volume binned by salinity"
- `thetao_volcello_tbin(year, thetao, basin)`,
  "Sea Water Potential Temperature times Ocean Grid-Cell Volume binned by temperature"

#### `wfo-tos-binned` directory

These files contain the net water flux into the surface ocean (wfo).
The data are binned by sea surface temperature (tos) or the top layer of the
full depth sea water potential temperature data (thetao), depending on which grid
the wfo data were archived on:
https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_surface_flux_histogram.py

Variables:
- `wfo(year, tos, basin)`, "Water Flux Into Sea Water"


#### `volo-tsdist` directory

These files contain the (full depth) ocean volume in TS coordinates.
They were calculated using the following script:  
https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_vol_ts_dist.py

The temperature and salinity values used represent the 2005-2014 monthly climatology:  
https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_monthly_climatology.py

Variables:
- `volcello(so, thetao, basin)`, "Ocean Grid-Cell Volume" 


## Results

From the `wfo` binned by `tos` analysis it looks like the P-E amplification pattern in the models is wrong (compared to obs), which might explain why the freshwater inventory doesn't change as dramatically in the models.

## TODO

De-drifting:
* I should probably calculate the temperature timeseries (in temperature bins), salinity timeseries (in temperature bins) and the freshwater inventory (in temperature bins) myself (along with any other key metrics from the observations analysis) so that I can dedrift the final metrics. (The freshwater inventory uses the volume data to figure out (at constant volume) how much freshwater would need to be added to change the salinity by that amount.)