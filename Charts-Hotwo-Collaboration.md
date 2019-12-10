
| Chart Type    | Subtypes | Common Ways to Render | Description|
|:-------------:|:-------------:|:-------------:|:-----:|
|[Bar Plot](#bar-plot)|[Horizontal Bar Plot](#hbar) <br/> [Vertical Bar Plot](#vbar) </br> | hbar<br/>vbar| The Bars Element uses bars to show discrete, numerical comparisons across categories. One axis of the chart shows the specific categories being compared and the other axis represents a continuous value. Bars may also be grouped or stacked by supplying a second key dimension representing sub-categories. Therefore the Bars Element expects a tabular data format with one or two key dimensions (kdims) and one or more value dimensions (vdims). See the Tabular Datasets user guide for supported data formats, which include arrays, pandas dataframes and dictionaries of arrays.|
|[Scatter Plot](#scatter-plot)||circle| Displaying the effect of one variable on another. The relationship between two variables is their correlation. Relationships can have a positive or negative correlation. 
|[Line Plot](#line-plot)||
|[Timeseries](#timeseries-plot)||
|[Heatmap](#heatmap-plot)|||HeatMap visualises tabular data indexed by two key dimensions as a grid of colored values. This allows spotting correlations in multivariate data and provides a high-level overview of how the two variables are plotted.|

The data for a HeatMap may be supplied as 2D tabular data with one or more associated value dimensions. The first value dimension will be colormapped, but further value dimensions may be revealed using the hover tool.|
|[Histogram](#histogram-plot)|||Histograms partition the x axis into discrete (but not necessarily regular) bins, showing counts in each as a bar. A Histogram accepts the output of np.histogram as input, which consists of a tuple of the histogram values with a shape of N and bin edges with a shape of N+1. As a simple example we will generate a histogram of a normal distribution with 20 bins.|
|[Pie Chart](#pie-chart)||
|[Boxplot](#pie-chart)||


# <a name="bar-plot"></a> Bar Plot
fill description in 
## 1. <a name="hbar"></a> Horizontal Bar Plot
## 2. <a name="vbar"></a> Vertical Bar Plot

# <a name="scatter-plot"></a> Scatter Plot

# <a name="line-plot"></a> Line Plot


# <a name="timeseries-plot"></a> Timeseries
fill description in 
# <a name="heatmap-plot"></a> Heatmap
# <a name="histogram-plot"></a> Histogram

# <a name="pie-chart"></a> Pie Chart
