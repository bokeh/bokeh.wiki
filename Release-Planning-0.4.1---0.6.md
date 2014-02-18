_(From call on Feb 17, 2014)_

0.4.1
-----

 * hover tool
 * improved MPL
 * Scala interface
 * categorical axis
 * In blog/announcement: Demo of realtime downsampling (line & image plot)
 * Blog Post
   * Promote bokehplots.com
   * Animated GIFs of downsampling


0.5  (End of march)
-------------------

 * In Roadmap, make sure to offer high-level perspective on what this release enables
 * RemoteDataSource (Paddy's)
 * ServerDataSource 
   * cleanup (around line downsampling)
   * lots of cleanup around image data source (need 2D datasource)
   * Binary representation
 * Bokeh server
   * Abstract rendering
   * Data upload / array management-like things
   * Remove redis dependency by making simple in-mem only python server
     * also ship redis on windows?
   * scalability (nginx?)
 * Beautification
   * Better server HTML page
   * Better plot border & frame
 * Tool improvements:
   * hot corner for resize
   * combined pan & wheelzoom
 * Plugin system for JS, HTML, CSS
 * bokehplots.com
   * Admin page
   * more metrics & monitoring
 * Change "embed" to "permalink" or "share"
 * Need to get URL prefix working
 * Improved %bokeh magic

 * To investigate / discuss
   * Tool system refactor
   * Look at Compiled Paths for rendering speed improvements
   * Figure out how to do auto-ranging right
   * Touch events?
   * Sample "full web apps" that show integration with Bokeh: simple django one, simple flask one
     * Simple updating data example
     * Pandas REST server
     * JS data API example
   * "Scene Manager"
     * provides search & traversal resolution for components
     * object relationships e.g. .axis, .grid as well as type/class-based search e.g. text
     * parametric styling can use this facility
     * used by layout to resolve references in constraints

0.6
---

 * Better Layout facility
   * constraints-based
   * grid bag sizer-like interface as well
   * will support subplot() in MPL interface
 * data-driven layout constraints
