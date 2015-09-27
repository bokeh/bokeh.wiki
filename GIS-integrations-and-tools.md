## GIS Integration and Functionality

GIS and mapping is a hugely important aspect of visualization.  There already exist a number of very capable open-source tools in this space, and Bokeh should integrate nicely with them.

* [Mapnik](http://mapnik.org/faq/) is a great library for offline generation of maps, with a Python interface.  This could be useful for server-side abstract rendering, and distributed approaches (even as a backend for Blaze)
* [Shapely](http://toblerity.org/shapely/manual.html) - Python wrapper around GEOS, the same geo & shape engine inside PostGIS.  Useful for shape manipulations.  Coupled with Mapnik, could be good backends for AR.
* [GeoJSON Python](https://pypi.python.org/pypi/geojson/)
* [PySAL](http://pysal.readthedocs.org/en/v1.7/) - Python Spatial Analysis library
* [GeoJS](https://github.com/OpenGeoscience/geojs) - Kitware open-source Geospatial Javascript Analysis lib; integrates with OSM and Tilemill, and can use D3Renderer
* [TurfJS](https://github.com/Turfjs/turf) - Turf is a JavaScript library for spatial analysis. It includes traditional spatial operations, helper functions for creating GeoJSON data, and data classification and statistics tools.
* [Folium](https://github.com/python-visualization/folium) - Folium is a Python library which makes creating Leaflet.js maps directly from Python a breeze. It already supports Pandas and Jupyter notebook well, so it shouldn't be hard to make it work with Bokeh

