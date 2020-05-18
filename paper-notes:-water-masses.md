## Manuscripts

[50-year changes in fresh water transport from sub-tropical to sub-polar oceans](https://www.overleaf.com/project/5ea6463fe6d6130001db2e54) (i.e the water mass paper)

[Ocean warming trends in volume percentile space](https://www.overleaf.com/project/5eb37080a4506d00014e3c00)

[Observed and Modelled Ocean Heat Content Change in Temperature Coordinates](https://www.overleaf.com/project/5ea25ee901895d0001d773f7)

## Models

All models have data for both the `historical` and `piControl` experiments.
(Ticks indicates that the binning/processing has been done.)

`thetao`, `so` and `wfo` models included (17):

- [x] ACCESS-CM2
- [x] ACCESS-ESM1-5
- [x] CanESM5
- [ ] CanESM5-CanOE (download everything)
- [x] CNRM-CM6-1
- [x] CNRM-ESM2-1 
- [ ] EC-Earth (waiting on `wfo`, `historical` request)
- [x] EC-Earth3-Veg
- [x] FGOALS-f3-L
- [ ] HadGEM3-GC31-LL (download `historical`)
- [x] IPSL-CM6A-LR
- [x] MIROC-ES2L
- [x] MPI-ESM1-2-HR*
- [x] MPI-ESM1-2-LR*
- [x] NorESM2-LM#
- [x] NorESM2-MM#
- [x] UKESM1-0-LL

Additional `thetao` models (17):

- [ ] BCC-CSM2-MR
- [ ] BCC-ESM1
- [ ] CAMS-CSM1-0
- [ ] INM-CM4-8
- [ ] INM-CM5-0
- [ ] MIROC6
- [ ] GISS-E2-1-H
- [ ] CESM2-FV2
- [ ] CESM2
- [ ] CESM2-WACCM-FV2
- [ ] CESM2-WACCM
- [ ] NorCPM1
- [ ] GFDL-CM4
- [ ] GFDL-ESM4
- [ ] CIESM
- [ ] MCM-UA-1-0

Issues (6):

- [ ] CNRM-CM6-1-HR (high resolution)
- [ ] E3SM-1-0* (ocean volume problem)
- [ ] E3SM-1-1* (ocean volume problem)
- [ ] FGOALS-g3 (`thetao`, `historical` doesn't exist for `r1i1p1f1`, missing for other runs)
- [x] MPI-ESM1-2-HAM* (branch time issues)
- [ ] MRI-ESM2-0 (ocean volume problem with gn and gr)

Excluded (7):

- [ ] AWI-CM-1-1-MR (no `areacello` or `volcello` data)
- [ ] AWI-ESM-1-1-LR (no `areacello` or `volcello` data)
- [x] CAS-ESM2-0 (`wfo` fluxes way too small)
- [x] GISS-E2-1-G* (`pr` dominates `wfo`)
- [x] GISS-E2-1-G-CC* (`pr` dominates `wfo`)
- [ ] NESM3 (no `areacello` or `volcello` data)
- [x] SAM0-UNICON (bad `wfo` - zero values everywhere)


*Ocean mass budget doesn't close after de-drifting.  
#Virtual salt flux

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

#### `surface-flux-tos-binned` directory

These files contain the net surface heat (hfds) and freshwater flux (wfo) at the ocean surface.
The data are binned by sea surface temperature (tos) or the top layer of the
full depth sea water potential temperature data (thetao), depending on which grid
the wfo data were archived on:
https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_surface_flux_histogram.py

Variables:
- `wfo(year, tos, basin)`, "Water Flux Into Sea Water"
- `hfds(year, tos, basin)`, "Downward Heat Flux at Sea Water Surface"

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