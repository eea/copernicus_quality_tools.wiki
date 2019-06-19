Small woody landscape features are important vectors of biodiversity and provide information on fragmentation of habitats with a direct potential for restoration while also providing a link to hazards protection and Green Infrastructure, amongst others.

raster.unzip
============
**Check description**: Delivery file can be unzipped

**Obligatory check**: This check cannot be skipped

raster.naming
=============
**Check description**: Naming is in accord with specification

**Obligatory check**: This check cannot be skipped

**Naming convention**: "^swf_2015_100m_(?P<aoi_code>[a-z0-9]+)_ 03035_v[0-9]{1}_[0-9]{1}.tif$"

* Beginning of the name must start with: swf_2015_100m_
* Followed by: AOI code 
* Followed by: EPSG code
* Followed by: version
* Extension: .tif

example: swf_2015_100m_eu_03035_v1_1.tif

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

**Accepted pixel size**: 100 m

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

**Allowed raster values**: 0-100, 254, 255

raster.inspire
==============

**Check description**: Metadata are in accord with INSPIRE specification

**Optional check**: This check can be skipped

**Requirements**: Layer must contain a valid INSPIRE compliant XML metadata file and INSPIRE mapping tables. 


