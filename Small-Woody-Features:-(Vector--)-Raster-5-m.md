Small woody landscape features are important vectors of biodiversity and provide information on fragmentation of habitats with a direct potential for restoration while also providing a link to hazards protection and Green Infrastructure, amongst others.

raster.unzip
============
**Check description**: Delivery file can be unzipped

**Obligatory check**: This check cannot be skipped


raster.naming
=============
**Check description**: Naming is in accord with specification

**Obligatory check**: This check cannot be skipped

**Naming convention**: ^swf_2015_005m_[a-z_]+_0?3035_(?P<aoi_code>[0-9]+)_“}

<product_code>_<reference_year>_<resolution>_<country_code>_<epsg_code>_<version>.tif

"check_ident": "qc_tool.raster.naming",
      "required": true,
      "parameters": {
        "layer_names":{"swf_raster": "swf_2015_005m_[a-z_]+_0?3035_(?P<aoi_code>[0-9]+)_"},
        "extensions": [".tif"]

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



