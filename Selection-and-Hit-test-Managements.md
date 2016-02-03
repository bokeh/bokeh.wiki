Problem Statement
=================

User hover inspects or tap/click selects a point, which results in possibly many simultaneous hits against Bokeh renderers. Current behavior for the hover tool is to display a single hover tooltip with all information for all hit points. The is undesirable even with a small number of multiple hits, and completely useless when then are many tens or hundreds of hits. For tap/click selections, all the relevant glyphs are selected, without any opportunity for a user to fine-tune the selection. 

Desired Behaviors
=================

When multiple glyphs are hit during a point inspection or selection, there is a large number of potentially useful interactions that could happen:

* On a selection, pop up a table widget overlay and allow the user to refine the selection by selecting or deselecting rows

* On a selection, allow repeated clicking to "cycle" through a set of hit indices on repeated clicks (if the set remains constant between clicks)

* On a hover, only show one "top" hit, according to some criteria

* On a hover, show up to N hits as separate tooltips, appropriately dodged in visual space
 
* On a hover, show data for hits in a related table widget (possibly in a hover overlay, or as a fixed DOM element)

The variety of possibilities point towards a loosely coupled, policy based solution. 

Proposed Solution
=================

In the current architecture, inspections are handled directly by the tools involved. For instance, the hover tool requests an receives the results of the hit testing, and then directly creates and shows the hover tooltip. What seems to be needed is another level of indirection, and object that can receive and mediate the selection and inspection data from multiple tools, and then act accordingly to execute different configurable policies. 

As an example, the hover tool could report inspection hit test results, along with the associated glyph(s) to an inspection manager for the plot (or the document?). With this information, and some additional configuration, the inspection manager can implement (or delegate to) code that performs many of the policies described above, e.g. show 1 tooltip, show N tooltips, display a table overlay. It is probable that the inspection manager will need to be highly configurable, but that many standard tools handle this configuration automatically in sensible ways by defaut. 

There is already an existing but fairly simple selection manager, that can mediate things like appending discontinuous selections when the shift key is depressed. It can also probably be extended to handle the selection interactions described above. 

