Geometries
==========

* feature satisfying general requirements:

  * Feature with valid geometries as defined by Open Geospatial Consortium's OpenGIS specification. See https://postgis.net/docs/using_postgis_dbmanagement.html#OGC_Validity

* For each feature with invalid geometry, the invalid geometry reason (i.e. self-intersection) and invalid geometry location can be found in the attachment error table.

* NOTE: Ring self-intersections, while considered valid by ArcGIS, are also reported as errors by the QC tool.
