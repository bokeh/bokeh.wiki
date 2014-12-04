## Documents
Documents are annoying because we often run into cases where the document isn't serialized properly (some objects are left out).  The stored document approach of the bokeh server is also annoying because to truly show the plot to someone else, and to have them interact with it without impacting other viewers of the same plot, you need to clone the document.  Otherwise any modifications they make to the object graph will be broadcast to everyone else.

Documents are namespaces for plot objects - we need them so that we have a coherent set of objects that can interact with each other - this is because the server (or any python runtime which is going to execute bokeh code - like change events) needs to have everything loaded in memory in order to process change events

Documents are also where we hang access controls on the bokeh server.  You can grant access to read or write to a document.  It sounds good in theory to give someone read access to a document, however in practice if one only has read access, they cannot interact with any python callbacks, so the read only mode only works if you're not relying on any python callbacks

#### Applications
My preferred mode of writing applications in Bokeh is to use the object_page decorator.  What this decorator does, is execute a function in the context of a brand new document.  This is a way to create a 
web page that always serves up a new object graph each time someone browses to it.  IF we don't do this, every viewer will end up viewing the exact same object graph, and their state interactions will stomp on other viewers.

I think the while True loop approach should be deprecated as it's not publish/hostable

## curdoc
We need some sort of factory function for accessing the current document.  This is useful for 2 reasons

1.  That way we don't need to pass the document around to all plotting functions

2.  If an applet reacts to a change event, and wishes to create a new plot - this happens inside the bokeh server inside the update endpoint (bokeh/server/views/backbone.py)  Creating a plot needs access to the current document that the server is processing, and so the factory function makes that happen.

## Plot Context

The plot context is the top level object that stores the object graph.  We need this primarly for garbage collection reasons.  What does it mean to delete a plot?  Deleting a plot from Bokeh really means removing it from the plot context.  The reason we don't just delete the plot, is what do you do with all the object that the plot references.  You could remove them all, but then what if 2 plots are sharing a range or a data source.  I think we either need to use the plot context, or we need to implement reference counting + cycle detection

problems with this approach:  https://github.com/bokeh/bokeh/issues/1469

The other useful thing of the PC is it tracks the order with which top level objects are created - this is useful for things like the data portal, where we display a list of the users plots in the sidebar

## BokehJSONEncoder

1.  We often serialize types that json can't handle (datetimes, pandas, numpy)
2.  The bokeh json encoder also converts objects into references.  You could implement a pre-transformation step which converts a bokeh object graph into lists/dicts which are then passed into JSON.  I couldn't find an efficient way to do this without creating a copy of the object graph first, but others may have better luck.

## Bokeh References

Bokeh objects contain pointers to other objects - these are references in the form `{'type' : typename, 'id' : id}`.  We need these so that we can serialize objects to JSON and reconstruct them
from JSON and maintain object relationships (2 objects pointing to the same data source or range)

I don't think we can do anything about this - it's probably necessary.  It does get annoying though because it makes the python code hard (serialization and deserialization gets tricky), and the javascript APIs for accessing properties lazily constructs objects which makes the get/set methods a bit wierd and inconsistent (we don't currently know how to reconstruct objects inside an attr that is a dict)

## Bokeh Server

The bokeh server is necessary for a few reasons
-  If you want to make a plot, and retrieve it later
-  If you want to make a selection on a plot, and retrieve the selection from the Python side.
-  If you want to work side by side in an IPython console, and an open web browser pointing at a document
which displays plots as you create them - then you need the websocket connection pushing new plots to the document
-  If you want to write callbacks for events (Selections, widgets) in python.  In theory you could eliminate the server if you always worked in the notebook - in that context the IPython kernel is the proxy for the bokeh server.  The bokeh server is the python process that executes python code for a bokeh plot in all other cases

I was trying to think about whether we can remove this or not - I think the answer is no - but we can do things like have a function that the user can use to autostart on a random port (with the in memory backend)
