# HRL Small Woody Features change 2018-2021: Raster 100 m


Small woody landscape features are important vectors of biodiversity and provide information on fragmentation of habitats with a direct potential for restoration while also providing a link to hazards protection and Green Infrastructure, amongst others.


The product ([Product definition](https://github.com/eea/copernicus_quality_tools/blob/master/product_definitions/swfc_2018_100m.json)) is composed of exactly one raster: 

- Small woody feature change (swfc)

The raster must be provided in one ZIP file in GeoTIFF format.

QC Tool looks into the following checks:

* [Raster checks](#raster-checks)
  * [raster.unzip](#rasterunzip)
  * [raster.naming](#rasternaming)
  * [raster.epsg](#rasterepsg)
  * [raster.pixel_size](#rasterpixel_size)
  * [raster.origin](#rasterorigin)
  * [raster.bit_depth](#rasterbit_depth)
  * [raster.compress](#rastercompress)
  * [raster.value](#rastervalue)
  * [raster.gap](#rastergap)
  * [vector.inspire](#vectorinspire)
  * [raster.color](#rastercolor)


## [Raster checks](#raster-checks)


### [raster.unzip](#rasterunzip)


**Check description**: Delivery file can be unzipped

**Required check**, the check cannot be skipped.


### [raster.naming](#rasternaming)


**Check description**: Naming is in accord with specification

**Required check**, the check cannot be skipped.

**Naming convention**:

* there must be exactly one raster file with ``.tif`` filename extension;

* the filename must match regex: ``^clms_hrlslf_swfc_c2018-2021_r100m_{aoicode}_03035_{version}_{revision}_{releasedate}.tif``;

* letter case is irrelevant;

* example of filename: ``CLMS_HRLSLF_SWFC_C2018-2021_R100M_EU_03035_V01_R01_20260511.tif``;



### [raster.epsg](#rasterepsg)


**Check description**: Raster uses specific EPSG code.

**Optional check**, the check may be skipped.

**Requirements**:

* each raster must be assigned spatial reference system EPSG:3035 (ETRS89 ETRS-LAEA equal-area projection);


### [raster.pixel_size](#rasterpixel_size)


**Check description**: Pixel has specific size.

**Optional check**, the check may be skipped.

**Requirements**:

* the pixel of all rasters size must be exactly 100m;


### [raster.origin](#rasterorigin)


**Check description**: Bounding box upper left corner is positioned on grid.

**Optional check**, the check may be skipped.

**Requirements**:

* upper-left X, Y coordinates of the raster must be divisible by 1000 with no remainder;


### [raster.bit_depth](#rasterbit_depth)


**Check description**: Raster datatype is of specific bit depth.

**Optional check**, the check may be skipped.

**Requirements**:

* the pixel type must be Byte (8 bits per sample);


### [raster.compress](#rastercompress)


**Check description**: Raster uses specific compression formats.

**Optional check**, the check may be skipped.

**Requirements**:

* the tiff files must use LZW compression;


### [raster.value](#rastervalue)


**Check description**: Pixels have specific values.

**Optional check**, the check may be skipped.

**Requirements**:

* the values of the pixel must be from the set ``0, 1, 2, 201, 202, 203, 254, 255``.


### [raster.gap](#rastergap)


**Check description**: There is no gap in the AOI.

**Optional check**, the check may be skipped.

**Requirements**:

* there must not be a pixel with value ``255`` inside AOI;


### [vector.inspire](#vectorinspire)


**Check description**: metadata are in accord with INSPIRE specification.

**Optional check**, the check may be skipped.

**Requirements**:

* Each tiff file must contain an INSPIRE compliant XML metadata document;


### [raster.color](#rastercolor)


**Check description**: Color table is in accord with specification

**Optional check**, the check may be skipped.

**Requirements**:

* the color palette must be set to:

  * 0: rgb(240, 240, 240);
  * 1: rgb(20, 255, 0);
  * 2: rgb(255, 0, 0);
  * 201: rgb(188, 130, 67);
  * 202: rgb(121, 83, 43);
  * 203: rgb(88, 61, 31);
  * 254: rgb(153, 153, 153);
  * 255: rgb(0, 0, 0)