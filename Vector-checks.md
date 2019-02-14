Vector checks
=============

QC tool does not take tolerance into account during spatial relationship operations such as overlaps, gaps, touches.
The aim is to make the deliveries portable across the tools without any hassle.


v1. Naming is in accord with specification
------------------------------------------

The check can not be skipped.
The result values of the check are: ok, aborted.

The delivery must contain all prescribed layers, see dedicated page [[Symbolic layer names]].

If the delivery is supplied in the geodatabase format, there should be one only geodatabase in the zip file.
The directory of the geodatabase may be located anywhere in the directory hierarchy, eg. all examples are valid: ``clc2012_mt.gdb``, ``mt/clc2012_mt.gdb``, ``2012/mt/clc2012_nt.gdb``.

If the delivery is supplied in the shapefile format, there may be multiple shapefiles in the zip file.
Each shapefile corresponds to one layer.
The shapefiles may be located anywhere in the directory hierarchy, eg. all examples are valid: ``dk001l2_kobenhavn_ua2012.shp``, ``dk001l2_kobenhavn/dk001l2_kobenhavn_ua2012.shp``, ``shapefiles/dk001l2_kobenhavn/dk001l2_kobenhavn_ua2012.shp``.

See also dedicated page [[Naming conventions]].


v2. File format is correct
--------------------------

The check can not be skipped.
The result values of the check are: ok, aborted.

The allowed format for products:

* CORINE Land Cover: geodatabase;
* Urban Atlas: geodatabase or shapefiles;
* Riparian zones: shapefiles;
* Natura 2000: shapefiles;


v3. Attribute table contains prescribed attributes
--------------------------------------------------

See dedicated page [[Attributes]].


v4. CRS of layer expressed as EPSG code match reference EPSG code
-----------------------------------------------------------------

See dedicated page [[CRS]].


v5. Unique attribute check
---------------------------

See dedicated page [[Unique attributes]].


v6. Valid codes
---------------

See dedicated page [[Valid codes]].


v7. Non-probable changes
------------------------

See dedicated page [[Non-probable changes]].


v8. No multipart polygons
-------------------------

All layers in all vector products except Urban Atlas boundary layer:

* feature satisfying general requirements:

  * feature is a single-part polygon; a single-part polygon may contain holes, but may not contain multiple exterior rings.

Reference:

* OGC Simple feature access specification, http://www.opengeospatial.org/standards/sfa,

  * chapter 6.1.11 Polygon,
  * chapter 6.1.13 MultiSurface.

v9. Geometries are valid
-------------------------

* feature satisfying general requirements:

  * Feature with valid geometries as defined by Open Geospatial Consortium's OpenGIS specification. See https://postgis.net/docs/using_postgis_dbmanagement.html#OGC_Validity

* For each feature with invalid geometry, the invalid geometry reason (i.e. self-intersection) and invalid geometry location can be found in the attachment error table.

v10. Completeness
-----------------

See dedicated page [[Vector completeness]].


v11. Minimum mapping unit
-------------------------

See dedicated page [[Vector MMU]].


v12. Minimum mapping width
--------------------------

See dedicated page [[Vector MMW]].


v13. No overlapping polygons
----------------------------

See dedicated page [[Overlapping polygons]].


v14. No neighbouring polygons with the same code
------------------------------------------------

See dedicated page [[Neighbouring polygons]].


v15. Metadata
-------------

See dedicated page [[Vector metadata]].