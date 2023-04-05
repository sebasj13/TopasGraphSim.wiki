TopasGraphSim is layed out to visualize as much useful information about your simulations as possible. However, its use case is currently limited to line doses and spectral data only. Your scorer may only be binned in one dimension, otherwise the format is not supported. 
Therefore, I recommend specifying the output of your scorers as follows:

```sv:Sc/<MyScorer>/Report = 5 "Sum" "Standard_Deviation" "Histories" "Count_In_Bin" "Max"```   
```s:Sc/ScorerX/OutputType = "csv"```

The standard deviation and the histories are used to display error bars on your curves. Of couse, you may also choose to score the mean instead of the sum - the standard deviation calculation is adapated accordingly.

The header of histogram simulations, binned for example by energy, is read out to specify the binning.