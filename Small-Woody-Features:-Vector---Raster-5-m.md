Small woody landscape features are important vectors of biodiversity and provide information on fragmentation of habitats with a direct potential for restoration while also providing a link to hazards protection and Green Infrastructure, amongst others.


VECTOR CHECKS: 
==============


vector.unzip
============
**Check description**: Delivery file can be unzipped

**Obligatory check**: This check cannot be skipped

vector.naming
=============
**Check description**: Naming is in accord with specification

**Obligatory check**: This check cannot be skipped

**Requirements**: swf_2015_vec_(?P<country_code>[a-z]{2})_ 0?3035_0*(?P<aoi_code>[0-9]+)_

* Beginning of the name must start with: swf_2015_vec_
* Followed by: Country code (Allowed values: al, at, ba, be, bg, ch, cy, cz, de, dk, ee, es, fi, fo, fr, gb, gr, hr, hu, ie, is, it, ks, lt, lv, me, mk, nl, no, pl, pt, ro, rs, se, si, sk, tr)
* Followed by: EPSG code
* Followed by: AOI code (Allowed values: 1-136) (see picture below)
* Extension: .gdb / .shp

example: swf_2015_vec_PL_03035_71_v1_1.shp
 
![Divisions of the Large Regions](https://github.com/eea/copernicus_quality_tools/blob/master/documentation/Divisions_of_the_large_regions.png)

_Division of the Large Regions_

vector.attribute
================
**Check description**: Attribute table is composed of prescribed attributes

**Obligatory check**: This check cannot be skipped

**Vector layers specifications**: The following columns need to be present using the column name and type as stated below: 
* code: string
* area: real
* class_name: string

vector.epsg
===========
**Check description**: Layers use specific EPSG codes

**Obligatory check**: This check cannot be skipped

**Accepted EPSG code**: 3035 (ETRS89 ETRS-LAEA equal-area projection)

vector.import2pg
================
**Check description**: The layers can be imported into PostGIS database

**Obligatory check**: This check cannot be skipped

vector.enum
===========
**Check description**: Features use specific codes in specific attributes

**Optional check**: This check can be skipped

**Allowed codes**: 1, 2, 3 (empty text or NULL values are not allowed)

vector.singlepart
=================
**Check description**: All geometries are singlepart

**Optional check**: This check can be skipped

**Requirements**: Feature is a single-part polygon which may contain holes but must not contain multiple exterior rings. Multi-part geometries are not allowed. 

vector.geometry
===============
**Check description**: The geometries are valid

**Optional check**: This check can be skipped

**Requirements**: Feature with valid geometry as defined by Open Geospatial Consortium’s OpenGIS specifications. 

vector.layer_area
=================
**Check description**: Vector and raster layer have similar area

**Optional check**: This check can be skipped

**Requirements**: The difference in area of vector (codes 1, 2, 3) and raster (codes 1, 3) layer must be within threshold. 

Area difference = (sum of raster area - sum of vector area) / sum of vector area

* Area difference > 0.005 ... error
* Area difference < 0.005 and > 0.0005 ... warning
* Area difference < 0.0005 ... ok

vector.compactness
==================
**Check description**: Polygon shape of linear and patchy features is assessed

**Optional check**: This check can be skipped

**Requirements**: Compactness of linear features must be smaller than threshold, compactness of patchy features must be larger than threshold. 

compactness = 4 x pi x (area/perimeter^2)

Linear features: 

* compactness > 0.75 ... error
* compactness <= 0.75 ... ok

Patchy features: 

* compactness <= 0.75 ... error
* compactness > 0.75 ... ok

vector.mmu
==========
**Check description**: Minimum mapping unit

**Optional check**: This check can be skipped

**Allowed values**: 

-	Features of code = 1 (linear structures) or code = 3 (other woody features)
-	Features of code = 2 (patchy structures) and area >= 200 m2
-	Any other features are reported as errors

vector.mxmu
===========
**Check description**: Maximum mapping unit

**Optional check**: This check can be skipped

**Allowed values**: 

-	Features of code = 1 (linear structures) or code = 3 (other woody features)
-	Features of code = 2 (patchy structures) and area <= 5000 m2
-	Any other features are reported as errors

vector.mmw
==========
**Check description**: Minimum mapping width

**Optional check**: This check can be skipped

**Allowed values**: Features of code = 2 (patchy structures) >= 10

vector.mxmw
===========
**Check description**: Maximum mapping width

**Optional check**: This check can be skipped

**Allowed values**: Features of code = 1 (linear structures) <= 30

vector.mml
==========
**Check description**: minimum mapping length

**Optional check**: This check can be skipped

**Allowed values**: Features of code = 1 (linear structures) >= 50

vector.overlap
==============
**Check description**: There is no couple of overlapping polygons

**Optional check**: This check can be skipped

**Requirements**: There must not be any features having part of its interior common with other feature. 

vector.neighbour
================
**Check description**: There is no couple of neighbouring polygons having the same code

**Optional check**: This check can be skipped

**Requirements**: Every couple of neighbouring features in the same layer must be of distinct classes. 

vector.inspire
==============
**Check description**: Metadata are in accord with INSPIRE specification

**Optional check**: This check can be skipped

**Requirements**: Delivery must contain an INSPIRE compliant XML metadata document.


RASTER CHECKS: 
==============


raster.unzip
============
**Check description**: Delivery file can be unzipped

**Obligatory check**: This check cannot be skipped

raster.naming
=============
**Check description**: Naming is in accord with specification

**Obligatory check**: This check cannot be skipped

**Naming convention**: ^swf_2015_005m_(?P<country_code>[a-z_]{2})__0?3035 _ (?P<aoi_code>[0-9]{3})_

* Beginning of the name must start with: swf_2015_005m_
* Followed by: Country code 
(allowed values: al, at, ba, be, bg, ch, cy, cz, de, dk, ee, es, fi, fo, fr, gb, gr, hr, hu, ie, is, it, ks, lt, lv, me, mk, nl, no, pl, pt, ro, rs, se, si, sk, tr)
* Followed by: EPSG code
* Followed by: AOI code (allowed values: 1-136) (see picture below)
* Extension: .tif

example: swf_2015_005m_PL_03035_71_v1_1.tif

![Divisions of the Large Regions](https://github.com/eea/copernicus_quality_tools/blob/master/documentation/Divisions_of_the_large_regions.png)

_Division of the Large Regions_

raster.format
=============
**Check description**: Delivery content uses specific file format

**Obligatory check**: This check cannot be skipped

**Accepted layer format**: tif

raster.epsg
===========
**Check description**: Raster uses specific EPSG code

**Optional check**: This check can be skipped

**Accepted EPSG code**: 3035 (ETRS89 ETRS-LAEA equal-area projection)

raster.pixel_size
=================
**Check description**: Pixel has specific size

**Optional check**: This check can be skipped

**Accepted pixel size**: 5 m

raster.origin
=============
**Check description**: Bounding box upper left corner is positioned on grid

**Optional check**: This check can be skipped

**Requirements**: Upper-left X, Y coordinates of the raster must be divisible by raster cell size with no remainder. Upper-left X, Y coordinates of the raster must be divisible by 1000 with no remainder. 

raster.bit_depth
================
**Check description**: Raster datatype is of specific bit depth

**Optional check**: This check can be skipped

**Allowed data type**: Byte (values from 0 to 255)

raster.compress
===============

**Check description**: Raster uses specific compression formats

**Optional check**: This check can be skipped

**Allowed compression type**: LZW

raster.value
============

**Check description**: Pixels have specific values

**Optional check**: This check can be skipped

**Allowed raster values**: 0, 1, 2, 3, 254, 255

raster.colour
=============

**Check description**: Colour table is in accord with specification

**Optional check**: This check can be skipped

**Allowed colours**: 

* 0: [240, 240, 240]
* 1: [215, 245, 0]
* 3: [240, 200, 0]
* 254: [153, 153, 153]
* 255: [0, 0, 0]



