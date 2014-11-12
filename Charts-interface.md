Histogram
=========

generate a single histogram of a single series on one plot plot
```
data = # 1d iterable of any sort
Histogram(data)
```

generate multiple histograms of multiple series overlaid on one plot (a new color for each series):
```
data = # list of lists, dict/ordered dict of lists, data frame
Histogram(data)
```

generate multiple histograms of multiple series on multiple separate plots:
```
data = # list of lists, dict/ordered dict of lists, data frame
Histogram(data, facet=True)
```

**NOTE**: the "single series" is the special case. It should promote itself to the "multiple series" case automatically and transparently. 


TimeSeries
==========
For time series it is important to distinguish the index. There are two possibilities: one common index shared by all the series, or each series with a distinct index of its own. 

common index
------------
If all the series have the exact same "x" coordinates, here are some ideas:

generate a single time series of on one plot plot
```
index = # 1d iterable of any sort (of datetime values)
data = # 1d iterable of any sort
TimeSeries(index, data)
```

generate possibly multiple time series overlaid on one plot (a new color for each series):
```
index = # 1d iterable of any sort (of datetime values)
data = # list of lists, dict/ordered dict of lists
TimeSeries(index, data)

# OR 

data = # dataframe
TimeSeries(data)
```

generate multiple time series on multiple separate plots:
```
index = # 1d iterable of any sort (of datetime values)
data = # list of lists, dict/ordered dict of lists
TimeSeries(index, data, facet=True)

# OR 

data = # dataframe
TimeSeries(data, facet=True)
```

Distinct Indices
----------------
By definition this only has the "multiple series case"

generate multiple time series overlaid on one plot (a new color for each series):
```
data = # 1d iterable of (index, data) pairs
TimeSeries(data)

# OR 

data = # 1d iterable of dataframe
TimeSeries(data)
```

generate multiple time series on multiple separate plots:
```
data = # 1d iterable of (index, data) pairs
TimeSeries(data, facet=True)

# OR 

data = # 1d iterable of dataframes
TimeSeries(data, facet=True)
```

BoxPlot
=======

generate a box plot with summary boxes for each category:
```
data = # list of lists, dict/ordered dict of lists, data frame
BoxPlot(data)
```

**NOTE**: might also accept an `order` parameter to order the categorical axis