## Manuscripts

#### Sohail et al (in prep). [Changes in ocean heat content driven by trends in surface heat fluxes](https://www.overleaf.com/project/5eb37080a4506d00014e3c00). *Geophysical Research Letters*.

Variables:
- `thetao_volcello_tbin(year, thetao, basin)` (dedrifted)
- `volcello_tbin(year, thetao, basin)` (dedrifted)
- `hfds_anomaly_tos_binned(year, tos, basin)` (cumulative sum)
- `thetao-basin-mean(year, depth, basin)` (dedrifted; with a Southern Ocean basin)
- `volcello-basin-sum(depth, basin)`
- `areacello_tbin(year, thetao, basin)`

Ensemble: Models that archive `thetao` and `hfds`.

#### Sohail T, Zika J, Irving D, Church J (in prep). [50-year changes in fresh water transport from sub-tropical to sub-polar oceans](https://www.overleaf.com/project/5ea6463fe6d6130001db2e54). *Journal of Climate*.

Variables:
- `so_volcello_tbin(year, thetao, basin)` (dedrifted)
- `volcello_tbin(year, thetao, basin)` (dedrifted)
- `wfo_anomaly_tos_binned(year, tos, basin)` (cumulative sum)
- `wfo(year, lat, lon)`
- `sos(year, lat, lon)`

Ensemble: Models that archive `so`, `thetao` and `wfo`.

#### Holmes et al (in prep). [Observed and Modelled Ocean Heat Content Change in Temperature Coordinates](https://www.overleaf.com/project/5ea25ee901895d0001d773f7). *Geophysical Research Letters*.


## CMIP6 Data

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

#### Models

All models listed below have archived the `thetao` and `so` variables
for both the `historical` and `piControl` experiments.
The limiting factor on the size of the ensembles for the various papers being written
is the availability of the `wfo` or `hfds` variable. 
- :heavy_check_mark: - has been processed
- :white_check_mark: - might be included in the ensemble (the data exists) but not yet processed
- :no_entry_sign: - there's something (prohibitively) wrong with the data
- :x: - data doesn't exist

