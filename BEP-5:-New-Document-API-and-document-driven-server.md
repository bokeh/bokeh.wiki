|BEP 5| New Document API and document-driven server|
|------|---------------------------|
|Authors| Havoc Pennington and Bryan Van de Ven  |
|Status| Implemented (alpha) |
|Implementation| https://github.com/bokeh/bokeh/pull/2794 |
|Discussion| https://github.com/bokeh/bokeh/pull/2794 for small topics or email https://groups.google.com/a/continuum.io/forum/#!forum/bokeh for big picture|

## Motivation

This BEP accomplishes several things at once.

 * Simplify the Bokeh server so that it only renders a set of Bokeh models. The generic web framework (Flask) has been removed, and the server no longer has multiuser concerns - it's only the Bokeh renderer.
 * Developing a Bokeh server app should use only the Bokeh API, rather than requiring knowledge of "web technology" (JavaScript, http, Flask, etc.). Dropping down to web tech is still possible for those who wish to do so.
 * Bokeh server should have reasonable scalability and production-readiness.
 * The Document API was complicated by the old bokeh-server architecture, so it has been simplified.
 * A new `bokeh` command allows scripts to be "output agnostic"; if a script just fills in curdoc() and does not call `output_server`, `output_file`, `save`, or `push`, then it can be run with `bokeh serve` or `bokeh html` to get a server app or a standalone html file, respectively.
 * A new concept of *spellings* allows experimentation with new syntaxes and file formats for specifying Bokeh models and apps.

## Drawbacks

The new server is significantly incompatible with the old `bokeh-server` command, because server apps are no longer Flask apps, they are simply Bokeh scripts that build up `curdoc()`.

There are some minor API changes to `Document` and `PlotObject` that (as far as we know) should be easy to adapt to, because most of the changed API was only there to support the old `bokeh-server`.

## Tour of the new code

The PR is extremely large, which was unavoidable because `Document`, io.py, state.py, and the server are highly entangled. The best way to review the PR is probably to read the new files in their entirety.
Here's a discussion of some of the design points and changes.

... more text is coming here ...

