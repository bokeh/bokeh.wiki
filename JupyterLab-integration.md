#### How Bokeh works in the classic notebook

Currently, the Bokeh plots are rendering the classic notebook via:

1. Calling ``bokeh.io.output_notebook`` at the beginning of the notebook loads
the BokehJS library into the dom using an "application/javascript" mime renderer
and the jupyter ``publish_display_data`` API. The JS message attaches BokehJS to
``window.Bokeh`` so that the client library is available for rendering plots
later. Executing ``output_notebook`` also sets some internal Bokeh state so
that the ``bokeh.io.show`` method returns a classic notebook-appropriate output.
    * kwargs to output_notebook (and/or environmental variables) determine
whether resources are loaded from CDN/from bokeh server/from local FS.
2. Calling ``bokeh.io.show`` on a Bokeh document uses the jupyter
``publish_display_data`` API to embed a div using the "text/html" mime renderer.
The div contains a script tag with JS that passes the document JSON through
BokehJS and inserts the rendered output.
    * Additionally there's some JS that spies on notebook cells to delete
  references to deleted documents.

#### Why doesn't Bokeh work in JupyterLab?

There's two issues:

1. In JupyterLab the "application/javascript" mime type is no-op'ed, the
javascript that is published by executing ``bokeh.io.output_notebook`` isn't
executed and there's an output warning "JavaScript output is disabled in
JupyterLab".

2. Additionally, JupyterLab ignores any script tags inside of "text/html" mime
messages. Bokeh was relying on a script inside of the ``bokeh.io.show``
published message to render and embed the Bokeh document.

#### The proposed solution

1. Write a Bokeh labextension that registers a custom MIMEtype (i.e.
"vnd.bokeh.load_bokehjs") with a higher priority than "application/javascript".
2. Update the blob that is published by ``bokeh.io.notebook`` so that
there's an "application/javascript" message AND a "vnd.bokeh.load_bokehjs"
message.
3. The "vnd.bokeh.load_bokehjs" mime message will load BokehJS from the
appropriate source and either attach it to window.Bokeh or store a reference
to it inside of the extension (probably the former for backwards compatibility
of user's CustomJS callbacks).
4. Update the ``bokeh.io.show`` published payload to include a custom bokeh
mime message in order to renderer and embed the Bokeh document. (This could
potentially be a second mimetype that is installed by the bokeh labextension or
additional logic inside of the first mimetype.)

#### Why this works
The bundle passed to ``publish_display_data`` can have multiple
mimetypes/messages, but only the mimetype with the highest priority will be
used. In JupyterLab, the custom Bokeh mime message will be executed. In the
classic notebook, there won't be exist a mime renderer for the custom Bokeh
mimetype, so it'll be ignored and the "application/javascript" mime message
should be rendered.

Upsides:
* No change for jupyter version 4.3+ classic notebook users

Drawbacks:
* Users have to install an extension the first time they want to use Bokeh in
JupyterLab
* No support for jupyter notebooks verions <4.3 as they don't support
mime bundles in this way (sp?). We'll have to add a version check in Bokeh,
but this shouldn't

Things we need to keep in mind:
* The Bokeh labextension needs to be Bokeh version agnostic
* Need to add helpful user warn in ``bokeh.io.output_notebook`` to inform
JupyterLab users to install the custom labextension

#### After that
The above should work for standalone static documents. There'll have to be
some follow-on work to support server documents (related to opening and
maintaining websocket connections and etc.)

Here's a link to the parent GitHub issue: https://github.com/bokeh/bokeh/issues/6700