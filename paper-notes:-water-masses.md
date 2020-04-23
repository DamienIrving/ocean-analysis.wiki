## Models

All models that archive `wfo` for the historical and piControl
experiments are listed.

Included:
- [x] ACCESS-CM2
- [x] ACCESS-ESM1-5
- [x] CanESM5
- [x] CNRM-CM6-1
- [ ] CNRM-CM6-1-HR
- [x] CNRM-ESM2-1
- [ ] EC-Earth (need to download historical data)
- [x] EC-Earth3-Veg
- [ ] FGOALS-g3 (need to download data)
- [ ] GISS-E2-2-G (download required?)
- [x] IPSL-CM6A-LR
- [x] MIROC-ES2L
- [ ] MRI-ESM2-0 (calculated volume slightly too large - try gr)
- [x] UKESM1-0-LL

Issues:

- [ ] FGOALS-f3-L (ocean volume problem)

Possible exclusions:

- [ ] MPI-ESM1-2-HAM (mass budget doesn't close after de-drifting; branch time issues)
- [x] MPI-ESM1-2-HR (mass budget doesn't close after de-drifting)
- [x] MPI-ESM1-2-LR (mass budget doesn't close after de-drifting)

Excluded:

- E3SM-1-0 (mass budget doesn't close after de-drifting)
- E3SM-1-1 (mass budget doesn't close after de-drifting)
- GISS-E2-1-G (bad `wfo` - `pr` dominates, no ocean mass budget closure after drift removal)
- GISS-E2-1-G-CC (bad `wfo` - `pr` dominates, no ocean mass budget closure after drift removal)
- NESM3 (no `areacello` or `volcello` data)
- NorESM2-LM (virtual salt flux - not sure how it influences `wfo`)
- NorESM2-MM (virtual salt flux - not sure how it influences `wfo`)
- SAM0-UNICON (bad `wfo` - zero values everywhere)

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

## TODO

De-drifting:
* I should probably calculate the temperature timeseries (in temperature bins), salinity timeseries (in temperature bins) and the freshwater inventory (in temperature bins) myself (along with any other key metrics from the observations analysis) so that I can dedrift the final metrics. (The freshwater inventory uses the volume data to figure out (at constant volume) how much freshwater would need to be added to change the salinity by that amount.)