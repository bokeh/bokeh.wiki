## Things to make Geo usable

- patches with hole (we can't support patch)
- plot projections (at which level do we coordinate this)
- mapped axes (so can display lat lon when plot is projected)
- color map
- fixed aspect ratio ranges (i think this will solve resize and wheel zoom isues)
- +/- zoom (with some kind of controllable rate - would feed back into tilerenderer)
- topojson (ok to deprioritize - but it's a pretty useful thing and I don't think that hard to support)

Less important:
- axes in eastings/northings
- Handle MultiPoint now or later


## Renderers

How I think things should be:
A data source understands its own data structure
A glyph knows how to render itself
A glyph renderer connects / coordinates a data source and a glyph. 


Right now Glyph "maps data" (by calling GlyphRenderer method) and every render method has "for i in indices" and it accesses implicitly columnar data.

I think GlyphRenderer should be handing Glyph an iterable of things to render
I think the DataSource should produce that iterable
I think there are lots of barriers to that.

In that simple above case you still wouldn't need a GeoRenderer.

The use case I can imagine for a GeoJSONRenderer is when you want to do something like:

`geojson_renderer = plot.add_geo_glyph(geojson_source, glyph, feature_types=['Point'])`

In this case, geo_renderer would actually parse out the geojson and create multiple data sources behind the hood to drive different glyphs. That way you have one data source and many glyphs without too much fuss.