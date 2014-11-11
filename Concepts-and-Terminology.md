Interfaces
==========

`bokeh.objects`
---------------

The foundational plot object is `Plot`, and is found in `bokeh.objects.Plot`. There are also several subclasses of `Plot`, including:

* `GridPlot`
* `GMapPlot`
* `GeoJSPlot`

In the lowest-level "objects" interface, all the elements of a plot must be created and assembled by hand. 

`bokeh.plotting`
----------------

The `bokeh.plotting` interface provides a higher level interface, that does much of the assembly automatically. This interface is centered around the notion of glyphs, and columns of data that attach to glyphs. All data must be pre-computed or transformed by the user; no automatic aggregations or transformations are done. 

In this interface, plots are represented by `Figure` objects. The `bokeh.plotting.Figure` object is a subclass of `Plot`, but has many additional methods that help construct Bokeh plots. For instance:
```
    fig = figure(...)
    fig.circle(...)
    fig.line(...)
    fig.save()
    fig.show()
```

`bokeh.charts`
--------------

The `bokeh.charts` interface is intended to provide and even higher-level interface that exposes schematic statistical charts. Some data operations, e.g. binning, grouping, aggregation, may be performed by the `Chart` objects themselves. 

In this interface, plots are represented by `Chart` objects. There are several subtypes of charts: `TimeSeries`, `Histogram`, `Boxplot`, etc. These `Chart` objects are **not** subclasses of `Plot`, but they expose a `.plot` property that provides access to the bare `Plot` object. 