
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

### Overlay:

```Overlay(Bar(df,...), Bar(df,...))```

### Facet

```facet(Scatter(df, 'col a', 'col b'), 'col c')```

Examples:

```Bar(df, cat, values, grouped=True, agg='sum')```

```Bar(df, cat, values, grouped=False, stacked=True, agg='sum')```

```Bar(df, cat, values, grouped=True, stacked=True, agg='sum')``` ??

```Bar(df, cat, values, grouped="A", stacked=False, agg='sum')```

```Bar(df, cat, values, stacked="B", agg='sum')```

```Bar(df, cat, values, grouped="A", stacked="B", agg='sum')```

```Bar(df, cat, values, grouped="A", stacked=["B","C"], agg='sum')```

df  | year | sales | dept | region | revenue

Bar(df, year, (sales, revenue))

Stuff