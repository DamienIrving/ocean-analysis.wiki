## Outline

In terms of the CMIP6 analysis, we could consider:
* model fidelity compared to observed mean state 
* modeled trends (in historical and perhaps HighResMIP experiments) versus observed trends
* influence of different forcings (DAMIP, SSPs) 
* water mass variability

## Results

From the `wfo` binned by `tos` analysis it looks like the P-E amplification pattern in the models is wrong (compared to obs), which might explain why the freshwater inventory doesn't change as dramatically in the models.

## TODO

De-drifting:
* I should probably calculate the temperature timeseries (in temperature bins), salinity timeseries (in temperature bins) and the freshwater inventory (in temperature bins) myself (along with any other key metrics from the observations analysis) so that I can dedrift the final metrics. (The freshwater inventory uses the volume data to figure out (at constant volume) how much freshwater would need to be added to change the salinity by that amount.)