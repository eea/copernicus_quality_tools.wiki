# HRL CLC+ Backbone 2018: Raster 10 m


Pan-European wall-to-wall spatially detailed land cover inventory for the 2018 reference year, for each pixel showing the dominant land cover among the 11 basic land cover classes. The dataset is available as 10 m raster.


The product ([Product definition](https://github.com/eea/copernicus_quality_tools/blob/master/product_definitions/clms_clcplus_raster_2018_010m.json)) is composed of exactly one raster: 

- CLC+ Backbone 2018 raster product (10m)

The raster could be provided either in one ZIP file or as an s3 delivery in GeoTIFF format.

QC Tool looks into the following checks:
# TODO: check:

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

* the filename must match regex: ``^swf_2018_100m_eu_03035.tif$``;

* letter case is irrelevant;

* example of filename: ``swf_2018_100m_E42N41_03035.tif``;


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

* the values of the pixel must be from the set ``0-100, 254, 255``.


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
 * 1: rgb(186, 255, 172);
 * 2: rgb(183, 253, 169);
 * 3: rgb(181, 251, 167);
 * 4: rgb(178, 248, 165);
 * 5: rgb(175, 246, 163);
 * 6: rgb(173, 244, 161);
 * 7: rgb(170, 242, 159);
 * 8: rgb(168, 240, 157);
 * 9: rgb(165, 237, 155);
 * 10: rgb(163, 235, 153);
 * 11: rgb(160, 233, 151);
 * 12: rgb(158, 231, 149);
 * 13: rgb(156, 229, 148);
 * 14: rgb(153, 227, 146);
 * 15: rgb(151, 225, 144);
 * 16: rgb(149, 223, 142);
 * 17: rgb(146, 220, 140);
 * 18: rgb(144, 218, 138);
 * 19: rgb(142, 216, 137);
 * 20: rgb(140, 214, 135);
 * 21: rgb(137, 212, 133);
 * 22: rgb(135, 210, 131);
 * 23: rgb(133, 208, 130);
 * 24: rgb(131, 206, 128);
 * 25: rgb(129, 205, 126);
 * 26: rgb(127, 203, 125);
 * 27: rgb(125, 201, 123);
 * 28: rgb(123, 199, 121);
 * 29: rgb(121, 197, 120);
 * 30: rgb(119, 195, 118);
 * 31: rgb(117, 193, 116);
 * 32: rgb(115, 191, 115);
 * 33: rgb(113, 189, 113);
 * 34: rgb(112, 188, 112);
 * 35: rgb(110, 186, 110);
 * 36: rgb(108, 184, 109);
 * 37: rgb(106, 182, 107);
 * 38: rgb(104, 180, 106);
 * 39: rgb(103, 179, 104);
 * 40: rgb(101, 177, 103);
 * 41: rgb(99, 175, 101);
 * 42: rgb(97, 173, 100);
 * 43: rgb(96, 172, 98);
 * 44: rgb(94, 170, 97);
 * 45: rgb(93, 168, 96);
 * 46: rgb(91, 167, 94);
 * 47: rgb(89, 165, 93);
 * 48: rgb(88, 163, 91);
 * 49: rgb(86, 162, 90);
 * 50: rgb(85, 160, 89);
 * 51: rgb(83, 158, 87);
 * 52: rgb(82, 157, 86);
 * 53: rgb(80, 155, 85);
 * 54: rgb(79, 154, 83);
 * 55: rgb(77, 152, 82);
 * 56: rgb(76, 151, 81);
 * 57: rgb(74, 149, 80);
 * 58: rgb(73, 147, 78);
 * 59: rgb(72, 146, 77);
 * 60: rgb(70, 144, 76);
 * 61: rgb(69, 143, 75);
 * 62: rgb(68, 141, 74);
 * 63: rgb(66, 140, 72);
 * 64: rgb(65, 138, 71);
 * 65: rgb(64, 137, 70);
 * 66: rgb(63, 135, 69);
 * 67: rgb(61, 134, 68);
 * 68: rgb(60, 133, 67);
 * 69: rgb(59, 131, 66);
 * 70: rgb(58, 130, 64);
 * 71: rgb(56, 128, 63);
 * 72: rgb(55, 127, 62);
 * 73: rgb(54, 126, 61);
 * 74: rgb(53, 124, 60);
 * 75: rgb(52, 123, 59);
 * 76: rgb(51, 121, 58);
 * 77: rgb(50, 120, 57);
 * 78: rgb(48, 119, 56);
 * 79: rgb(47, 117, 55);
 * 80: rgb(46, 116, 54);
 * 81: rgb(45, 115, 53);
 * 82: rgb(44, 113, 52);
 * 83: rgb(43, 112, 51);
 * 84: rgb(42, 111, 50);
 * 85: rgb(41, 110, 49);
 * 86: rgb(40, 108, 48);
 * 87: rgb(39, 107, 47);
 * 88: rgb(38, 106, 46);
 * 89: rgb(37, 105, 45);
 * 90: rgb(36, 103, 44);
 * 91: rgb(35, 102, 43);
 * 92: rgb(35, 101, 42);
 * 93: rgb(34, 100, 42);
 * 94: rgb(33, 99, 41);
 * 95: rgb(32, 97, 40);
 * 96: rgb(31, 96, 39);
 * 97: rgb(30, 95, 38);
 * 98: rgb(29, 94, 37);
 * 99: rgb(28, 93, 36);
 * 100: rgb(28, 92, 36);
 * 254: rgb(153, 153, 153);
 * 255: rgb(0, 0, 0)