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

For those who wish to write a traditional web app using a framework such as Flask, it should be possible to embed the new server in another web app. However, now it would be equally easy to use Bokeh's embedded server with any framework, or at least any framework that can integrate with Tornado. It should also now be possible to run the Bokeh server in its own process, and embed plots from that process in your own app.

## Tour of the new code

The PR is extremely large, which was unavoidable because `Document`, io.py, state.py, and the server are highly entangled. The best way to review the PR is probably to read the new files in their entirety.
Here's a discussion of some of the design points and changes.

The regular GitHub diff view cannot display the large diff, but you can see a plain text diff here:
https://github.com/bokeh/bokeh/compare/master...tornado.patch

### Document

The new document.py: https://github.com/bokeh/bokeh/blob/tornado/bokeh/document.py

 * there's no longer a concept of "server document"
 * there's no longer a PlotContext; instead the Document has "roots" which are those objects you want in the Document even if no other object refers to them
 * `autostore` and `autoadd` are now part of State, rather than Document
 * Documents no longer have their own ID string
 * `Document.load` and `Document.merge` no longer exist; they were needed by old `bokeh-server` to manage partial updates. There are a number of new serialization methods that were simpler to implement, including `from_json`, `replace_with_json`, `create_json_patch_string` and `apply_json_patch_string`
 * A new `on_change` method lets you monitor change events for the entire document (all included models) at once
 * there's no longer a `prune()` method because the model graph is automatically tracked without manual pruning.

### PlotObject

The new plot_object.py: https://github.com/bokeh/bokeh/blob/tornado/bokeh/plot_object.py

After merging this BEP, we would like to rename `PlotObject` to `Model` to reflect that not all models are necessarily related to plots. (They could be a slider or a layout or something.)

 * Each object is attached to a single `Document`.
 * Serialization now always happens in the context of an entire `Document`, objects cannot be serialized standalone. As a result, the `load_json`, `dump`, `finalize` methods have been removed.
 * `on_change` now expects a plain function for callbacks, rather than objects plus a callback name.
 * `setup_events` should not be needed and has been removed.


... Still writing this page, stay tuned ...