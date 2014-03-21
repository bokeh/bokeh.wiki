A common need with a hierarchal object graphs such as those generate by Bokeh plots is to be able to quickly located objets of interest (which may correspond directly to visible elements in the scene) and examine or update their properties. Consider the following notional diagram of a Bokeh plot:

<a href="http://imgur.com/qknjmul"><img src="http://i.imgur.com/qknjmul.png" title="Hosted by imgur.com" /></a>

Here you can see that the plot has many elements: 

* renderers (blue)
* data sources (purple)
* guides (orange)
* annotations (green)
* tools (red)
* overlays (yellow)
