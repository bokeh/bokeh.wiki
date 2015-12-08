## May be important for 0.11 and why

* [x] Clean up locking and async for server session

  Why: it's kind of broken right now

  Issue: https://github.com/bokeh/bokeh/issues/3133

* [ ] dump all defaults from the python models and compare to the
  coffee models

  Why: proactively find all the mistakes in this area

  Issue: https://github.com/bokeh/bokeh/pull/3099

* [ ] disabling cross-origin on the websocket as we do now allows any
  phishing site to publish their own custom app to a Bokeh server
  session, and then redirect a user to it.

  Why: security problem

  Issue: https://github.com/bokeh/bokeh/issues/3102

* [X] We have both Document.add vs. Document.add_root, pick one,
  or at least deprecate one.

  Why: kind of pointless to have duplicate methods, trivial to
  remove one once we make a decision. .add() is
  backward-compatible-ish though the semantics have changed,
  .add_root() is a little clearer.

  Issue: https://github.com/bokeh/bokeh/issues/3103

* [ ] Review the protocol versioning system and how it will work if we
  change protocol.

  Why: we should do this before we release a version.

* [x] Include Bokeh version in Document.to_json per Peter suggestion

  Why: trivial to do and may help us in future

  Issue: https://github.com/bokeh/bokeh/issues/3104

* [X] revisit naming of SpellingHandler per Peter suggestion

  Why: annoying to do this later once people are using the APIs

  Issue: https://github.com/bokeh/bokeh/issues/3105

* [x] rename PlotObject to Model
  - is there a way to do a back compat alias here? we could
    make Model extend PlotObject or vice versa, but it could
    cause trouble anytime people do `isinstance` since some
    instances wouldn't be instances of both...

  Why: probably causes a lot of breakage pain; should cause all
  the pain at once

  Issue: https://github.com/bokeh/bokeh/issues/3106

* [x] remove the global set_websocket_url in embed.coffee

  Why: this prevents embedding from multiple servers at once,
  because it's a bogus global variable. It breaks the
  autoload-generated JS so we should fix it before freezing.

  Issue: https://github.com/bokeh/bokeh/issues/3107

* [x] Inside an on_change callback, curdoc() is likely to be wrong

  Why: you would have to do a thing like "saved_doc = curdoc()"
  then use saved_doc in your callback, or use mymodel.document
  perhaps. This kind of sucks, but then I'm not sure how to fix
  it. Minimum fix: server should spam about the problem if you
  call curdoc() outside of script spelling execution.

  Issue: https://github.com/bokeh/bokeh/issues/3108

* [ ] add a "keep alive" ping to the websocket with
  settings-configurable frequency

  Why: needed to host on Heroku and maybe other hosts as well.

  Issue: https://github.com/bokeh/bokeh/issues/3113

* [ ] CallbackManager.on_change takes an attribute name and then
  the callback also receives an attribute name - pointless?
  The callback will always get the same attribute name.

  Why: should break this API now or never

  Issue: https://github.com/bokeh/bokeh/issues/3114

* [ ] Write a simple load/save-from-Redis example?

  Why: fairly directly what the old server did, for people who
  were doing that

  Issue: https://github.com/bokeh/bokeh/issues/3116

* [ ] Test that we can add a non-component root to the Document.
  Be sure embed.coffee doesn't try to render these.

  Why: this could be useful for example when we have named data
  sources that don't have to manually attached to a renderer.

  Issue: https://github.com/bokeh/bokeh/issues/3117

* [x] Add a way to set the IP address the server listens on

  Why: often needed for real deployments

  Issue: https://github.com/bokeh/bokeh/issues/3129

* [ ] Chart(server=True)

  Why: regression / disabled functionality, easy to fix

  Issue: https://github.com/bokeh/bokeh/issues/3132

* [X] Implement Multiple-Dispatching to handle document changed events

  Why: current implementation is cumbersome and MD is most likely *the* right solution

  Issue: https://github.com/bokeh/bokeh/issues/3147

* [ ] fix `ColumnDataSource.push_notebook`

  Why: regression, breaks notebook examples that update a model via interactive widgets
  
  Issue: https://github.com/bokeh/bokeh/issues/3149

* [ ] fix use of Host header

  Why: security issue

  Issue: https://github.com/bokeh/bokeh/issues/3165

* [ ] autoload_server is broken

  Why: autoload_server doesn't work at all

  Issue: https://github.com/bokeh/bokeh/issues/3172

* [ ] pull_session wants websocket url 

  Why: it's hard to know where to get this url, allow providing app_path/server_url instead

  Issue: https://github.com/bokeh/bokeh/issues/3171

