# Migration guides

* [3.0.0](#300)
* [2.4.0](#240)


## 3.0.0

* [Dependencies](#runtime-300)
* [Deprecations](#dep-300)
* [Additions](#add-300)
* [Removals](#remove-300)
* [Python changes](#py-300)
* [JavaScript changes](#js-300)
* [Protocol changes](#proto-300)
* [Other changes](#other-300)


### Dependencies <a name="runtime-300"></a>

Bokeh now requires ``pandas``.

Bokeh now requires the package ``xyzservices`` for managing tile
source metadata.

### Deprecations <a name="dep-300"></a>

* ``tile_providers.get_providers`` and ``tile_providers.Vendors`` are deprecated.
Pass tile specifications (e.g. as string name) directly to ``add_tile`` instead.

### Additions <a name="add-300"></a>

* ``Switch`` widget

    Provides a replacement for a checkbox input.

* ``varying_alpha_palette``

    Generates a palette that is a single color with linearly varying alpha.

### Removals <a name="remove-300"></a>

* ``plot_width`` and ``plot_height``

    These properties have been removed. Use standard ``width`` and ``height`` for
all layout-able models.

* ``AuthMixin``

    Class ``AuthMixin`` is replaced by ``AuthRequestHandler``, a sub-class of
``RequestHandler``.

* ``legend`` parameter

    The ``legend`` keyword argument to glyph methods has been removed. Use more
specific ``legend_label``, ``legend_group``, and ``legend_field`` instead.

* ``Oval``

    The ``Oval``glyph is removed. Use ``Ellipse`` instead.

* ``GridSpec``

    This model has been removed with no replacement.

* ``names`` properties

    Previously, some models could be configured with both a ``names`` property and a
``renderers`` property. In all cases, ``names`` has been removed. Use the
``renderers`` property to specify renderers.

* ``WidgetBox``

    The ``WidgetBox`` model and associated convenience function ``widgetbox`` have
been removed. Use row, column, and grid layouts instead.

* Markers

    Individual scatter markers, e.g ``Square``, ``DiamondX`` have been removed,
along with their related glyph methods. Use ``Scatter`` and ``figure.scatter``
instead.

* ``bokeh.util.session_id``

    This module has been removed. Use ``bokeh.util.token`` instead.

* ``WebSource``

    This model has been removed, use ``WebDataSource`` instead.

* ``from_networkx``

    The ``from_networkx`` function is now only available to import from
``bokeh.plotting``.

* Distance Specs

    ``ScreenDistanceSpec`` and ``DataDistanceSpec`` are removed. Use ``SizeSpec``
instead.

* ``EditTool.custom_icon`` 

    Use ``Tool.icon`` property instead.

* ``render_mode``

   ``render_mode`` was removed from all annotations. Annotations were cleanly
separated between those which render to canvas and those that use HTML and CSS.
The default is canvas rendering. Use the new ``HTMLTitle``, ``HTMLLabel`` and
``HTMLLabelSet`` models whenever previously ``css`` render mode was used. Note
that ``Span`` and ``BoxAnnotation`` do not have an HTML equivalent anymore.

* ``FuncTickFormatter``

    ``FuncTickFormatter`` has been renamed to ``CustomJSTickFormatter``.

* ``HasProps.__subtype__``

    Explicit sub-typing support was removed both from models and the protocol.
If you want to extend existing models without the need for providing an
implementation, then use data models (e.g. extend from ``DataModel``).

* ``CDSView.source``

    ``CDSView`` now implicitly uses the source provided by a glyph renderer it
as assigned to. Previously providing a data source in both a glyph renderer
and a source view was redundant.

* ``CDSView.filters``

    ``filters`` property was deprecated and replaced with ``filter`` property. The
original behavior of ``filters`` can be replicated with setting ``filter`` to
``IntersectionFilter(operands=filters)``, or preferably using ``&`` operator
like ``cds_view.filter &= other_filter``.

* ``RadioGroup / CheckboxGroup on_click``

    ``RadioGroup`` and ``CheckboxGroup`` no longer supports ``on_click`` event handlers.
Use ``on_change('active', cb)`` instead.

* ``ToolbarProxy``

    ``ToolbarProxy`` was removed. To replicate the original behavior, use ``ToolProxy``
in ``Toolbar`` model.

* ``ToolbarBase``

    ``ToolbarBase`` abstract base class was merged into ``Toolbar`` model.

* ``ToolButton``

    ``ToolButton`` abstract base class was merged into ``Tool`` model.

* ``MyProperty(..., serialized=False)``

    ``serialized`` argument was removed and ``serialized=False`` case was replaced
width ``NotSerialized(MyProperty(...))``.

* ``MyProperty(..., readonly=True)``

    ``readonly`` argument was removed and ``readonly=True`` case was replaced
width ``Readonly(MyProperty(...))``.

### Python changes <a name="py-300"></a>

* ``gridplot()`` return value

    Previously ``gridplot()`` returned a combination of ``Row`` and ``Column`` layouts,
depending on the supplied arguments. Additionally, setting ``merge_tools`` now tells
grid plots to actually merge tools instead of hidding the toolbar. To hide a toolbar,
use ``toolbar_location=None``.

* ``Tooltip`` class hierarchy

    ``Tooltip`` model was previously exposed to the user, but it wasn't useful on its own.
This changed and now ``Tooltip`` can be used in various places in bokeh. This required
changing its type from ``Annotation`` (annotations are canvas specific models) to new
``UIElement``, which is a base class for all user interface related models.

* ``ColorBar`` new attributes

    ``ColorBar`` new attributes ``display_low`` and ``display_high`` can be used to
limit the range of colors displayed in a color bar without affecting the
underlying color mapping.

* ``RGB.to_hex()`` includes ``alpha``

    Previously ``RGB.to_hex()`` ignored the alpha value in the string it returned.
Now it is included in the string if it is less than the default value of 1.0.

### JavaScript changes <a name="js-300"></a>

* ``figure.xaxis``, etc.

    ``xaxis``, ``yaxis``, ``axis``, ``xgrid``, ``ygrid`` and ``grid`` attributes of
``figure`` now return a model proxy object, which mimics the behavior of bokeh's
plotting API. Arrays of axes/grids can be obtained using new ``xaxes``, ``yaxes``,
``axes``, ``xgrids``, ``ygrids`` and ``grids`` attributes.

* Property changes push to server

    Previously all changes were pushed to server, even if no actual changes were made.
Now only effective changes are pushed, which now matches the internal behavior of
BokehJS.

* Deserialization code was split-off from ``Document``

    Now the purpose of ``Document`` is to manage models and deal with high-level
serialization concerns. Low-level handling was split-off into ``Deserializer``
class.

* ``HasProps.constructor``

    The ``constructor`` of ``HasProps`` has now two clearly defined code paths,
one for deferred and the other immediate initialization. The former is triggered
with ``new HasProps({id})`` syntax (it doesn't allow providing initial values)
and the later with ``new HasProps(attrs)``, where ``attrs`` can not have an
``id`` field. As a side effect, duplicating model's identity is not permitted
by default anymore, though one can still use deferred initializtion for this.

* ``init_ModelName`` was removed

    This static initializer was added automatically by bokehjs' build system and
extensions' compiler. This isn't needed anymore as TypeScript supports ES2022
static initialization blocks (``static {}``).

* ``embed_items()`` and related functions

    Embedding functions now return an instance of ``ViewManager``, instead of a
list of constructed views. For backwards compatibility, ``ViewManager``
supports iterator protocol.

### Protocol changes <a name="proto-300"></a>

TODO: a lot of changes

* ``references`` attribute was removed and object definitions are now stored in-line
* ``nan`` and ``+/-inf`` can be serialized
* Dataclasses can be serialized
* Dictionaries with arbitrary keys can be serialized (uses ``Map`` in JS)
* Dictionaries and structures are ordered
* Binary serialization is now available everywhere (not just for ndarrays)
* Binary serialization is now bi-directional
* ``array.array`` and be serialized as JS typed arrays
* Added support for generic ndarrays (``dtype=object``)
* Streaming and patching is allowed in any model and property
* ``ColumnsStreamed``, ``ColumnsPatched`` and ``ColumnDataChanged`` are now first-class events
* Support for document event hints was removed
* ``old`` attribute was removed from ``ModelChanged``
* ``HasProps`` is now responsible for model registry (use ``Local`` to prevent registration)
* ``Model.to_json()`` and ``Model.to_json_string()`` were removed (use ``Serializer`` instead)

#### Serialization of numbers

Outside of ndarrays, nan, +inf and -inf are now systematically serialized as
``{"type": "number", "value": "nan"}``, ``{"type": "number", "value": "+inf"}``
and ``{"type": "number", "value": "-inf"}`` respectively.

### Other changes <a name="other-300"></a>

* ``Minimum.initial`` and ``Maximum.initial``

 ``initial`` properties can now have intrinsic default values (infinity and minus infinity respectively) instead
of ``None`` / ``null``.

* ``Tool.computed_overlays``

    ``Tool.computed_overlays`` was moved to ``ToolView.overlays``, to allow tool views
to provide additional overlays.

* ``copy_to_clipboard`` icon was renamed to ``copy``

* ``Theme`` support for color bars has had the key changed from ``ColorBar`` to
  ``BaseColorBar`` so that it also supports ``ContourColorBar``.

## 2.4.0

* [Dependencies](#runtime-243)
* [Deprecations](#dep-243)
* [Removals](#remove-243)
* [Python changes](#py-243)

### Dependencies <a name="runtime-243"></a>

Bokeh now requires Python 3.7 or higher.

Bokeh no longer requires the package ``python-dateutil``.

Bokeh can optionally use the package ``xyzservices`` for managing tile
source metadata.

### Deprecations <a name="dep-243"></a>

* ``ScreenDistanceSpec`` and ``DataDistanceSpec`` are deprecated, and now return
a ``SizeSpec``. Custom extensions using these should use ``SizeSpec`` instead.

* ``PropertyUnitsSpec`` is deprecated. Use ``UnitsSpec`` instead (this is unlikely
to impact any typical usage).

* ``Document.delete_modules`` was deprecated and will be removed in the future.
Use ``Document.models.destroy`` instead.

* Raw string paths in ``Image`` property

    Use ``pathlib.Path`` instead.

* ``gridplot(plot_width, plot_height)`` were deprecated

    Use ``width`` or ``height`` respectively instead.

* ``static init_ModelName(): void {}`` was deprecated

    Use new TypeScript 4.4 static blocks ``static {}`` instead. Support for static
``init_`` methods will be removed in bokeh 3.0. This change only affects model
providing extensions.

### Removals <a name="remove-243"></a>

* Wikimedia Tile Provider

    Wikimedia has restricted their tile service to only function with Wikimedia
domains, and no longer be publicly usable. Accordingly, the WIKIMEDIA tile
provider has been removed. Use any of the other tile providers instead.

### Python changes <a name="other-243"></a>

* ``curstate().file`` is now a dataclass

  Previously it was a `dict`-based ad-hoc data structure. Replace key indexing
with attribute access.

* Units Properties

    Units properties must now be configured with an ``units_enum`` that is an
``enumeration`` instead of a ``units_type`` that is an ``Enum`` property:

    ```python
    units_enum=SpatialUnits # use this
    units_type=Enum(SpatialUnits) # NOT this
    ```

    This is only of potential interest to custom extensions.

* ``bokeh.core.query`` functions no longer accept callables and/or context in
queries. This feature added unnecessary complication and was not used inside
the Bokeh codebase (or ever demonstrated in docs or examples).