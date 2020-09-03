## Heat budget

Ryan thinks `hfds` should be constructed from:
| variable | spatial dimensions | long name, standard name (if available) |
| --       | --                 | --                                      |
| `sfc_hflux_from_runoff` | 2 | heat flux (relative to 0C) from liquid river runoff <br> temperature_flux_due_to_runoff_expressed_as_heat_flux_into_sea_water |
| `sfc_hflux_coupler` | 2 | surface heat flux coming through coupler |
| `sfc_hflux_pme` | 2 | heat flux (relative to 0C) from pme transfer of water across ocean surface (pme is P-E) |
| `frazil_3d` | 3 | ocn frazil heat flux over time step |

Ahbi and Chloe indicated that `hfds` was constructed from:
| variable | spatial dimensions | long name, standard name (if available) |
| --       | --                 | --                                      |
| `sfc_hflux_from_runoff` | 2 | heat flux (relative to 0C) from liquid river runoff <br> temperature_flux_due_to_runoff_expressed_as_heat_flux_into_sea_water |
| `sfc_hflux_coupler` | 2 | surface heat flux coming through coupler |
| `sfc_hflux_from_water_evap` | 2 | heat flux from evap transfer of water across ocean surface <br> temperature_flux_due_to_evaporation_expressed_as_heat_flux_into_sea_water |
| `sfc_hflux_from_water_prec` | 2 |  heat flux from precip transfer of water across ocean surface <br> temperature_flux_due_to_rainfall_expressed_as_heat_flux_into_sea_water |
| `frazil_2d` | 2 | ocn frazil heat flux over time step | 

All units are Watts/m^2.

## Mass budget

Ryan thinks `wfo` should be constructed from:
| variable | spatial dimensions | long name, standard name (if available) |
| --       | --                 | --                                      |
| `pme_river` | 2 | mass flux of precip-evap+river via sbc (liquid, frozen, evaporation) <br> water_flux_into_sea_water |
| `pme_mass` | 2 | precip-evap via sbc (liquid, frozen, evaporation) |
| `pme_net` | 2 | precip-evap into ocean (total w/ restore + normalize) |
| `wfimelt` | 2 | water into ocean due to ice melt (>0 enters ocean) <br> icemelt_flux |
| `wfiform` | 2 | water out of ocean due to ice form (>0 enters ocean) <br> iceform_flux |

All units are (kg/m^3)*(m/sec).