| Model | `wfo` | `hfds` | problems |
| ---   | ---   | ---    | ---      |
| ACCESS-CM2 | :heavy_check_mark: | :heavy_check_mark: |  |
| ACCESS-ESM1-5 | :heavy_check_mark: | :heavy_check_mark: |  |
| AWI-CM-1-1-MR | :no_entry_sign: | :no_entry_sign: | no `areacello` or `volcello` data |
| AWI-ESM-1-1-LR | :no_entry_sign: | :no_entry_sign: | no `areacello` or `volcello` data |
| BCC-CSM2-MR | :x: | :x: |  |
| BCC-ESM1 | :x: | :x: |  |
| CAMS-CSM1-0 | :x: | :heavy_check_mark: |  |
| CAS-ESM2-0 | :no_entry_sign: | :no_entry_sign: | `wfo` and `hfds` fluxes way too small and weird spatial pattern |
| CanESM5 | :heavy_check_mark: | :heavy_check_mark: |  |
| CanESM5-CanOE | :white_check_mark: | :heavy_check_mark: | `wfo` has been downloaded |
| CESM2 | :x: | :heavy_check_mark: |  |
| CESM2-FV2 | :x: | :heavy_check_mark: |  |
| CESM2-WACCM-FV2 | :x: | :heavy_check_mark: |  |
| CESM2-WACCM | :x: | :heavy_check_mark: |  |
| CIESM | :x: | :heavy_check_mark: |  |
| CMCC-CM2-SR5 | :white_check_mark: | :white_check_mark: | new model |
| CNRM-CM6-1 | :heavy_check_mark: | :heavy_check_mark: |  |
| CNRM-CM6-1-HR | :white_check_mark: | :white_check_mark: | high resolution |
| CNRM-ESM2-1 | :heavy_check_mark: | :heavy_check_mark: |  |
| E3SM-1-0* | :no_entry_sign: | :no_entry_sign: | ocean volume problem |
| E3SM-1-1* | :no_entry_sign: | :no_entry_sign: | ocean volume problem |
| EC-Earth3 | :heavy_check_mark: | :heavy_check_mark: |  |
| EC-Earth3-Veg | :heavy_check_mark: | :heavy_check_mark: |  |
| EC-Earth3-Veg-LR | :white_check_mark: | :white_check_mark: | new model |
| FGOALS-f3-L | :heavy_check_mark: | :no_entry_sign: | Something wrong with `hfds` data |
| FGOALS-g3 | :x: | :x: | `thetao`, `historical` doesn't exist for `r1i1p1f1`, missing for other runs |
| GFDL-CM4 | :x: | :white_check_mark: | high resolution |
| GFDL-ESM4 | :x: | :heavy_check_mark: |  |
| GISS-E2-1-G* | :no_entry_sign: | :heavy_check_mark: | `pr` dominates `wfo` |
| GISS-E2-1-G-CC* | :no_entry_sign: | :heavy_check_mark: | `pr` dominates `wfo` |
| GISS-E2-1-H | :x: | :no_entry_sign: | Something wrong with the `thetao` and/or `volcello` data. Can't figure out quite what. |
| HadGEM3-GC31-LL | :white_check_mark: | :heavy_check_mark: |  |
| INM-CM4-8 | :x: | :x: |  |
| INM-CM5-0 | :x: | :x: |  |
| IPSL-CM6A-LR | :heavy_check_mark: | :heavy_check_mark: |  |
| MCM-UA-1-0 | :x: | :heavy_check_mark: |  |
| MIROC-ES2L | :heavy_check_mark: | :x: |  |
| MIROC6 | :x: | :x: |  |
| MPI-ESM1-2-HAM* | :white_check_mark: | :heavy_check_mark: | first historical value doesn't match branch time control value, but the branch time seems correct |
| MPI-ESM1-2-HR* | :heavy_check_mark: | :heavy_check_mark: |  | 
| MPI-ESM1-2-LR* | :heavy_check_mark: | :heavy_check_mark: |  |
| MRI-ESM2-0 | :no_entry_sign: | :no_entry_sign: | ocean volume problem with gn and gr |
| NESM3 | :no_entry_sign: | :no_entry_sign: | no `areacello` or `volcello` data |
| NorCPM1 | :x: | :heavy_check_mark: |  |
| NorESM2-LM# | :heavy_check_mark: | :heavy_check_mark: |  | 
| NorESM2-MM# | :heavy_check_mark: | :heavy_check_mark: |  | 
| SAM0-UNICON | :no_entry_sign: | :heavy_check_mark: | bad `wfo` - zero values everywhere |
| UKESM1-0-LL | :heavy_check_mark: | :heavy_check_mark: |  | 
| Total :heavy_check_mark: | 15 | 28 |  |
| Total :white_check_mark: | 6 | 4 |  |

*Ocean mass budget doesn't close after de-drifting.  
#Virtual salt flux


## Ocean diagnostics from MOM5 / ACCESS-CM2

The ACCESS-CM2 output is at:  
`/g/data/p66/cm2704/archive/bi889` (piControl)  
`/g/data/p66/cm2704/archive/bj594` (historical)

e.g. `/g/data/p66/cm2704/archive/bj594/history/ocn/ocean_month.nc-20121231`

#### Surface heat fluxes (not including surface volume flux terms)
```
SFCH = temp_vdiffuse_sbc + sw_heat + frazil_3d + # 3D vars  
       temp_eta_smooth; # 2D vars
```

#### Surface heat fluxes from surface volume fluxes
```
SFCV = temp_rivermix + # 3D vars
       sfc_hflux_pme # 2D vars
```

#### Shortwave redistribution
```
SWR = sw_heat # 3D vars
```

#### Vertical mixing
```
VMIX = temp_vdiffuse_diff_cbt + temp_nonlocal_KPP # 3D vars
```

#### Miscellaneous mixing
```
SMIX = mixdownslope_temp + temp_sigma_diff # 3D vars
```

#### Neutral diffusion
```
RMIX = temp_vdiffuse_k33 + neutral_diffusion_temp # 3D vars
```

#### Total tendency
```
TEN = temp_tendency # 3D vars
```

#### Total surface forcing
```
SFC = SFCH + SFCV
```

#### Total internal surface forcing
```
SFCI = SFC - rho0*Cp*THETA*SVF
```
where `SVF` is the accumulated total surface volume flux above the
temperature `THETA` in m3s-1, `rho0` = 1035.0 kgm-3 and 
`Cp` = 3992.10322329649 J kg-1 degC-1

#### Total explicit mixing
```
MIX = VMIX+SMIX+RMIX
```

#### Numerical mixing (by residual)
```
NMIX = dHI/dt - SFCI - MIX
```
where `dHI/dt` is the internal heat content tendency (which will
have to be calculated from the monthly average heat content as
you've already done, although you could also try using TEN above).