## May be important for 1.0 and why

* [ ] Figure out how to configure the server (is there a config file,
  etc.). There are some "config helpers" in Tornado, useful?
  http://www.tornadoweb.org/en/stable/options.html

  Why: need a way to configure the server including the basic
  http-type settings supported by Tornado.

* [ ] Figure out how to integrate Bokeh server into a larger web app
  per Sarah's suggestion

  Why: write a Flask or Django or whatever app that has Bokeh
  server as part of it.

* [ ] make custom models work for server, not only standalone html.
  (did this work pre-tornado? I'm not sure)

  Why: custom models shouldn't randomly break in server mode

* [x] add --show option to bokeh server also, not just html

  Why: trivial to do and useful

  Issue: https://github.com/bokeh/bokeh/pull/3118

* [ ] output_server needs to have an app_path parameter

  Why: otherwise you can only output to a server that hosts
  a single app at /

* [ ] implement bokeh serve --develop (add file watching and auto-reload)

  Why: this was one of the original purposes of server overhaul,
  and is a nice UX. Also it will shake out how to do change
  notification from a SpellingHandler, which is also useful
  for a Redis backend or something.

* [ ] fix up JS client reconnect logic
  - reconnect should have exponential backoff
  - on reconnect, document has to be PULL'd again in case it's stale
  - add snapshot ID to Document and use it to optimize PULL
    . each time document is modified, change the ID
    . send ID client already has with the PULL
    . if client already had latest doc, send special "you already
      have it" reply
    . this can be used when the JS client reconnects to avoid
      repull

  Why: otherwise if the websocket disconnects the app mysteriously
  stops working. (Right now reconnect is disabled.)

* [ ] adjust change notification to avoid computing "old" in most
  cases: don't pass it to Document in ModelChangedEvent, and
  allow PlotObject.on_change to take callbacks that don't want
  "old" and then avoid computing "old" if nobody wants it.

  Why: providing "old" is extremely inefficient when using
  mutable data structures, and in most cases people don't
  even want the old value.

* [ ] run test coverage analysis and add some more tests

  Why: May be some untested code that's pretty easy to cover.

* [ ] Focus the examples on "works with bokeh html and bokeh serve"
  setups

  Why: output_file, output_server, push_session setups should have
  an example or two, but for most of the examples the "point" of
  the example is the plot, not how it's output, so declutter by
  using the bokeh command. For the examples where the "point" is
  to show output_file, output_server, push_session, use simple
  plots and focus the example on the output code.

* [ ] audit for missing docs on API

  Why: all the APIs should have docs

* [ ] add `bokeh/__main__.py` per Almar suggestion

  Why: I should have asked Almar why, I don't know when this is
  used, though it's easy to implement.

* [ ] add programmatic equivalent of "bokeh serve" per Almar
  suggestion

  Why: people can embed "bokeh serve" in a script of their own
  design

* [ ] add 'log level' command line option and/or setting to bokeh
  command and server

  Why: important for production use

* [ ] add "app directory" spelling

  Why: this enables an app that's in multiple Python files,
  contains assets, etc.

* [ ] get data arrays out-of-band rather than putting them in the
  models

  Why: data arrays are too large to handle efficiently in the
  model graph. Model graph should have only a reference to data,
  which is then served incrementally via ajax, blaze, or other
  smart protocol.

* [ ] the bokeh command doesn't handle the 'failed' flag on spelling
  handlers that nicely, and the `error` and `error_failed`
  properties have poorly-defined semantics. Change to
  `error_message` and `traceback` properties perhaps? And be sure
  we format the error nicely.

  Why: we show errors now but in a pretty ugly way.

* [ ] Fix client-side _all_models to handle cycles without leaking,
  in the same way the server side has been fixed.

  Why: at present we probably have memory leaks on the client, and
  we can fix it by mechanically porting the Python _all_models
  tracking to coffeescript.

* [ ] drop Collections stuff in JS (we don't need a global registry of
  each model type's instances)

  Why: this is a code cleanup, but the API involved is somewhat
  public so we may not want to break it later

* [ ] get rid of HasProperties.resolve_ref on client side

  Why: this is already supposed to be dead code; if it's still
  used somewhere it's likely a latent bug.

* [ ] remove all the TODO comments that are left over if we decide
  they are done or aren't important enough to do

  Why: leftover TODO comments are a bad habit, do or do not there
  is no try.

* [ ] use /static/ not /bokehjs/static in the
  server. Alternatively/also, make this path name a setting.

  Why: might break someone to change this later, and it's ugly

* [ ] add "prefix" feature to server (prepend a prefix to all URLs)

  Why: old server had this, may be needed for some production
  setups

* [ ] remove Server.ws_url

  Why: it's broken (doesn't know the hostname) and only used by
  tests

* [ ] warn about on_change or periodic callbacks when generating
  standalone html

  Why: we shouldn't quietly generate broken HTML

* [ ] can we replace all 'callback' properties with on_change?
  Or rename callback to 'client_callback' ? Or otherwise think
  about the `callback` API and how we explain it?

  Why: it's sort of confusing to have this 'callback' property
  that's totally different from on_change. Also, if on_change
  isn't a working replacement, there's probably something people
  can't do without writing JS, and we don't want to force use of
  JS.

* [ ] CallbackManager isn't really generic, it only applies to one
  callback type, for example it isn't used for callbacks on
  Document

  Why: this API isn't clearly private, but it's pretty specific to
  PlotObject, so we might have an API to maintain that doesn't
  make a lot of sense as a public API.

  Issue: https://github.com/bokeh/bokeh/issues/3115

* [ ] Both python-side and JS-side have a _should_suppress_on_change
  method to avoid boomeranging change notifications over the
  websocket. This is implemented as an isinstance if/then chain,
  fix it to be implemented through virtual methods on event
  classes.

  Why: if/then chain is a gross code smell and it's easy to clean
  up.

* [ ] remove the "working" message, not used

  Why: easy, should clean up dead code

Post-1.0 (or when we hear that people care), and why not in 1.0
===

* once they are all working, the functions in embed.py need some
  API thinking to make them feel more consistent and be sure we
  don't leak implementation details if we don't have to

  Why not: It's hard to really fix this without pointlessly
  breaking backward compatibility.

* Test/debug/fix what happens if you open the same session in two
  tabs

  Why not: in production setups this probably shouldn't happen
  much, we can see if anyone reports issues or cares.

* never use the second parameter to .then() on es6 promises

  Why not: this is just a code cleanup, having `(err) -> throw
  err` is kind of pointless.

* We are pushing WAY too much data when arrays and dicts change,
  we need to be able to do a partial patch to a property value,
  rather than always pushing the entire property value.
  ALTERNATIVELY: declare "large" property values "don't do that
  then," add non-models-graph ways to sync data between client and
  server.

  Why not: let's try to get away with moving large values out of
  the model graph, instead. In particular data arrays shouldn't
  be in the model graph.

* add push_session / pull_session to the list of things that warn
  if you are inside a ScriptHandler

  Why not: probably won't be many people using push_session /
  pull_session anyhow

* add --output option to bokeh html to specify the output
  filename.

  Why not: people can currently use the automatic filename and
  rename it, so this is just a convenience.

* add --route or --path option to bokeh server to specify the URL
  path

  Why not: people can already rename their file to get the route
  they want, so this is just a convenience.

* SimpleApp model class still exists, still useful in any way?
  there's also layouts/simpleapp.coffee. Remove.

  Why not: just a code cleanup.

* add 'bokeh embed' or 'bokeh html --embed' to output the embed
  snippet?
  - 'bokeh html --embed-server' / 'bokeh html --embed-standalone'
     maybe?

  Why not: let's see if anyone asks for it

* catch "port in use" or "port forbidden" errors and don't show
  traceback, just log/exit

  Why not: it's a cosmetic issue but doesn't break anyone's
  production use

* move more server constants into settings (stats, cleanup
  intervals for example)

  Why not: wait and see if someone needs to configure each one.

* Work out how to deal with both sides changing an attribute at
  the same time; if client/server or two clients are "fighting"
  over the same attribute, what should happen?

  Why not: let's try "don't do that then" as the solution here,
  and see how often someone trips on this.

* Can we refactor has_properties.coffee into the needed model
  API for Document, vs. the property stuff, vs. Backbone?

  Why not: this would make the codebase considerably clearer,
  but we can imagine we understand it as-is, right?

* when a spelling suggests a URL route based on filename, it
  should remove/replace characters that are invalid in URLs

  Why not: there's a workaround "don't name your file that then"

* in the long run, we should probably refactor the client JS so
  that nonserializable attributes are not in model.attributes but
  are either in the view or in some other field of model, keeping
  attributes purely as the serialized/shared-with-server state

  Why not: this is a code cleanup that users don't care about.
  Might be needed in order to be truly model-view (allow multiple
  views) though.

* there's no way to turn off _state.autoadd, should there be?
  Or get rid of this flag?

  Why not: just don't use figure() if you don't want to autoadd,
  use Figure. (and VBox not vplot, etc.)