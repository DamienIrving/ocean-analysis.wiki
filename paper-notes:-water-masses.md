## Data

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

The [`calc_basin.py`](https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_basin.py) script was used for defining the basins.

#### `water-mass` and `surface-water-mass` directories

These files contain a variety of variables used in full-depth or surface ocean water mass analysis.

Workflow: [`water_mass_analysis.mk`](https://github.com/DamienIrving/ocean-analysis/blob/master/workflows/water_mass_analysis.mk)   
Script: [`calc_water_mass_components.py`](https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_water_mass_components.py)

Full-depth variables:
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

Surface variables:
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

#### `surface-flux-tos-binned` directory

These files contain the net surface heat (hfds) and freshwater flux (wfo) at the ocean surface.
The data are binned by sea surface temperature (tos)
or the top layer of the full depth sea water potential temperature data (thetao),
depending on which grid the `wfo` data were archived on.

Workflow: [`water_mass_analysis.mk`](https://github.com/DamienIrving/ocean-analysis/blob/master/workflows/water_mass_analysis.mk)  
Script: [`calc_surface_flux_histogram.py`](https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_surface_flux_histogram.py)

Variables:
- `wfo(year, tos, basin)`, "Water Flux Into Sea Water"
- `hfds(year, tos, basin)`, "Downward Heat Flux at Sea Water Surface"

#### `depth-analysis` directory

These files contain various model variables aggregated by depth and basin
(i.e. a mean or sum over the horizontal lat/lon or i/j coordinates).

Workflow: [`ocean_depth_analysis.mk`](https://github.com/DamienIrving/ocean-analysis/blob/master/workflows/ocean_depth_analysis.mk)
Script: [`calc_basin_aggregate.py`](https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_basin_aggregate.py)

Variables:
- `thetao-basin-mean(year, depth, basin)`
- `volcello-basin-sum(depth, basin)`

#### `surface-lat-lon` directory

The files contain various model variables re-mapped to a common lat/lon grid.

Variables:
- `wfo(year, lat, lon)`
- `sos(year, lat, lon)`
- `tos(year, lat, lon)`
- `hfds(year, lat, lon)`

#### `volo-tsdist` and `areao-tsdist` directories
 
These files contain the (full depth) ocean volume or ocean surface area in TS coordinates.
The temperature and salinity values used represent the 2005-2014 monthly climatology.

Scripts: [`calc_vol_ts_dist.py`](https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_vol_ts_dist.py), [`calc_monthly_climatology.py`](https://github.com/DamienIrving/ocean-analysis/blob/master/data_processing/calc_monthly_climatology.py)

Variables:
- `volcello(so, thetao, basin)`, "Ocean Grid-Cell Volume" 
- `areacello(so, thetao, basin)`, "Grid-Cell Area for Ocean Variables"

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

## Manuscripts

#### Sohail T, Zika J, Irving D, Church J (in prep). [50-year changes in fresh water transport from sub-tropical to sub-polar oceans](https://www.overleaf.com/project/5ea6463fe6d6130001db2e54). *Journal of Climate*.

Variables:
- `so_volcello_tbin(year, thetao, basin)` (dedrifted)
- `volcello_tbin(year, thetao, basin)` (dedrifted)
- `wfo_anomaly_tos_binned(year, tos, basin)` (cumulative sum)
- `wfo(year, lat, lon)`
- `sos(year, lat, lon)`

Ensemble: Models that archive `so`, `thetao` and `wfo`.

#### Sohail et al (in prep). [Ocean warming trends in volume percentile space](https://www.overleaf.com/project/5eb37080a4506d00014e3c00). *Journal of Physical Oceanography*.

Variables:
- `thetao_volcello_tbin(year, thetao, basin)` (dedrifted)
- `volcello_tbin(year, thetao, basin)` (dedrifted)
- `hfds_anomaly_tos_binned(year, tos, basin)` (cumulative sum)
- `thetao-basin-mean(year, depth, basin)` (dedrifted)
- `volcello-basin-sum(depth, basin)`
- `tos(year, lat, lon)`
- `hfds(year, lat, lon)`

Ensemble: Models that archive `thetao` and `hfds`.

#### Holmes et al (in prep). [Observed and Modelled Ocean Heat Content Change in Temperature Coordinates](https://www.overleaf.com/project/5ea25ee901895d0001d773f7). *Geophysical Research Letters*.