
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


# Concepts/Support Information

## Data Dimensionality
A dataset contains potentially many variables (columns, labeled, or unlabeled data). Bokeh should provide efficient methods for separating a global dataset into smaller datasets, which are then visualized in a way that separates each subset. You might use a variable to separate the data using color, shape, orientation, frame (faceting), etc. With charts, you should identify which variable should be used for which visual aspect of the plot, or group of plots.

## Variable Operations
* **Cross** (*) - a product of two separate variables. Like an outer join.
* **Nest** (/) - produces a decomposition of one categorical variable, into only the valid categories for another variable. You must know the domain metadata (valid categories) to perform nest operations. Can view this as the second variable conditioned on the first. (ex. nesting of sex={Male, Female}, Pregnant={True, False} would not produce (Male, True) in the result). Like a left or inner join.
* **Blend** (+) - combines two variables under a single variable. The operation is like an append.

![Grammar of Graphics cross vs nest](http://i.imgur.com/a3IkV9Z.png)


