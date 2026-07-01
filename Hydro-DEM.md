# EU-Hydro Hydro-DEM raster

This product consists of one raster layer: The Hydro-DEM.

The raster layer must be provided in cloud-optimized GeoTIFF format.

The product ([Product definition](https://github.com/eea/copernicus_quality_tools/blob/rc/product_definitions/clms_euhydro_dem_ie_nir.json)) contains following checks:


* [raster.unzip](#rasterunzip)
* [raster.naming](#rasternaming)
* [raster.epsg](#rasterepsg)
* [raster.pixel_size](#rasterpixel_size)
* [raster.origin](#rasterorigin)
* [raster.bit_depth](#rasterbit_depth)
* [raster.compress](#rastercompress)
* [raster.tile](#rastertile)
* [raster.cog](#rastercog)
* [raster.value_min_max](#rastervalueminmax)
* [raster.nodata](#rasternodata)

## [raster.unzip](#rasterunzip)


**Check description**: Delivery file can be unzipped

**Required check**, the check cannot be skipped.



## [raster.naming](#rasternaming)


**Check description**: Naming is in accord with specification

**Required check**, the check cannot be skipped.

**Naming convention**:

* there must be exactly one raster file with ``.tif`` filename extension ;

* the filename of the TIF must match regex: ``^clms_euhydro_dem_{aoi}_{version}.tif``;

  * the name must start with ``clms_euhydro_dem_``;
  * followed by AOI code, allowed codes are: ``IE_NIR``;
  * followed by version;
  * letter case is irrelevant;
  * example of filename: ``CLMS_EUHYDRO_DEM_IE_NIR_v18.zip``;



### [raster.epsg](#rasterepsg)


**Check description**: Raster uses specific EPSG code.

**Optional check**, the check may be skipped.

**Requirements**:

* the raster must be assigned spatial reference system EPSG:3035 (ETRS89 ETRS-LAEA equal-area projection);


### [raster.pixel_size](#rasterpixel_size)


**Check description**: Pixel has specific size.

**Optional check**, the check may be skipped.

**Requirements**:

* the pixel size must be exactly 10m;



### [raster.origin](#rasterorigin)


**Check description**: Bounding box upper left corner is positioned on grid.

**Optional check**, the check may be skipped.

**Requirements**:

* upper-left X, Y coordinates of the raster must be divisible by 1000 with no remainder;



### [raster.bit_depth](#rasterbit_depth)


**Check description**: Raster datatype is of specific bit depth.

**Optional check**, the check may be skipped.

**Requirements**:

* the pixel type must be Float32 (32 bits per sample);



### [raster.compress](#rastercompress)


**Check description**: Raster uses specific compression formats.

**Optional check**, the check may be skipped.

**Requirements**:

* the tiff file must use DEFLATE or LZW compression;


### [raster.tile](#rastertile)


**Check description**: Raster must be tiled.

**Optional check**, the check may be skipped.

**Requirements**:

* the tile size must be max 1032 x 1032 pixels.


### [raster.value_min_max](#rastervalueminmax)


**Check description**: Pixels have specific values.

**Optional check**, the check may be skipped.

**Requirements**:

* the value of the pixel (elevation) must be less than  ``8850``.



### [raster.gap](#rastergap)


**Check description**: There is no gap in the AOI.

**Optional check**, the check may be skipped.

**Requirements**:

* there must not be a pixel with value ``255`` inside AOI;



### [raster.color](#rastercolor)


**Check description**: Colour table is in accord with specification

**Optional check**, the check may be skipped.

**Requirements**:

* the color palette must be set to:

  * 0: rgb(240, 240, 240);
  * 1: rgb(117, 221, 0);
  * 255: rgb(0, 0, 0);
