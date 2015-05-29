
**Things to consider**: dimensions, needs computation, splitting/reduction operations (facet, group, stack, overlay, aggregation, colormapping, marker_selection)

ALL CHARTS SUPPORT: [facet, overlay]

## Classification:

**Line, Step, TimeSeries**: index vs value, no computation, colormapping, marker_selection

**Scatter**: index vs index, no computation, colormapping, marker_selection

**Histogram**: index vs value, computation (binning), color and marker just selected

**Area**: index vs value, no computation, colormapping, stack

**Heatmap**: 2d-index vs value, computation, colormapping

**Horizon**: index vs value, computation, colormapping

**Boxplot, Violin**: index vs value, computation, grouping, colormapping

**Bar, Donut**: index vs value, computation, grouping, stacking, colormapping

**Dot**: index vs value, computation, grouping, stacking, colormapping, marker_selection


## API

Overlay:

```Overlay(Bar(df,...), Bar(df,...))```

Examples:

Bar(df, cat, values, grouped=True, stacked=False, agg='sum')

df  | year | sales | dept | region | revenue

Bar(df, year, (sales, revenue))

Stuff