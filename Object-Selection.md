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

| Name        | ID | Type             | Category |              |                  |
|-------------|----|------------------|----------|--------------|------------------|
| plot        | 11 | Plot             | plot     | title="plot" |                  |
| left_axis   | 22 | LinearAxis       | guide    | dim=0        | tick_color="blue |
| pan_tool    | 33 | PanTool          | tool     | dims=["h"]   |                  |
| datasource1 | 44 | ColumnDataSource | source   | foo=[...]    | bar=[...]        |
| taxes       | 55 | Line             | glyph    | color="red"  | dash="2 2"       |
| income      | 66 | Line             | glyph    | color="blue" | alpha=0.5        |

Here, all the objects share a common set of attributes: `Name`, `ID`, `Type`, and `Category` but also have many more attributes specific to their type. This is similar to a "NoSQL" database. We would like a simple means to define selectors for querying this object structure, to get ahold of the objects we are interested in. 

Proposed Syntax
---------------
Let's say we would like to get ahold of a line renderer we have named "taxes". Here is how me might do that:
```
Bokeh.select({type: "Line", name: "taxes")
```
Alternatively, a syntax like this could be supported as well:
```
Bokeh.select().type("Line").name("taxes")
```