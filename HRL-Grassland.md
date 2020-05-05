HRL Grassland

Wiki pages related to HRL Grassland products are based on the following product documentation / specification: 
https://land.copernicus.eu/user-corner/technical-library/hrl-grassland-technical-document-prod-2015

There are several product layers which can be run through the QC Tool: 
1.	Grassland (GRA): 2018, 10 m
2.	Grassland (GRA): 2018, 100 m
3.	Grassland Change (GRAC): 2015 – 2018, 20 m
4.	Grassland Vegetation Probability Index (GRAVPI): 2018, 10 m
5.	Ploughing Indicator (PLOUGH): 2012 – 2018, 10 m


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

1.	Grassland (GRA): 2018, 10 m

* the filename must match regex: "^gra_(?P<reference_year>2018)_010m_(?P<aoi_code>.+)_03035"

  * the name must start with ``gra_``;
  * followed by a reference year, only ``2018`` reference year is allowed; 
  * followed by the spatial resolution; only ``010m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``gra_2018_010m_eu_03035.tif``;

2.	Grassland (GRA): 2018, 100 m

* the filename must match regex: "^gra_(?P<reference_year>2018)_100m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``gra_``;
  * followed by a reference year, only ``2018`` reference year is allowed; 
  * followed by the spatial resolution; only ``100m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``gra_2018_100m_eu_03035.tif``;

3.	Grassland Change (GRAC): 2015 – 2018, 20 m

* the filename must match regex: "^grac_1518_020m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``grac_``;
  * followed by a reference year, only ``1518`` reference years are allowed meaning the change occurred between 2015 and 2018; 
  * followed by the spatial resolution; only ``020m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``grac_1518_020m_eu_03035.tif``;

4.	Grassland Vegetation Probability Index (GRAVPI): 2018, 10 m

* the filename must match regex: "^gravpi_(?P<reference_year>2018)_010m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``gravpi_``;
  * followed by a reference year, only ``2018`` reference year is allowed; 
  * followed by the spatial resolution; only ``010m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``gravpi_2018_010m_eu_03035.tif``;

5.	Ploughing Indicator (PLOUGH): 2012 – 2018, 10 m

* the filename must match regex: "^plough_(?P<reference_year>2018)_010m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``plough_``;
  * followed by reference years, only ``2018`` reference year is allowed; 
  * followed by the spatial resolution; only ``010m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``plough_2018_010m_eu_03035.tif``;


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

* the pixel size must be exactly: 

10 m (for layers Grassland (GRA): 2018, 10 m, Grassland Vegetation Probability Index (GRAVPI): 2018, 10 m, Ploughing Indicator (PLOUGH): 2012 – 2018, 10 m)

20 m (for layer Grassland Change (GRAC): 2015 – 2018, 20 m) 

100 m (for layer Grassland (GRA): 2018, 100 m) 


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

1.	Grassland (GRA): 2018, 10 m
* the value of the pixel must be from the set ``0, 1, 2, 254, 255``.

2.	Grassland (GRA): 2018, 100 m
* the value of the pixel must be from the set ``0, 1, 2, 254, 255``.

3.	Grassland Change (GRAC): 2015 – 2018, 20 m
* the value of the pixel must be from the set ``0, 1, 2, 10, 254, 255``.

4.	Grassland Vegetation Probability Index (GRAVPI): 2018, 10 m
* the value of the pixel must be from the set ``0-100, 254, 255``.

5.	Ploughing Indicator (PLOUGH): 2012 – 2018, 10 m
* the value of the pixel must be from the set ``0, 1, 2, 3, 4, 5, 6, 254, 255``.


raster.colour
----------

**Check description**: Colour table is in accord with specification. 

**Optional check**, the check may be skipped.

**Requirements**:

* Colour table in a tif.clr format must be included in the delivery. Values from tif.clr colour table and GeoTiff colour table must match. 


1.	Grassland (GRA): 2018, 10 m
* 0: [240,240,240]
* 1: [163, 199, 56]
* 254: [153,153,153]
* 255: [0,0,0]


2.	Grassland (GRA): 2018, 100 m
* 0: [240,240,240]
* 1: [163, 199, 56]
* 254: [153,153,153]
* 255: [0,0,0]


3.	Grassland Change (GRAC): 2015 – 2018, 20 m
* 0: [240,240,240]
* 1: [0,141,246]
* 2: [255,0,0]
* 10: [163,199,56]
* 254: [153,153,153]
* 255: [0,0,0]


4.	Grassland Vegetation Probability Index (GRAVPI): 2018, 10 m
* 0: [240,240,240]
* 1: [255,255,128]
* 50: [61, 184, 104]
* 100: [12,16,120]
* 254: [153,153,153]
* 255: [0,0,0]


5.	Ploughing Indicator (PLOUGH): 2012 – 2018, 10 m
* 0: [240, 240, 240],
* 1: [128, 0, 0],
* 2: [199, 60, 18],
* 3: [230, 107, 37],
* 4: [247, 153, 59],
* 5: [252, 201, 91],
* 6: [255, 236, 140],
* 254: [153, 153, 153],
* 255: [0, 0, 0]
* 0: [255,255,255]


raster.tile
--------------

**Check description**: 

**Optional check**, the check may be skipped.

**Requirements**: ;


raster.mmu
--------------

**Check description**: Patches with area smaller than specified MMU (minimum mapping unit) are identified. 

**Optional check**, the check may be skipped.

**Requirements**:

Grassland (GRA): 2018, 10m
* raster cell satisfying general requirements:
  * cell with the value 255 (outside AoI)
  * cell with the value 0 in patches with area greater or equal to 0.03 ha (patch of 3 cells);
  * cell with the value 1 in patches with area greater or equal to 0.03 ha (patch of 3 cells);
* raster cell satisfying exceptional requirements:
  * cell with the value 254 (cloud or unclassified).
  * cell in patch if the patch is connected to a cell with value 254 (unclassified) or 255 (outside area);

Grassland Change (GRAC): 2015 – 2018, 20 m
* raster cell satisfying general requirements:
  * cell with the value 255 (outside AoI)
  * cell with the value 0 in patches with area greater or equal to 1 ha (patch of 25 cells);
  * cell with the value 1 in patches with area greater or equal to 1 ha (patch of 25 cells);
* raster cell satisfying exceptional requirements:
  * cell with the value 254 (cloud or unclassified).
  * cell in patch if the patch is connected to a cell with value 254 (unclassified) or 255 (outside area);

Grassland Vegetation Probability Index (GRAVPI): 2018, 10m
* raster cell satisfying general requirements:
  * cell with the value 255 (outside AoI)
  * cell with the value 0-100 in patches with area greater or equal to 0.03 ha (patch of 3 cells);
* raster cell satisfying exceptional requirements:
  * cell with the value 254 (cloud or unclassified).
  * cell in patch if the patch is connected to a cell with value 254 (unclassified) or 255 (outside area);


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


