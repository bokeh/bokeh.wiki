|WD| Server Object State Fixes|
|------|---------------------------|
|Authors| Hugo Shi|
|Status| WIP |
|Discussion| https://github.com/bokeh/bokeh/issues/1532 |
|Implementation| Not implemented yet |

This Working Document will discuss several things
-  Tightening up the scope of the bokeh server API (removing accordion page)
-  Dealing with Bokeh garbage collection issues (https://github.com/bokeh/bokeh/issues/1469)

### Necessary Bokeh server API endpoints

#### User/Document API
-  create/delete a document
-  retrieve all documents for a user
-  retrieve a document (by docid) (returns json for the document, the index of the plot context, any associated api key, and the docid
-  We should use username-title convention for docids, that way the client can ask for docs by title, and we can convert that to docid

#### Data
-  get data (possibly with some transform, or incremental parameter (I have rows 0-50,give me anything new)
-  append data
-  put data

#### Backbone API
-  pull objects, passing in a docid, and a set of object ids, or no objectids (give me all objects)
-  push objects ( this includes messages about deleting objects )

#### Misc
-  query websocket url - Not sure if there's a better way to do this, but unfortunately in some deployments, you might not know the websocket url just by knowing the bokeh server URL (if your frontend proxy can't handle websockets)  @tswicegood do you have thoughts on better ways to handle this?

### Additional Bokeh Server Views

-  Document list - with a link to the document, and icons so that you can delete documents
-  /bokeh/<username>/<title> which renders the plot context for that document


### Consistent Object State

-  For #1469, we create a plot.  remove it, and then use the data source (which was removed when the plot was removed) in a subsequent plot.  This causes an error because the python client does not know that the object was removed, and so when it tries to use it the server does not have it
-  We would like to introduce a vector clock, this is a version number that we increment on all bokeh documents.  
-  The python client would also have a websocket subscription to listen for changes
-  Every change that is made updates the document's version number.
-  Clients will also keep a set (`_persisted`) which tracks which object ids exist on the server.
-  Deletions will remove objects from _persisted
-  The server throws an error if you try to update the document and your version is incorrect
-  There is an extra issue because we cannot manifest deletions properly - If an object is deleted, we can definitely delete it from the server, but we cannot delete it from python (if you have it bound to a variable, there's nothing we can do to stop you).
-  Whenever we push data to the server, not only do we push dirty objects, but we also push any objects we are using that aren't persisted to the server as well.