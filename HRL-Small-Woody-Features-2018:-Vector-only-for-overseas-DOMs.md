# HRL Small Woody Features 2018: Vector only (overseas DOMs)


Small woody landscape features are important vectors of biodiversity and provide information on fragmentation of habitats with a direct potential for restoration while also providing a link to hazards protection and Green Infrastructure, amongst others.


This product  specification consists of one vector layer.


This is a special product definition for the SWF 2018 overseas DOMs that use a different naming convention for the layer.

The vector layer must be provided in geodatabase (gdb), GeoPackage (gpkg), FlatGeobuf (fgb) or GeoParquet (parquet) format.


The product ([Product definition](https://github.com/eea/copernicus_quality_tools/blob/master/product_definitions/swf_2018_vec.json)) contains following checks:

* [Vector checks](#vector-checks)
  * [vector.unzip](#vectorunzip)
  * [vector.naming](#vectornaming)
  * [vector.attribute](#vectorattribute)
  * [vector.epsg](#vectorepsg)
  * [vector.import2pg](#vectorimport2pg)
  * [vector.enum](#vectorenum)
  * [vector.singlepart](#vectorsinglepart)
  * [vector.geometry](#vectorgeometry)
  * [vector.area](#vectorarea)
  * [vector.overlap](#vectoroverlap)
  * [vector.neighbour](#vectorneighbour)
  * [vector.inspire](#vectorinspire)


## [Vector checks](#vector-checks)


### [vector.unzip](#vectorunzip)


**Check description**: Delivery file can be unzipped.

**Required check**, the check cannot be skipped.



### [vector.naming](#vectornaming)


**Check description**: Naming is in accord with specification.

**Required check**, the check cannot be skipped.

**Requirements**:

* there must be exactly one vector datasource, the datasource must be either geodatabase (``.gdb``) or shapefile (``.shp``);

* the datasource must contain exactly one vector layer whose name matches regex: ``^(?P<aoi_code>[0-9a-zA-Z]{2}_swf_2018_vec_eu_(?P<epsg_code>[0-9]{5})``;

  * the name must start with a 2-letter AOI code, allowed codes are: ``GF``, ``GP``, ``MQ``, ``RE``, ``YT``;
  * followed by ``swf_2018_vec_``;
  * followed by ``EU``;
  * followed by a 5-digit EPSG code, allowed codes are: ``32620``, ``32622``, ``32738``, ``32740``;
  * the tail of the layer name is irrelevant;
  * letter case is irrelevant;
  * example of layer name: ``GF_SWF_2018_VEC_E40N31_32622``;
 


### [vector.attribute](#vectorattribute)


**Check description**: Attribute table is composed of prescribed attributes.

**Required check**, the check cannot be skipped.

**Requirements**:

* the vector layer must contain attributes:

  * ``code`` of type string;
  * ``area`` of type real;
  * ``class_name`` of type string;

* the vector layer may contain attributes, which will be ignored:

Ignored: ``“shape_area“``, ``“shape_length“``, ``“geometry_bbox.xmax“``, ``“geometry_bbox.xmin“``, ``“geometry_bbox.ymax“``, ``“geometry_bbox.ymin“``

* other attributes are not allowed;


### [vector.epsg](#vectorepsg)


**Check description**: Layers use specific EPSG codes.

**Required check**, the check cannot be skipped.

**Requirements**:

* for overseas DOMs the EPSG must be: 32620 (GP and MQ), 32622 (GF), 32738 (YT), 32740 (RE);

### [vector.import2pg](#vectorimport2pg)


**Check description**: The layers can be imported into PostGIS database.

**Required check**, the check cannot be skipped.



### [vector.enum](#vectorenum)


**Check description**: Features use specific codes in specific attributes.

**Optional check**, the check may be skipped.

**Requirements**:

* the value in ``code`` attribute must be ``1``;
* feature having other value or empty value or null value is reported as error;



### [vector.singlepart](#vectorsinglepart)


**Check description**: All geometries are singlepart.

**Optional check**, the check may be skipped.

**Requirements**:

* feature having geometry containing more than one part is reported as error;
* the geometry may contain holes;



### [vector.geometry](#vectorgeometry)


**Check description**: The geometries are valid.

**Optional check**, the check may be skipped.

**Requirements**:

* feature having invalid geometry is reported as error, see `ST_IsValid() <https://postgis.net/docs/ST_IsValid.html>`__;



### [vector.area](#vectorarea)


**Check description**: Area attribute has correct values.

**Optional check**, the check may be skipped.

**Requirements**:

* feature having the value of ``area`` attribute out of tolerance is reported as error;
* the value of the attribute is compared against the result of `ST_Area() <https://postgis.net/docs/ST_Area.html>`__;
* the tolerance is set to 0.5m2;



### [vector.overlap](#vectoroverlap)


**Check description**: there is no couple of overlapping polygons.

**Optional check**, the check may be skipped.

**Requirements**:

* feature having part of its interior common with other feature is reported as error;


### [vector.neighbour](#vectorneighbour)


**Check description**: there is no couple of neighbouring polygons having the same code.

**Optional check**, the check may be skipped.

**Requirements**:

* feature having neighbouring feature of the same code is reported as error;


### [vector.inspire](#vectorinspire)


**Check description**: metadata are in accord with INSPIRE specification.

**Optional check**, the check may be skipped.

**Requirements**:

* the layer must contain an INSPIRE compliant XML metadata document;