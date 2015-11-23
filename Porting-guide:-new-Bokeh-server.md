The [new server and document API](https://github.com/bokeh/bokeh/wiki/BEP-5:-New-Document-API-and-document-driven-server) doesn't change the `bokeh.charts`, `bokeh.plotting`, or `bokeh.models` APIs much if at all. But it does change the stuff "around" assembling your models: `bokeh.document`, `bokeh.io`, `bokeh.server` and the `bokeh-server` command.

This page has specific "recipes" for porting your application and how certain APIs have been replaced.

## The new, simpler way to write an app

If you write a script that adds stuff to `bokeh.io.curdoc()` and _nothing else_ (does not call `output_file`, `output_server`, `push`,`show`, or `cursession`), then you can run the script with `bokeh serve myscript.py` or `bokeh html myscript.py` to either host `curdoc()` in a live HTTP server or output it as standalone HTML.

If you set up any plain Python function callbacks on the document (using `document.on_change()`) they will be run when you use `bokeh serve`, though they will not work with `bokeh html` since there's no Python runtime involved in a standalone HTML file.

Some models also have a `callback` property; these properties are for client-side JavaScript callbacks (or transpiled-to-JavaScript callbacks), so these kind of callbacks do run in standalone HTML.

You can use both kinds of callbacks at once if you like.

Bottom line: for many simple Bokeh scripts
 * delete all `output_something`, `push`, `save`, and `show` calls
 * put `curdoc().add_root(myplot)` at the end in place of `push`/`show`/`save`, or use lowercase `figure` or `vplot` to auto-add to `curdoc()`
 * then run the script with `bokeh html` or `bokeh serve`

Here is an example: https://github.com/bokeh/bokeh/blob/master/examples/app/sliders_applet/sliders_app.py

## Porting an `output_server` script

If your script previously did `output_server`, there's a fundamental change to know about: when you output to the server, you aren't persistently publishing anything. You're pushing to a transient session. As a result, this kind of script isn't useful for a production application on the Internet, it's more something you would do for a transient local notebook perhaps.

The `bokeh-server` command no longer exists. If you run the command `bokeh serve` with no other arguments, it will create an application at the path `/` with all sessions empty by default.

Using `bokeh.io.output_server()` and `bokeh.io.push()` or `bokeh.io.show()`, you can push something into a session and optionally open it in a browser.

## Replacing `cursession` and `bokeh.session`

If your previous script continuously updated the server using the `bokeh.session` API, you would now do that as follows:
 * remove output_server()
 * use `bokeh.client.push_session(your_document_here)` to push your plot or layout to the server and obtain a `ClientSession` instance
 * the document `your_document_here` will now be kept in sync with the server (changes propagate both ways) until you call `close()` on the session or the server exits; where you used `store_objects` previously, now you can simply modify objects from your document
 * use `session.loop_until_closed()` to keep your script running until the session closes, if desired

Here's an example of how `Session` used to be used:

```python
from bokeh.session import Session

document = Document()
session = Session()
session.use_doc('mydocname')
session.load_document(document)

# do your stuff...

# call poll document in case you had event handler functions
session.poll_document(document)
```

and how it'd look like with the new server:


```python
from bokeh.client import push_session

# do your stuff...

document = Document()
# at the layout object you've created previously to the document.
# It can be a plot, VBox, HBox or whatever other object that holds your
# application layout
document.add(your_layout_object)
session = push_session(document)
session.show()

# tell the session to stay alive..
session.loop_until_closed()
```

Here is an example:
https://github.com/bokeh/bokeh/blob/master/examples/plotting/server/animated.py

## Porting an `output_file` script

If your previous script used `output_file` or `file_html`, it should still work as it did before, but note that you could probably delete the `output_file()` and `save()` or `show()` calls and use `bokeh html` and `bokeh html --show` instead if you like. Then your script should also work with the server.

You may need to add `curdoc.add_root(layout)` in place of `save(layout)`

## Porting an `output_notebook` script

If you used only `output_notebook` without `output_server`, not much has changed. If you used `output_notebook` together with `output_server`, then the changes described above for `output_server` will apply.

Here is an example: https://github.com/bokeh/bokeh/blob/master/examples/plotting/notebook/animated.ipynb

## Using `figure` vs. `Figure` and `vplot` vs. `VBox`

There are several lowercase functions such as `figure()` and `vplot()` that construct a `Figure` or `VBox` and then auto-add it to `curdoc()`. You don't want to add to both `curdoc()` and to a layout, so for example don't use lowercase `figure` to create your plot, and then also add it to a `VBox`. If you're adding to a `VBox` anyway, you should use uppercase `Figure`.

Bokeh should complain if you get this wrong and the fix is usually to switch to uppercase `Figure` or `VBox` or `HBox` instead of the lowercase functions that auto-add.

**NOTE:** If you used vplot and hplot from the `glyphs` interface you may find issues due to the existence of 2 Documents (one explicitly created from you and the `curdoc()` one that is being created by `vplot` and `hplot`. In this case you should either use `VBox` or `HBox` instead of the lowercase functions or use `bokeh.io.curdoc()' instead of your own Document.

## `PlotObject` renamed to `Model`

You most likely never typed `PlotObject` in a script, but if you did it has to be renamed to `Model`.

## Porting a Flask `bokeh-server` app

If you used `object_page` and created a custom model, including a `SimpleApp`, you could port it to `bokeh serve` something like how this example was ported: https://github.com/bokeh/bokeh/commit/0fc0974cf545ae69b6663450dd234f9abb776e65

(Though that example could have been ported less "thoroughly" if desired; the custom subclass isn't necessary anymore, but it's still permitted.)

If your app is fundamentally a Flask app (using Flask directly to create custom http routes, not just Bokeh models with `object_page`): you would need to import Flask yourself and embed Bokeh in the Flask app. There are several ways to think about doing this, which may need some exploration (if you do the exploring, edit this page!).

 * use Flask with Tornado (http://stackoverflow.com/questions/13163990/why-use-tornado-and-flask-together ) and then run a `bokeh.server.Server` on the same Tornado `IOLoop`
 * make Flask routes which call the standalone-HTML-generating APIs in `bokeh.embed` and then serve that HTML
 * run `bokeh serve myapp.py` alongside the Flask server, so you have two processes, and embed plots from the Bokeh server into the Flask pages using `bokeh.embed.autoload_server`