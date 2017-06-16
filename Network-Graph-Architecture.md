### Organization

Proposed is a ``GraphRenderer`` class which, similarly to ``TileRenderer`` would be a graph-specific renderer that
reconciles a graph-specific GraphDataSource (containing two sub-CDS) and some Glyphs in order to render the network. The below is a potential class structure of a GraphRenderer:

GraphRenderer (Renderer)
  - GraphDataSource
    - NodeSource (ColumnDataSource):
      * index (explicit index for graph nodes): []
      * user-defined columnar meta-data for marker drawing, hovering, etc: []
    - EdgeSource (ColumnDataSource):
      * start (index of source node): []
      * end (index of end node): []
      * user-defined columnar meta-data for line drawing, hovering, etc: []
  - LayoutProvider (Model):
    * Base class to generate graph layouts
    * BokehJS model must implement `get_node_locations` and `get_edge_locations` methods (or similar standard interface to layout the graphs/edges in cartesian space)
  - Marker (Glyph):
    * attrs will be matched against NodeSource data
  - MulitLine (Glyph):
    * attrs will be matched against EdgeSource data

The initial LayoutProvider would be a ``StaticLayoutProvider``, would would have node_x and node_y attributes that hold the static network coordinates. These coordinates could be calculated by a ``from_networkx`` class method.

StaticLayoutProvider (LayoutProvider):
  * node_x (x coordinates of nodes) : []
  * node_y (y coordinates of nodes) : []
  * `get_node_locations` and `get_edge_locations` just returns static lists
  * potentially implement ``from_networkx`` classmethod

One benefit of having the coordinates stored on this model is that it'd be possible to modify the layout without changing the network structure, in order to render only part of the network or relayout the coordinates.

GraphDataSource:

Composed of two sub-ColumnDataSources with some default columns (but initially empty).

GraphDataSource
  - node_source = ColumnDataSource(data=dict(index=[]))
  - edge_source = ColumnDataSource(data=dict(start=[], end=[]))

Potential add_renderer implementation:

I'm not 100% convinced about this function signature:

    def Plot.add_graph(self, GraphDataSource, LayoutProvider):    
      renderer = GraphRenderer(source = GraphDataSource,
                               layout_provider = LayoutProvider, # could make default
                               nodes = Marker(x='node_start', y='node_end') # default x/y
                               edges = MultiLine(xs='edge_start', ys='edge_end')) # default xs/ys
      self.renderers.append(renderer)
      return renderer

### Usage:

    graph_source = GraphDataSource.from_networkx(G) # fills graph/edge index/start/end columns with graph data
    graph_renderer = plot.add_graph(graph_source)
    graph_renderer.source.nodes.data["fill_color_a"] = ['red', 'green', 'blue']
    graph_renderer.nodes.fill_color = "fill_color_a"
    graph_renderer.edges.line_width = 5

Alternatively, a user could swap the entire ``node`` or ``edge`` glyph with another, but would have to make sure that the coordinate properties align with the data source. i.e.:

    marker = Marker(fill_color="red", size=10, x="edge_start", y="edge_end")
    graph_renderer.nodes = marker