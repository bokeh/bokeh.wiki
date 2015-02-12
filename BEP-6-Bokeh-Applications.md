|BEP 6| Bokeh Applications|
|------|---------------------------|
|Authors| Hugo Shi|
|Status| WIP |
|Discussion| https://github.com/bokeh/bokeh/issues/1533 |
|Implementation| Mostly implemented by #1881 |

This is an attempt to unify creating bokeh applets inside, for example IPython, and deploying it to the bokeh server.

### Proposal

-  Give a bokeh application object, a function run, which listens on websockets for object updates, and applies callbacks to change events
-  Under server deployment, the user would not call run, just create a function which returns this object, and the event loop is run by the bokeh server.

### Interact Decorator

-  We can also implement an IPython interact decorator which generates a Bokeh Application.  The goal of this is to allow people to write interact widgets that can be used in the IPython notebook, as well as published and hosted.
