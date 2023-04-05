Whichever data type you load, the x-axis is always automatically determined from your simulation header data. However, it might be of interest to you to scale and shift your data to your personal needs - to determine scale factors from simulations to measurements, for example.

#### <u>Normalization</u>

You may want different types of normalization for your dose distributions. You can enable/disable this and change the type under the <b>Graph settings</b> section of the Settings tab in the options menu. Currently, the following options are available:

* Normalization to the maximum
* Normalization to the center axis
* Normalization to the plateau (average of the center axis +- 3 data points)

#### <u>Dose scaling and shifting</u>

These options are available to you in the <b>Shift/rescale graph</b> section under the Analysis tab of the options menu. These factors are applied <b>after</b> the normalization. You can multiply the dose with a factor, offset the dose by a constant, and shift the x-axis by a constant. 
You may also choose to flip the data (sometimes this is necessary, since the bin labelling of TOPASMC simulations depends of the placement of your components).