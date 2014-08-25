This wiki page is for collecting ideas on how improve the existing plotting.py interface in significant ways.

The primary design goal is to provide a layer for composition of plots that is lower level than bokeh.charts, but higher level than the Object oriented layer.  The initial design was a very quick set of prototype developments modeled around the Matplotlib pylab/pyplot style of imperative plotting, with `figure()`, `hold()`,  and decoration functions like `xaxis()` and `title()`.  This has advantages in that it's very familiar to Matplotlib users.  Its downsides are numerous, however:

 * plot configuration is defined via a huge list of possible keywords, instead of being compositional, based on a small set of primitives
 * stateful functions like hold() and other MPL-style idioms can be problematic in IPython Notebook, where output cells might accidentally re-render all previous output, and may also execute out of order
 * utterly unsuitable for defining and composing dashboards and laying out widgets, which is a huge use case

In general, I think that providing three different ways to do any given thing is very error prone and confusing.  We should strive, as much as possible, to provide One Obvious Way To Do It.

One set of ideas we've discussed is using context managers and the `with` statement to define and encapsulate a logical block which comprises a plot or dashboard.  For example:

    with Plot(size=(800,600), div="plot1") as p:
        datasource(mydataframe)
        rect("x", "y", 0.05, 0.1)

    p.show()
    # Alternatively, any of the following:
    #  * p.save("demo.html")
    #  * open("demo.html", "w").write(p.html(resources="cdn"))
    #  * str = p.html_fragment(resource="inline")

Misc
----

Additionally, we should think about coming up with a better name for this, than just "plotting.py".  That was a goofy name I picked because I really couldn't think of anything else.

Comments (Bryan)
----------------
A few thoughts. Although not well advertised, this will currently work (no `hold()` needed):

    p = line(...)
    p.rect(...)
    p.circle(...)

Talked wit Karan and Christine today about making `figure` actually return a blank plot so that this would work:

    p = figure(...)
    p.line(...)
    p.rect(...)
    p.circle(...)

I guess the upshot is that this this should make enabling the Context Managers fairly trivial at this point. I'm definitely OK with getting rid of the statefulness, but we should try to do so sooner, rather than later. 

I think the `embed` api is fairly good at this point, and works across interface levels. I'm not so sure `p.html(...)` is better than just having one way, `file_html(p)` in all cases&mdash;object, plotting, or charts api.  

I have no thoughts on a better name.


Comments (Joseph)
----------------

I am surprised by the scoping rules for the with statement.  It makes sense after reading about the use cases and such, but I did not expect `p` to still be in scope after the with block.  After getting past that, the with syntax looks nice.  

Fluent-style:

    p = plot()
         .size(width=500, height=500)
         .datasource(mydataframe)
         .rect(x,y, 0.05, 0.1)
         .circle(a,b, 0.05)
         .x_axis(axis(text_height=.5))
         .show()

Of course, you could just drop the `p=` at that point.  All methods on a Plot object return a plot object.  The question is what would need to be parameters and what would be a method.  Should width/height be methods?  Should size just be set in plot to begin with?  You have the same question in the `with` interface.  

As I write this, I see that with and fluent are very similar.  The difference is the fluent-style provides a chaining mechanism without needing to use `with` (or its longer method names).

What about multi-part plots (both layered ala `hold` and side-by side, like the layout interface)?  Nested `withs`?  Serial `withs` where the last  one puts together all of the parts?

As for multi-layer plots, I just had `rect` and `circle` as methods on the plot.  What about `layer` that takes an instance instead:

    p.layer(rect(....))
     .layer(circle(....))

Then plot-types are not actually bound up the interface, but could be externally imported.  (Somebody who really likes their FunkyPlotA can import and use it.)  In fluent style you could further format those plot-types.

How does `with` jive with side-by-side plots?  In fluent you could do something like:

    p.sub(plot().rect(...), layout(...))
     .sub(plot().circle(...), layout(...))

**Alternate names** (in no particular order): builder/build, compose/composer, director