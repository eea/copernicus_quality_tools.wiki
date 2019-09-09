The imperviousness products capture the percentage and change of soil sealing. Built-up areas are characterised by the substitution of the original (semi-) natural land cover or water surface with an artificial, often impervious cover. The imperviousness HRL captures the spatial distribution of artificially sealed areas, including the level of sealing of the soil per area unit. 

There are several product layers which can be run through the QC Tool: 
1.	Degree of Imperviousness (IMD): 2018, 10 m
2.	Built up (IBU): 2018, 10 m
3.	Degree of Imperviousness (IMD): 2018, 100 m
4.	Share of Built up (SBU): 2018, 100 m
5.	Degree of Imperviousness Change (IMC): 2015 – 2018, 20 m
6.	Degree of Imperviousness Change (IMC): 2015 – 2018, 100 m
7.	Degree of Imperviousness Change Classified (IMCC): 2015 – 2018, 20 m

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

1.	Degree of Imperviousness (IMD): 2018, 10 m

* the filename must match regex: "^imd_(?P<reference_year>2018)_010m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``imd_``;
  * followed by a reference year, only ``2018`` reference year is allowed; 
  * followed by the spatial resolution; only ``010m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``imd_2018_010m_eu_03035.tif``;

2.	Built up (IBU): 2018, 10 m

* the filename must match regex: "^ibu_2018_010m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``ibu_``;
  * followed by a reference year, only ``2018`` reference year is allowed; 
  * followed by the spatial resolution; only ``010m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``ibu_2018_010m_eu_03035.tif``;

3.	Degree of Imperviousness (IMD): 2018, 100 m

* the filename must match regex: "^imd_(?P<reference_year>2018)_100m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``imd_``;
  * followed by a reference year, only ``2018`` reference year is allowed; 
  * followed by the spatial resolution; only ``100m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``imd_2018_100m_eu_03035.tif``;

4.	Share of Built up (SBU): 2018, 100 m

* the filename must match regex: "^sbu_2018_100m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``sbu_``;
  * followed by a reference year, only ``2018`` reference year is allowed; 
  * followed by the spatial resolution; only ``100m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``sbu_2018_100m_eu_03035.tif``;

5.	Degree of Imperviousness Change (IMC): 2015 – 2018, 20 m

* the filename must match regex: "^imc_1518_020m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``imc_``;
  * followed by reference years, only ``1518`` reference years are allowed meaning the change occurred between 2015 and 2018; 
  * followed by the spatial resolution; only ``020m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``imc_1518_020m_eu_03035.tif``;

6.	Degree of Imperviousness Change (IMC): 2015 – 2018, 100 m

* the filename must match regex: "^imc_1518_100m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``imc_``;
  * followed by reference years, only ``1518`` reference years are allowed meaning the change occurred between 2015 and 2018; 
  * followed by the spatial resolution; only ``100m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``imc_1518_100m_eu_03035.tif``;

7.	Degree of Imperviousness Change Classified (IMCC): 2015 – 2018, 20 m

* the filename must match regex: "^imcc_1518_020m_(?P<aoi_code>eu)_0?3035"

  * the name must start with ``imcc_``;
  * followed by reference years, only ``1518`` reference years are allowed meaning the change occurred between 2015 and 2018; 
  * followed by the spatial resolution; only ``020m`` spatial resolution is allowed; 
  * followed by 2-letter country code, only ``eu`` country code is allowed;
  * followed by EPSG code ``03035``;
  * followed by .tif extension;
  * letter case is irrelevant;
  * example of filename: ``imcc_1518_020m_eu_03035.tif``;

raster.format
-------------

**Check description**: Delivery content uses specific file format.

**Required check**, the check cannot be skipped.

**Requirements**:

* the raster file must be GeoTIFF;


raster.attribute
-------------

**Check description**:xxx

**Required check**, the check may be skipped.

**Requirements**:

* xxx;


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

10 m (for layers Degree of Imperviousness (IMD): 2018, 10 m & Built up (IBU): 2018, 10 m)

20 m (for layers Degree of Imperviousness Change (IMC): 2015 – 2018, 20 m & Degree of Imperviousness Change Classified (IMCC): 2015 – 2018, 20 m) 

100 m (for layers Degree of Imperviousness (IMD): 2018, 100 m & Share of Built up (SBU): 2018, 100 m & Degree of Imperviousness Change (IMC): 2015 – 2018, 100 m) 


