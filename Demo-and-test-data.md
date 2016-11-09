Datasets and services for demoing and testing nextgis.com/NGW/NGM/NGQ capabilities.

* Geographic area 1: Krymsk
* Geographic area 2: Center of Moscow (citymap)
* [Download whole](https://github.com/nextgis/nextgisweb_demodata/archive/master.zip)

Vector layer 1
--------------

* description: Buildings 
* filename: buildings.geojson или buildings.zip
* format: GeoJSON или GeoJSON zipped (Note: nextgis.com currently can't upload zipped GeoJSON)
* source: OpenStreetMap
* instruction: Add vector layer, Add vector style

MapServer style
---------------

* description: TXT file with style description.
* filename: buildings-mapserver.style

Vector layer 2
--------------

* description: Road network 
* filename: highways.shp 
* format: ESRI Shape
* source: OpenStreetMap
* instruction: Add vector layer, Add vector style

QGIS style
----------------------

* description: QML file with style description.
* filename: highways.qml

Vector layer 3
--------------

* description: City boundary
* filename: krymsk.geojson
* format: GeoJSON
* source: OpenStreetMap
* instruction: Add vector layer

Satellite image
------------------

* description: DigitalGlobe 0.5 m resolution satellite image
* filename: panchrome.tif
* format: GeoTIFF
* instruction: create raster layer, create raster style, add to the map

External WMS service 1
----------------------

* description: address plan
* wms link: http://gis-lab.info/cgi-bin/wmskrymsk?
* instruction: create WMS connection, create WMS layer from this connection, select annotation and polyline as layers, select png, add WMS layer to the map

External WMS service 2
----------------------

* description: Public Cadaster Map of Russia
* wms link: http://maps.rosreestr.ru/arcgis/services/Cadastre/CadastreWMS/MapServer/WMSServer?
* instruction: create WMS connection, create WMS layer from this connection, select all layers as layers, select png, add WMS layer to the map

External database
-----------------
* description: Topographic nomenklature - sheets
* database link: gis-lab.info
* database name: gen
* credentials: guest/guest
* layer: topo500m-rus
* ID: gid, geom_field: geom
* instruction: create PostGIS connection, create PostGIS layer using this connection, create MapServer style, add style layer to the map

Upload project - web
--------------------

* description: QGIS project for Moscow (Citymap) ([result of upload](http://maxim.nextgis.com/resource/68/display))
* filename: qgis_upload_project.zip
* instruction: unpack, open project with QGIS, use NextGIS Connect to upload the whole project

NGRC package
------------

* description: QGIS Citymap project rendered by QTiles 
* filename: project.ngrc
* instruction: upload to NGM, Add local, Zoom to layer

Bugs
----

File: geometries\multi-incorrect
* Error message: Geometry type (Multipolygon) does not match column type (Polygon).
* Imports fine with NextGIS Connect (fix incorrect geometries option in ON)

File: geometries\mixed-geometries.geojson (Polygons and MultiPolygons)
* Error message:  Unsupported geometry type: 'Unknown (any)'. Probable reason: data contain mixed geometries.
* Imports fine with NextGIS Connect (fix incorrect geometries option in ON)


File: geometries\mixed-poly-point.geojson (Points and Polygon)
* Error message:  Unsupported geometry type: 'Unknown (any)'. Probable reason: data contain mixed geometries.

File: attributes\cp1251.zip (cp1251)
* Error message:  Unable to decode string value of feature #1 attribute #8.
