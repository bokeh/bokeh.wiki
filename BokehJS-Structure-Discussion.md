## Standard Built Components

Propose splitting BokehJS into the following standard components:

* `bokeh-core.js`
* `bokeh-renderers.js`
* a type-based set of widget builds:
 - `bokeh-buttons.js`
 - `bokeh-inputs.js`
 - `bokeh-datatable.js`
 - etc.


### `bokeh-core.js`

This library would be as small as possible, and would be responsible for:
* maintaining an extensible registry of Bokeh models (whether "library-native" or "user-custom"). 
* keeps server loaded models synchronized with the server
* provide core classes: `HasProps`, `Document` and data source and layout models 

This library should not depend on or provide jQuery. *[Longer term: can we get rid of Backbone too?]*

### `bokeh-renderers.js`

This library would be responsible for providing `Plot` as well as anything that can go in `plot.renderers` (e.g. glyphs, annotations, guides, etc.)

This library should also not depend on or provide jQuery. 

### widget builds

Splitting up all of the standard Bokeh widgets into individual files could cause problems with too many network requests. Proposal is to split widgets up by type, e.g. `bokeh-buttons.js`, `bokeh-inputs.js` to provide a "compromise" level of granularity. 

These libraries may depend on jQuery.

## Custom Builds

We should provide individually split out `.js` and `.css` files for everything outside `bokeh-core.js`, as well as scripts or tools to make custom monolithic `bokeh-custom`.js builds (from both "library-native" and "user-custom" models). Additionally, the Bokeh server could be configured to automatically generate custom builds for apps. The tools could also be used by more sophisticated Bokeh users to generate custom minimally sized payloads. 

