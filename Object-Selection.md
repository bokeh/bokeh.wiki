A common need with a hierarchal object graphs such as those generate by Bokeh plots is to be able to quickly located objets of interest (which may correspond directly to visible elements in the scene) and examine or update their attributes. Consider the following notional diagram of a Bokeh plot:

<a href="http://imgur.com/qknjmul"><img src="http://i.imgur.com/qknjmul.png" title="Hosted by imgur.com" /></a>

Here you can see that the plot has many elements: 

* renderers (blue)
* data sources (purple)
* guides (orange)
* annotations (green)
* tools (red)
* overlays (yellow)

Many of these objects are not directly contained by the plot directly, but are contained by other objects that are contained by the plot. Moreover, these objects may have different attributes from each other:

| Object     | ID | Type             | Category |              |                  |
|------------|----|------------------|----------|--------------|------------------|
| plot       | 11 | Plot             | plot     | title="plot" |                  |
| left axis  | 22 | LinearAxis       | guide    | dim=0        | tick_color="blue |
| pan tool   | 33 | PanTool          | tool     | dims=["h"]   |                  |
| datasource | 44 | ColumnDataSource | source   | foo=[...]    | bar=[...]        |
| line 1     | 55 | Line             | glyph    | color="red"  | dash="2 2"       |
| line 2     | 66 | Line             | glyph    | color="blue" | alpha=0.5        |

