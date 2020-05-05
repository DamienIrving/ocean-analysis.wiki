Using the model diagnostics archived as part of CMIP6, we can broadly describe how different forcing mechanisms (i.e. GHGs and AAs) influence ocean water mass change. If we want to go further and describe the heat and freshwater pathways responsible for these changes (similar to the way Ryan and Chris have described climatological heat and salt pathways in their research), we need a number of tendency diagnostics that aren't routinely archived in CMIP6.


## April 2020 update

The ACCESS team have been [successful](https://accessdev.nci.org.au/trac/wiki/access/AocApr2020) in getting time/space on NCI to run DAMIP. We've asked them to archive the FAFMIP diagnostics, so we possibly won't need any of the ocean model runs proposed in December 2019, or if we do we could use the ACCESS-CM2 output as the forcing (which would be more consistent than using an ensemble mean), provided that ACCESS-CM2 isn't an outlier compared to the rest of the models.


## Notes from December 2019 workshop

We can obtain these tendency diagnostics by running ACCESS-OM2 with the FAFMIP diagnostic package enabled. There are essentially three options for running ACCESS-OM2:
1. Forced by bulk formula
2. Forced by flux formula
3. As part of a full coupled run (i.e. we could perform the DAMIP experiment using ACCESS-CM2 with the FAFMIP diagnostic package enabled)

Side note: Ryan Holmes has a diagnostic package that is slightly more accurate than the FAFMIP package, because it does temperature binning online as opposed to offline. (His work isolates the diabatic component of changes - the transport across temperature surfaces.) It also outputs additional diagnostics related to numerical mixing. It was felt that for the purposes of this analysis this extra accuracy and diagnostics isn't required.

Running the full coupled DAMIP experiment would be a significant undertaking. Instead, it was felt that in the first instance the best way forward would be to run ACCESS-OM2 forced by bulk formula, with the forcing fields (surface temperature, humidity, salinity, wind, etc) derived from the DAMIP ensemble (e.g. the ensemble mean fields from the AA and GHG single forcing experiments). With these fields in hand, Ryan indicated that it would take him a day or so to setup the model simulation. 

The next steps after running ACCESS-OM2 forced by bulk formula would depend on the success of those simulations. If they go well, we might consider re-running the model forced by flux formula to look at additional process based information. If they don't go well (e.g. because of biases in the location of the CMIP surface winds), we could revisit the idea of running the DAMIP experiments with ACCESS-CM2.