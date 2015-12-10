Server applications may need to support code that runs outside of a session. The example we know of right now is a streaming IO observer, that would listen for new data from some source, and update all sessions when new data arrives.

A possible approach would be that in an application directory, we could have a file `lifecycle.py` (`lifecycle_hooks.py`? `hooks.py`? `server_events.py`?)

It would contain functions with conventional names (all of them are optional):

```python
def on_application_load(application_context_object):
  pass
def on_application_unload(application_context_object):
  pass
def on_session_created(application_context_object, session_document):
  pass
def on_session_destroyed(application_context_object, session_document):
  pass
```

We would load and execute this file as a module one time, extract the callbacks by name, and then run them at appropriate times.

`application_context_object` would have methods for adding/removing callbacks, probably should include periodic, timeout, and immediate (IOLoop.add_callback/spawn_callback).

Implementation-wise, we could add methods to `bokeh.application.handlers.Handler` and `bokeh.application.Application` corresponding to each hook, and then the `Server` would invoke those hooks as needed.

We could either never call these outside of a server (`bokeh html` case), or we could make the `bokeh html` case look like we are creating one application and one session... adding callbacks to application_context_object in the `bokeh html` case would do nothing... 

An issue is that an application-wide callback might want to access session documents. This would require taking a lock on the session docs, so we would need to add some sort of API for that. Possibly `application_context_object.with_document_lock(doc, func)` or `application_context_object.acquire_lock(doc)` (returning a future)?

