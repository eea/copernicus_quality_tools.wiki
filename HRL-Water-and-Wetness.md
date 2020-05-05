HRL Water & Wetness

Wiki pages related to HRL Water and Wetness products are based on the following product documentation / specification: 
https://land.copernicus.eu/user-corner/technical-library/hrl-water-wetness-technical-document-prod-2015

There are several product layers which can be run through the QC Tool: 
1.	Water & Wetness (WAW): 2018, 10 m
2.	Water & Wetness (WAW): 2018, 100 m
3.	Water & Wetness Probability Index (WWPI): 2018, 10 m


Raster checks
=============


raster.unzip
------------

**Check description**: Delivery file can be unzipped

**Required check**, the check cannot be skipped.


raster.naming
-------------

**Check description**: Naming is in accord with specification

**Required check**, the check cannot be skipped.

**Naming convention**: There must be exactly one raster file with ``.tif`` filename extension;


1.	Water & Wetness (WAW): 2018, 10 m

* the filename must match regex: "^waw_(?P<reference_year>2018)_010m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``waw_``;
  * followed by a reference year, only ``2018`` reference year is allowed; 
  * followed by the spatial resolution; only ``010m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``waw_2018_010m_eu_03035.tif``;


2.	Water & Wetness (WAW): 2018, 100 m

* the filename must match regex: "^waw_(?P<reference_year>2018)_100m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``waw_``;
  * followed by a reference year, only ``2018`` reference year is allowed; 
  * followed by the spatial resolution; only ``100m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``waw_2018_100m_eu_03035.tif``;


3.	Water & Wetness Probability Index (WWPI): 2018, 10 m

* the filename must match regex: "^wwpi_(?P<reference_year>2018)_010m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``wwpi_``;
  * followed by a reference year, only ``2018`` reference year is allowed; 
  * followed by the spatial resolution; only ``010m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``wwpi_2018_010m_eu_03035.tif``;


raster.format
-------------

**Check description**: Delivery content uses specific file format.

**Required check**, the check cannot be skipped.

**Requirements**:

* the raster file must be GeoTIFF;


raster.attribute
-------------

**Check description**: Attribute table is composed of prescribed attributes. 

**Optional check**, the check may be skipped.

**Requirements**:

* .tif.vat.dbf file with a raster attribute table is included in the delivery;


raster.epsg
-----------

**Check description**: Raster uses specific EPSG code.

**Optional check**, the check may be skipped.

**Requirements**:

* the raster must be assigned spatial reference system EPSG:3035 (ETRS89 ETRS-LAEA equal-area projection);


raster.pixel_size
-----------------

**Check description**: Pixel has specific size.

**Optional check**, the check may be skipped.

**Requirements**:

* the pixel size must be exactly: 10 m 


raster.origin
-------------

**Check description**: Bounding box upper left corner is positioned on grid.

**Optional check**, the check may be skipped.

**Requirements**:

* upper-left X, Y coordinates of the raster must be divisible by 1000 with no remainder;


raster.bit_depth
----------------

**Check description**: Raster datatype is of specific bit depth.

**Optional check**, the check may be skipped.

**Requirements**:

* the pixel type must be Byte (8 bits per sample);


raster.compress
---------------

**Check description**: Raster uses specific compression formats.

**Optional check**, the check may be skipped.

**Requirements**:

* the tiff file must use LZW compression;


raster.value
------------

**Check description**: Pixels have specific values.

**Optional check**, the check may be skipped.

**Requirements**:

1.	Water & Wetness (WAW): 2018, 10 m
* the value of the pixel must be from the set ``0, 1, 2, 3, 4, 253, 254, 255``.

2.	Water & Wetness (WAW): 2018, 100 m
* the value of the pixel must be from the set ``0, 1, 2, 3, 4, 253, 254, 255``.

3.	Water & Wetness Probability Index (WWPI): 2018, 10 m
* the value of the pixel must be from the set ``0-100, 253, 254, 255``.


raster.colour
----------

**Check description**: Colour table is in accord with specification. 

**Optional check**, the check may be skipped.

**Requirements**:

* Colour table in a tif.clr format must be included in the delivery. Values from tif.clr colour table and GeoTiff colour table must match. 


1.	Water & Wetness (WAW): 2018, 10 m
* 0: [255,255,255]
* 1: [0,77,168]
* 2: [0,112,255]
* 3: [0,197,255]
* 4: [115,255,223]
* 253: [255,237,195]
* 254: [153,153,153]
* 255: [0,0,0]


2.	Water & Wetness (WAW): 2018, 100 m
* 0: [255,255,255]
* 1: [0,77,168]
* 2: [0,112,255]
* 3: [0,197,255]
* 4: [115,255,223]
* 253: [255,237,195]
* 254: [153,153,153]
* 255: [0,0,0]


3.	Water & Wetness Probability Index (WWPI): 2018, 10 m
* 0: [255,255,255]
* 50: [109,201,146]
* 100: [40,62,148]
* 254: [153,153,153]
* 255: [0,0,0]




raster.gap
----------

**Check description**: There is no gap in the AOI.

**Optional check**, the check may be skipped.

**Requirements**:

* there must not be a pixel with value ``255`` inside AOI;


vector.inspire
--------------

**Check description**: metadata are in accord with INSPIRE specification.

**Optional check**, the check may be skipped.

**Requirements**:

* the tiff file must contain an INSPIRE compliant XML metadata document;


